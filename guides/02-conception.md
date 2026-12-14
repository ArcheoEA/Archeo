# ArcheoConverter — Documentation de conception

## 1. Vue d'ensemble architecturale

ArcheoConverter suit une architecture **en couches** avec *src layout* :

```
ui/ (HTML+JS+CSS statiques)
        │ HTTP/JSON
api/ ── FastAPI routers (meta, models, convert, compare, admin, ui)
        │ Depends(get_state) → AppState
application.py ── factory create_app()/build_state() (DI manuelle, state partagé)
        │
services/ ── ImportService, SearchService, ConversionService,
        │     ComparatorService, SummarizerService, ExportService
formalisms/ ── FormalismHandler (ABC) + registre extensible
        │        archimate/ (types, parser, exporter), bpmn/, uml/, sysml/, xmi.py
core/ ── Model, ModelElement, ModelRelationship, ModelFolder, ModelMetadata
         (Pydantic) + ModelRepository / ReportStore (thread-safe, en mémoire)
config.py / exceptions.py / logging_config.py (transverse)
```

Principes :

* **Canonicalisation** : tout formalisme importé est normalisé vers un modèle
  interne neutre (types canoniques kebab-case + `properties` libres). La
  réversibilité est assurée par `__source_tag`, `__source_formalism`,
  `__converted_from`.
* **Extensibilité par registres** : `FormalismRegistry` (handlers de
  parsing) et `ConversionRuleRegistry` (règles de migration) sont des points
  d'extension publics ; de nouveaux formalismes/paires se branchent sans
  toucher au noyau.
* **Pydantic partout** : les structures de données (modèles, rapports,
  requêtes/réponses API) sont des `BaseModel` → validation + OpenAPI générés.
* **État partagé thread-safe** : `ModelRepository` protège ses dictionnaires
  par `threading.RLock` ; `ReportStore` conserve rapports/plans éphémères.
* **Erreurs de domaine typées** : hiérarchie `ArcheoConverterError`
  (code stable + statut HTTP), traduite en JSON par un gestionnaire
  d'exception FastAPI unique.

## 2. Modules

### 2.1 `core/` — noyau de données

| Classe | Rôle |
| --- | --- |
| `ModelElement` | Élément canonique : id, name, type (kebab-case), stereotypes, description, visibility (normalisée), folder_id, properties (dont `__source_tag`, `__tags`, `__converted_from`) |
| `ModelRelationship` | Relation dirigée : source/target (ids), type, aggregation, qualified_name, folder_id, properties |
| `ModelFolder` | Dossier/vue : kind, parent_id (arbre), element_ids, relationship_ids |
| `ModelMetadata` | Provenance : model_id, name, formalism, version, source_file, imported_at, notes |
| `Model` | Aggregate : metadata + dicts id→entité + accesseurs (histogrammes, dangling, summary) |
| `ModelRepository` | CRUD thread-safe, `stats()`, tri par date d'import |
| `ReportStore` | Rapports éphémères indexés par id (kind: comparison / integration-plan) |

`Formalism` (Enum) et `Visibility` (Enum) documentent le vocabulaire ;
les champs `formalism`/`visibility` restent des chaînes ouvertes (tolérance).

### 2.2 `formalisms/` — parsers et registres

* `base.py` : `FormalismHandler` (ABC : `detect`, `parse`), `ParsedModel`
  (structure intermédiaire → `to_model()`), helpers camel↔kebab, tolerant
  vis-à-vis des namespaces (`xml_local_name`, `attr_id`).
* `registry.py` : `FormalismRegistry` — détection par tour de handlers
  (ArchiMate en dernier recours car son racine `<model>` est le moins
  spécifique), XML malformé → `ModelImportError` (422) vs inconnu → 415.
