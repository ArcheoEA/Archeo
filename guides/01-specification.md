# ArcheoConverter — Spécification

> Source : « ArcheoEA Specifications v2-0 2026-11-23 » (PDF/DOCX, dossier `design/`).
> Version de la solution : 1.0.0 (`ArcheoConverter.__version__`).

## 1. Objectifs

1. Créer une application Python complète et intégrée, **ArcheoConverter**, qui
   permet à l'utilisateur d'importer un ou plusieurs modèles ArchiMate et de
   les stocker en mémoire.
2. Pour chaque modèle : recherche, navigation, visualisation des éléments,
   relations, vues et structures de dossiers.
3. **Migration** : si un seul modèle est chargé, migration d'une version du
   formalisme à une autre (ArchiMate 3.2 → 4.0) ou entre deux formalismes
   différents (BPMN 2 → ArchiMate 3.2).
4. **Comparaison** : si deux modèles sont chargés simultanément, identification
   de toutes les différences et listing des modifications requises pour
   intégrer les éléments d'un modèle dans l'autre (plan d'intégration).
5. Interopérabilité via XML : ArchiMate Model Exchange Format, XMI (UML),
   BPMN 2.0, SysML ; gestion de grands volumes.

## 2. Rôle de l'architecte (contexte métier)

Cartographie des actifs TI et données (domaines, processus, applications,
flux, objets métier, données), stricte adhésion au formalisme ArchiMate ;
transformation SI orientée objectifs stratégiques.

## 3. Étapes de conception et de génération (exigées par le cahier des charges)

| # | Exigence | Implémentation |
| --- | --- | --- |
| 1 | Stockage en mémoire + gestion des modèles ArchiMate + API | `core/models.py`, `core/repository.py`, `api/routers/models.py` |
| 2 | Import / chargement + API | `services/importer.py`, `formalisms/*` (détection + parseurs) |
| 3 | Recherche, navigation, visualisation + API | `services/search.py`, endpoints `/models/{id}/elements`, `/graph`, `/folders` |
| 4 | Différences entre deux modèles + API | `services/comparator.py`, endpoints `/api/v1/compare*` |
| 5 | Export Open Group (complet, partiel, filtré) + API | `services/exporter.py`, `formalisms/archimate/exporter.py`, `POST /models/{id}/export` |
| 6 | Conversion d'un formalisme source vers cible + API | `services/converter.py`, `POST /api/v1/convert` |
| 7 | Synthèse et reporting (modèles + différences) + API | `services/summarizer.py`, endpoints `summary`, `summary/markdown`, compare |
| 8 | Extensions BPMN, UML, SysML (paramètres dédiés) | `formalisms/bpmn`, `formalisms/uml`, `formalisms/sysml` + tables de mapping |

## 4. Règles (contraintes)

* Réponse en anglais dans l'analyse et le code (docstrings/comments en anglais).
* Application **standalone**, entièrement configurable, déployable sur serveur.
* API **compatible OpenAPI** couvrant toutes les fonctions + administration.
* Code Python modulaire et extensible, bonnes pratiques, **typage avancé (Pydantic)**.
* Traitement **en mémoire** privilégié (hiérarchie de modèles Pydantic).
* Commentaires pour chaque module.

## 5. Spécification fonctionnelle détaillée

### 5.1 Import

* Formats acceptés : ArchiMate Model Exchange (3.2/4.0), BPMN 2.0 XML,
  UML XMI 2.x, SysML XMI.
* Détection automatique du formalisme/version (registre `FormalismRegistry`),
  forcée possible (`formalism`, `version`).
* Normalisation en modèle canonique : éléments/relations/dossiers à types
  canoniques kebab-case, attributs spécifiques dans `properties`,
  provenance `__source_tag` / `__source_formalism` / `__converted_from`.
* Garde-fous : taille maximale (`limits.max_upload_mb`), XML malformé → 422
  `model_import_error`, formalisme inconnu → 415, version inconnue → 422,
  doublon d'id → 409 (ou `overwrite=true`), intégrité référentielle vérifiée
  (relations dangling signalées, non fatales), déduplication d'ids.

### 5.2 Recherche / navigation / visualisation

* Recherche plein texte (nom/type/stéréotype/tags) avec scoring et pagination ;
  filtres AND : types, stéréotypes, tags, dossier, propriétés étendues.
* Navigation : voisinage BFS directionnel (`out`/`in`/`both`), profondeur bornée
  (`limits.max_navigation_depth`).
* Graphes : payload nodes/edges pour modèle entier, dossier (avec sous-dossiers)
  ou voisinage ; garde-fou `limits.max_graph_nodes` → 413 `graph_too_large`.

### 5.3 Conversion / migration

* Moteur piloté par **règles déclaratives** (`ConversionRule`) : carte des types
  d'éléments, carte des relations, stéréotypes ajoutés, politiques de repli
  (`keep` | `stereotype` | `drop` pour les éléments, `drop` | `keep` pour les
  relations).
* Règles intégrées : `archimate-32-to-40`, `archimate-40-to-32`
  (`resource` → `technology-resource`), `bpmn-20-to-archimate-{32,40}`,
  `uml-to-archimate-{32,40}`, `sysml-to-archimate-{32,40}`.
* Provenance tracée (`__converted_from`), rapport détaillé (non-mappés,
  durées, comptages), mode `dry_run`.

### 5.4 Comparaison et plan d'intégration

* Stratégies d'appariement : `id`, `name`, `id_then_name` (défaut).
* Rapport : éléments/relations/dossiers ajoutés, supprimés, modifiés
  (diff de champs `FieldChange`), totaux.
* Plan d'intégration : opérations ordonnées (`add_folder`, `update_folder`,
  `remove_folder`, `add_element`, `update_element`, `remove_element`,
  `add_relationship`, `update_relationship`, `remove_relationship`) ;
  additif par défaut, suppressions optionnelles (`include_removals`).
