# ArcheoConverter — Documentation

Ce répertoire contient la documentation de la solution **ArcheoConverter**
(moteur d'import, conversion, comparaison et export de modèles
d'architecture d'entreprise).

| Document | Contenu |
| --- | --- |
| [01-specification.md](01-specification.md) | Spécification fonctionnelle et technique (cahier des charges v2-0) |
| [02-conception.md](02-conception.md) | Documentation de conception (architecture, modules, patrons, données) |
| [03-maintenance-exploitation.md](03-maintenance-exploitation.md) | Maintenance et exploitation (installation, configuration, supervision, dépannage) |
| [diagrammes.md](diagrammes.md) | Diagrammes (classes, architecture, structures de données) — sources Mermaid + PNG |
| `ArcheoConverter_Architecture.docx` | Description Word de l'architecture |
| `ArcheoConverter_API.xlsx` | Catalogue Excel des points d'entrée HTTP, paramètres et options |
| `ArcheoConverter_Architecture.pptx` | Diaporama PowerPoint de l'architecture et des modalités d'appel |
| `diagrams/` | Diagrammes PNG (classes, architecture, structures de données) |

## Régénérer la documentation binaire

* `python guides/make_diagrams.py` — redessine les PNG (`guides/diagrams/`) ;
* `python guides/make_office_docs.py` — régénère `.docx` / `.xlsx` / `.pptx`
  (nécessite les wheels dans `.pylibs`, reinstallables via
  `python -m pip download --no-deps -d .wheels openpyxl et_xmlfile lxml Pillow python-pptx`
  puis extraction dans `.pylibs`).

## Résumé express

* **Paquetage** : `ArcheoConverter` (src layout, `pyproject.toml`, Python ≥ 3.13).
* **Pile** : FastAPI/Starlette, Pydantic v2, uvicorn ; tests sous pytest.
* **Fonctions** : import multi-formalismes (ArchiMate 3.2/4.0, BPMN 2.0, UML 2.5,
  SysML 1.4), stockage **en mémoire**, recherche/navigation/visualisation,
  migration inter-version et inter-formalismes, comparaison de deux modèles,
  plan d'intégration et son application, export Open Group (complet/partiel/filtré),
  synthèse et reporting (JSON + Markdown), API OpenAPI et UI web minimale.
* **Tests** : 176 tests (23 fichiers) — tous verts.
