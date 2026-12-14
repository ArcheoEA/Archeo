# ArcheoConverter — Diagrammes

Sources **Mermaid** (rendu GitHub/VS Code/mmdc) + PNG générés (dossier
`guides/diagrams/`, script `guides/make_diagrams.py`).

## 1. Diagramme de classes (noyau + services)

```mermaid
classDiagram
    class Model {
        +ModelMetadata metadata
        +dict elements
        +dict relationships
        +dict folders
        +get_element(id) ModelElement
        +elements_of_type(type) list
        +dangling_relationship_ids() list
        +summary() dict
    }
    class ModelMetadata {
        +str model_id
        +str name
        +str formalism
        +str version
        +datetime imported_at
    }
    class ModelElement {
        +str id
        +str name
        +str type
        +list stereotypes
        +str visibility
        +str folder_id
        +dict properties
    }
    class ModelRelationship {
        +str id
        +str source
        +str target
        +str type
        +bool aggregation
        +dict properties
    }
    class ModelFolder {
        +str id
        +str name
        +str kind
        +str parent_id
        +list element_ids
        +list relationship_ids
    }
    class ModelRepository {
        -dict _models
        -RLock _lock
        +ReportStore reports
        +add(model, overwrite)
        +get(id) Model
        +list() list
        +remove(id) bool
        +stats() dict
    }
    class ReportStore {
        +store(id, kind, payload)
        +get(id) dict
        +list(kind) list
        +clear(kind) int
    }
    class FormalismHandler {
        <<abstract>>
        +str formalism
        +tuple supported_versions
        +detect(content, filename) str|None
        +parse(content, filename, ...) ParsedModel
    }
    class FormalismRegistry {
        +register(handler, version)
        +handler(formalism, version)
        +detect(content, filename) tuple
    }
    class ParsedModel {
        +str formalism
        +list elements
        +list relationships
        +list folders
        +to_model() Model
    }
    class ImportService
    class SearchService {
        +search(model, query, filters) SearchPage
        +neighbors(model, id, direction, depth) GraphPayload
        +folder_graph(model, folder_id) GraphPayload
        +model_graph(model, types) GraphPayload
    }
    class ConversionService {
        +convert(model, target, ...) ConversionOutcome
        +convert_in_memory(model, target) tuple
    }
    class ConversionRuleRegistry {
        +register(rule)
        +find(src_f, src_v, tgt_f, tgt_v) ConversionRule
    }
    class ConversionRule {
        +str id
        +dict element_map
        +dict relationship_map
        +str element_fallback
    }
    class ComparatorService {
        +compare(base, other, match_by) ComparisonResult
        +integration_plan(base, source) IntegrationPlan
        +apply_plan(base, plan) tuple
    }
    class ExportService {
        +export(model, request) tuple~bytes,ExportReport~
    }
    class SummarizerService {
        +summarize(model) ModelSummary
        +summarize_comparison(result) ComparisonSummary
        +render_markdown(summary) str
    }
    class ArchiMateExporter {
        +export(model, version, selection) ExportResult
    }
    class ArchiMateHandler
    class BpmnHandler
    class UmlHandler
    class SysmlHandler
    class AppState {
        +AppConfig config
        +ModelRepository repository
        +FormalismRegistry formalisms
        +ConversionRuleRegistry conversions
        +services...
    }

    Model "1" *-- "1" ModelMetadata
    Model o-- ModelElement
    Model o-- ModelRelationship
    Model o-- ModelFolder
    ModelRepository o-- Model
    ModelRepository *-- ReportStore
    FormalismRegistry o-- FormalismHandler
    FormalismHandler <|-- ArchiMateHandler
    FormalismHandler <|-- BpmnHandler
    FormalismHandler <|-- UmlHandler
    FormalismHandler <|-- SysmlHandler
    FormalismHandler --> ParsedModel
    ParsedModel --> Model
    ImportService --> FormalismRegistry
    ImportService --> ModelRepository
    SearchService --> Model
    ConversionService --> ConversionRuleRegistry
    ConversionRuleRegistry o-- ConversionRule
    ComparatorService --> Model
    ExportService --> ConversionService
    ExportService --> ArchiMateExporter
    SummarizerService --> Model
    AppState --> ModelRepository
    AppState --> ImportService
    AppState --> SearchService
    AppState --> ConversionService
    AppState --> ComparatorService
    AppState --> SummarizerService
    AppState --> ExportService
```

## 2. Architecture applicative (couches)