* Application du plan : fusion sur copie profonde du modèle de base, rapport
  d'application (appliquées/ignorées), le modèle original n'est jamais muté.

### 5.5 Export

* Scopes : `full`, `partial` (ids explicites, clôture par dossier),
  `filtered` (types, regex sur nom, stéréotypes, dossiers).
* `target_version` déclenche une conversion en mémoire préalable.
* Sorties : XML Model Exchange (téléchargeable, en-tête `X-Export-Report`)
  ou enveloppe JSON (`format=json`) avec rapport + Markdown.

### 5.6 Synthèse et reporting

* `ModelSummary` : comptages, histogrammes par type, statistiques de dossiers,
  éléments orphelins, relations dangling, stéréotypes/tags distincts.
* `ComparisonSummary` + rendu Markdown (modèle et comparaison).

### 5.7 Administration

* `GET /api/v1/admin/config` (configuration effective),
  `GET /api/v1/admin/stats` (modèles, éléments, relations, dossiers, rapports,
  estimation mémoire, par formalisme, uptime), `POST /api/v1/admin/purge`.
* `GET /api/v1/meta` : identité, capacités, conversions disponibles, documentation.
* `GET /health` : sonde de vivacité.

## 6. Spécification de l'API HTTP

* Base : `/api/v1` ; OpenAPI : `/openapi.json`, Swagger UI : `/docs`, ReDoc : `/redoc`.
* Erreurs : payload structuré `{detail, code, details}` ; statuts HTTP cohérents
  (404 modèle introuvable, 409 déjà-existant/formalismes différents, 413 volume,
  415 formalisme non supporté, 422 validation/erreur de domaine).
* Import : `POST /api/v1/models` (multipart) et `POST /api/v1/models/import` (JSON).
* Le catalogue complet des endpoints, paramètres et options est dans
  `ArcheoConverter_API.xlsx`.

## 7. Configuration

Couche en 3 niveaux (le dernier gagne) : défauts Pydantic → fichier JSON
(`config/app.json`, `ARCHEOCONVERTER_CONFIG`) → variables d'environnement
`ARCHEOCONVERTER__<SECTION>__<CLE>` (valeurs parsées comme JSON si possible).
Sections : `server` (host/port/CORS/workers), `logging` (niveau, fichier
tournant, rotation), `limits` (upload, résultats, profondeur, nœuds),
`formalisms` (namespaces), `conversion`, `comparison`, `ui_enabled`, `data_dir`.

## 8. Critères d'acceptation

* Les 176 tests de `tests/` passent (unitaires + API via client ASGI minimal).
* Allers-retours d'export/import préservent le contenu (stéréotypes, propriétés,
  convention aggregation/association).
* Détection 3.2 vs 4.0 : la présence d'un concept propre 4.0 (`resource`)
  déclenche la version 4.0.
