# Documentation

This folder contains the documentation of the RDS ontology network: HTML documentation generated from the ontologies, the figures and tables of the associated article, and the source diagrams.

## Structure

```
docs/
├── Widoco/          HTML documentation of the RDS Ontology generated with Widoco
├── OWLDoc/          Entity-by-entity HTML documentation generated with OWLDoc
├── Figures/         Figures of the ontology network and the use case
├── Tables.xlsx      Tables of the article (prefixes, aspects, metrics, QASAR results)
└── diagrams.drawio  Editable source of the diagrams (draw.io)
```

## Widoco

[`Widoco/index-en.html`](Widoco/index-en.html) is the main documentation page. It describes the ontology metadata, classes, properties and individuals.

## OWLDoc

[`OWLDoc/index.html`](OWLDoc/index.html) provides one page per entity, grouped by type: classes, object properties, data properties, annotation properties, individuals and datatypes. It is useful to browse the hierarchy and the axioms of each entity.

## Figures

| File | Content |
| --- | --- |
| [`ontology_network.jpg`](./Figures/ontology_network.jpg) | Modular design of the ontology network |
| [`RdsTopOntology.png`](./Figures/RdsTopOntology.png) | Main classes and relations of the RDS Top Ontology |
| [`81346-2.png`](./Figures/81346-2.png) | Excerpt of the RDS 81346-2 ontology |
| [`mappings.png`](./Figures/mappings.png) | Mapping classes between entities and RDS codes |
| [`RdsTs.png`](./Figures/RdsTs.png) | Excerpt of the RDS-TS ontology |
| [`aspect_context.png`](./Figures/aspect_context.png) | Aspects of an object (A) and context provided by composite designations (B) |
| [`context.png`](./Figures/context.png) | Context provided by a composite reference designation |
| [`rds_aspect.png`](./Figures/rds_aspect.png) | Function, product and process models |
| [`UseCaseGraphic.png`](./Figures/UseCaseGraphic.png) | Asset of the use case and its context |
| [`UseCase_RDS-OTC.png`](./Figures/UseCase_RDS-OTC.png) | Use case: RDS-TS identifier linked to an OTC identifier |
| [`UseCase_RDS-KKS.png`](./Figures/UseCase_RDS-KKS.png) | Use case: RDS-TS identifier linked to a KKS identifier |

## Tables

[`Tables.xlsx`](Tables.xlsx) contains the data of the article tables, one sheet each:

| Sheet | Content |
| --- | --- |
| `prefixes` | Prefixes and namespaces of the vocabularies used |
| `aspects` | RDS aspects, their prefixes and the corresponding individuals |
| `metrics` | Size metrics of each ontology (axioms, classes, properties, individuals) |
| `QASAR characteristic` | QASAR scores by quality characteristic |
| `QASAR subcharacteristic` | QASAR scores by quality subcharacteristic |
| `QASAR metrics` | Raw and scaled values of the QASAR metrics |

The raw QASAR results are also available in [`../evaluation/QASAR/`](../evaluation/QASAR/).