```mermaid
flowchart TB
    subgraph Client["Clients"]
        UI["UI web / (index.html, app.js)"]
        EXT["Outils API (Insomnia, Bruno, ApiDog...)"]
        LB["Reverse-proxy / orchestrateur"]
    end
    subgraph ASGI["FastAPI application (create_app factory)"]
        CORS["CORSMiddleware"]
        ERR["Gestionnaires d'erreurs domaine/validation"]
        R["Routers: meta / models / convert / compare / admin / ui"]
        DEP["deps.get_state -> AppState"]
    end
    subgraph SVC["Services"]
        IMP["ImportService"]
        SCH["SearchService"]
        CVT["ConversionService"]
        CMP["ComparatorService"]
        SUM["SummarizerService"]
        EXP["ExportService"]
    end
    subgraph CORE["Noyau"]
        REPO["ModelRepository (RLock, en mémoire)"]
        RS["ReportStore"]
        MDL["Model canonique (Pydantic)"]
    end
    subgraph FORM["Formalismes (extensible)"]
        REG["FormalismRegistry"]
        ARCH["archimate: types/parser/exporter"]
        BPMN["bpmn parser+mapper"]
        UML["uml parser+mapper (XMI)"]
        SYS["sysml parser+mapper (XMI)"]
    end
    CFG["config.py (JSON + env ARCHEOCONVERTER__)"]
    LOG["logging_config.py (root archeoconverter)"]

    UI -->|HTTP/JSON| CORS --> ERR --> R --> DEP
    EXT -->|HTTP/JSON| CORS
    LB --> ASGI
    R --> IMP & SCH & CVT & CMP & SUM & EXP
    IMP --> REG --> ARCH & BPMN & UML & SYS
    IMP --> REPO
    SCH --> MDL
    CVT --> CMP
    EXP --> CVT
    REPO --> MDL
    REPO --> RS
    CFG --> ASGI
    LOG --> ASGI
```

## 3. Séquence — import d'un modèle

```mermaid
sequenceDiagram
    participant C as Client (UI/API)
    participant API as Router /api/v1/models
    participant IMP as ImportService
    participant REG as FormalismRegistry
    participant H as Handler (archimate/bpmn/uml/sysml)
    participant REPO as ModelRepository

    C->>API: POST multipart (file, model_id?, formalism?, version?)
    API->>IMP: import_content(content, ...)
    IMP->>IMP: limite de taille (413), contenu vide (422)
    alt formalism/version forcés
        IMP->>REG: default_version(formalism)
    else détection
        IMP->>REG: detect(content, filename)
        REG->>H: detect() (bpmn/uml/sysml d'abord, archimate en dernier)
        REG-->>IMP: (formalism, version) ; XML malformé -> ModelImportError 422
    end
    IMP->>H: parse(content, filename, version, name, model_id)
    H-->>IMP: ParsedModel (éléments/relations/dossiers natifs)
    IMP->>IMP: to_model() -> Model canonique
    IMP->>IMP: _ensure_unique_ids() (re-keying des dicts)
    IMP->>IMP: _finalize() (liens dossiers, dangling -> warnings)
    IMP->>REPO: add(model, overwrite)
    IMP-->>API: ImportResult
    API-->>C: 201 JSON (+ payload d'erreurs structuré le cas échéant)
```

## 4. Séquence — comparaison, plan d'intégration, application

```mermaid
sequenceDiagram
    participant C as Client
    participant CMP as ComparatorService
    participant REPO as ModelRepository
    participant SUM as SummarizerService

    C->>CMP: compare(base, other, match_by)
    CMP->>CMP: appariement id/name/id_then_name (_match_ids)
    CMP-->>C: ComparisonResult (added/removed/modified + totals)
    C->>CMP: integration_plan(base, source, include_removals?)
    CMP-->>C: IntegrationPlan (opérations ordonnées + summary)
    C->>CMP: apply via POST /compare/apply
    CMP->>CMP: apply_plan(copie profonde du base)
    CMP-->>REPO: replace(merged)
    C->>SUM: summarize_comparison / render_markdown
```

## 5. Structures de données significatives

```mermaid
erDiagram
    MODEL ||--|| MODEL_METADATA : "metadata"
    MODEL ||--o{ MODEL_ELEMENT : "elements (dict par id)"
    MODEL ||--o{ MODEL_RELATIONSHIP : "relationships (dict par id)"
    MODEL ||--o{ MODEL_FOLDER : "folders (dict par id)"
    MODEL_FOLDER ||--o{ MODEL_FOLDER : "parent_id (arbre)"
    MODEL_FOLDER }o--o{ MODEL_ELEMENT : "element_ids"
    MODEL_RELATIONSHIP }o--|| MODEL_ELEMENT : "source/target"
    MODEL_ELEMENT ||--o{ PROPERTIES : "properties (__source_tag, __tags, __converted_from)"
    MODEL_METADATA {
        string model_id
        string name
        string formalism
        string version
        string source_file
        datetime imported_at
    }
    MODEL_ELEMENT {
        string id
        string name
        string type "canonique kebab-case"
        list stereotypes
        string visibility
        string folder_id
    }
    MODEL_RELATIONSHIP {
        string id
        string source
        string target
        string type
        bool aggregation
        string qualified_name
    }
    MODEL_FOLDER {
        string id
        string name
        string kind
        string parent_id
        list element_ids
        list relationship_ids
    }
```

## 6. PNG générés

* `diagrams/classes.png` — vue classes (noyau/services/formalismes).
* `diagrams/architecture.png` — architecture en couches.
* `diagrams/data_structures.png` — structures de données et relations.