* `xmi.py` : marcheur XMI 2.x partagé (UML/SysML) — `XmiNode` (id, type via
  `xmi:type`, références multi-valeur `xmi:references`, résolution des
  références monovalues par correspondance d'attribut→id connu).
* `archimate/types.py` : **catalogues de données** 3.2/4.0 (éléments +
  relations) — source de vérité unique partagée par parser, exporter,
  summarizer et moteur de conversion. Invariants testés : `resource` n'existe
  qu'en 4.0 (abstrait) ; `len(40) == len(32) + 1` ; perspectives 3.2 =
  {motivation, business, application, technology, physical, implementation,
  extension}.
* `archimate/parser.py` : tolerant aux namespaces, accepte `id`/`xmi:id`,
  éléments sous dossiers ou à la racine, tags inconnus → `extension` +
  avertissement, convention `aggregation="true|false"` pour
  aggregation/association, détection 3.2 vs 4.0 par concepts propres 4.0.
* `archimate/exporter.py` : sérialisation Model Exchange (namespace OMG,
  dossiers triés parents→enfants, folder synthétique « Other », drop des
  relations hors sélection + avertissements).
* `bpmn/`, `uml/`, `sysml/` : parsers vers types **natifs** (le modèle reste
  fidèle à son formalisme ; la conversion se fait ensuite via les règles) +
  tables de mapping `DEFAULT_*_ELEMENT_MAP` / `_RELATIONSHIP_MAP` /
  `_ELEMENT_STEREOTYPES` (paramètres dédiés surchargés par configuration/code).

### 2.3 `services/` — logique applicative

* `importer.py` : pipeline detect → parse → normalize → validate → store ;
  `_ensure_unique_ids` (renommage `-2`, `-3`... + réécriture des références +
  re-keying des dictionnaires) ; `_finalize` (liens de dossiers sains,
  relations dangling en avertissements).
* `search.py` : recherche scorée (préfixe > substring, type, stéréotype,
  tags), filtres AND, pagination ; voisinage BFS directionnel borné ;
  graphes (modèle/dossier/voisinage) avec limite de nœuds.
* `converter.py` : `ConversionRule` (données pures), `ConversionRuleRegistry`
  (`find` par quadruplet formalism/version), `ConversionService.convert`
  (stocke) et `convert_in_memory` (pour l'export), politiques keep/stereotype/drop,
  `build_builtin_rules()` (8 règles).
* `comparator.py` : appariement id/name/id_then_name, diff de champs,
  plan d'intégration ordonné (folders d'abord), application sur copie
  profonde avec skips avertissements (`_PlanSkip`).
* `exporter.py` (service) : scopes full/partial/filtered, regex nom,
  conversion préalable si `target_version` diffère, rapport `ExportReport`.
* `summarizer.py` : `ModelSummary`, `ComparisonSummary`, rendus Markdown.

### 2.4 `api/` — couche HTTP

* `deps.py` : `get_state(request)` → `AppState` (singleton par app).
* `schemas.py` : contrat OpenAPI (ImportJsonRequest, ConvertRequest,
  CompareRequest, PlanRequest, ExportRequest via service, réponses typées,
  helper `explode_csv` pour `?types=a,b`).
* `routers/` : `meta` (capacités), `models` (import multipart/JSON, liste,
  détail+summary, delete, éléments, relations, dossiers, graphe, résumé
  JSON/Markdown, export), `convert`, `compare` (+ reports), `admin`
  (config, stats, purge), `ui` (bundle statique ; traversée de chemin
  neutralisée par `Path(filename).name`).
* `application.py` : factory `create_app()` — CORS, gestionnaires
  d'erreurs (domaine → payload structuré ; validation → 422), lifespan
  (logs start/stop), routage, `/health`.

### 2.5 Transverse

* `config.py` : configuration en couches (défauts < JSON < env `ARCHEOCONVERTER__`),
  `namespace_for()`.
* `exceptions.py` : hiérarchie de domaines (code + http_status + details).
* `logging_config.py` : logger racine `archeoconverter`, console +
  `RotatingFileHandler` optionnel.
* `__main__.py` : CLI argparse (`--config/--host/--port/--log-level`) → uvicorn.

## 3. Patrons de conception

| Patron | Where | Why |
| --- | --- | --- |
| Factory Application | `application.create_app` | Instanciations isolées (tests, déploiement) |
| Repository | `ModelRepository` / `ReportStore` | Accès unique aux données, sûreté thread |
| Registry + Strategy | `FormalismRegistry`, `ConversionRuleRegistry` | Extensibilité sans modification du noyau |
| Template Method / ABC | `FormalismHandler` | Contrat uniforme detect/parse |
| Adapter / Mapper | `*_ELEMENT_MAP` (bpmn/uml/sysml) | Traduction déclarative inter-formalismes |
| DTO Pydantic | schemas + services | Validation, OpenAPI, sérialisation JSON |
| Null Object tolérant | normalisation visibility/formalism | Interopérabilité avant rigueur |

## 4. Structures de données significatives

* **Modèle canonique** : `Model{metadata, elements{}, relationships{}, folders{}}`.
* **Payload graphe** : `GraphPayload{model_id, nodes[], edges[], truncated, root}`.
* **Rapport de comparaison** : `ComparisonResult{elements/relationships/folders: EntitySection{added,removed,modified}, totals}`.
* **Plan d'intégration** : `IntegrationPlan{operations[Operation{op,target_id,payload}], summary}`.
* **XMINode** : aplatissement XMI (node_id, type_name, refs, single_refs, order).
* Fichiers d'exemple : `tests/data/sample_32.archimate` (14 éléments, 9
  relations, 4 dossiers), `sample_40.archimate` (concept `resource`),
  `sample.bpmn`, `sample_uml.xmi`, `sample_sysml.xmi`.

## 5. Flux types

1. **Import** : POST multipart → taille → détection/parse → `ParsedModel` →
   `Model` canonique → `_ensure_unique_ids` → `_finalize` → repository →
   `ImportResult`.
2. **Conversion** : `ConversionService.convert` → règle trouvée → mapping des
   types (+politique de repli) → nouveau `Model` stocké → `ConversionReport`.
3. **Comparaison→plan→application** : `compare` → `integration_plan` →
   `apply_plan` (copie profonde) → `repository.replace(merged)`.
4. **Export** : `ExportService.export` → sélection (scope/filtres) →
   conversion si version cible ≠ version → `ArchiMateExporter` → XML + rapport.

## 6. Sécurité et garde-fous

* Limites configurables : upload (413), nœuds de graphe (413), profondeur,
  résultats de recherche.
* UI statique : `Path(filename).name` neutralise les traversées de chemin.
* CORS configurable ; aucune donnée sensible par défaut.
* Erreurs de domaine → payloads structurés, jamais de stacktrace client.
