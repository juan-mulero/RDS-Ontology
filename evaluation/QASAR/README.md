# Quality evaluation (QASAR)

The ontologies were evaluated with [QASAR](https://semantics.inf.um.es/qasar), a quality assurance tool that integrates OQuaRE, HURON and OntoEnrich. Each ontology of the network was evaluated separately, as well as IDO:

| Folder | Ontology |
| --- | --- |
| `IDO` | Industrial Data Ontology |
| `RDS_Top_Ontology` | RDS Top Ontology |
| `RDS-81346-2Ontology` | RDS 81346-2 Ontology |
| `RDS-TS-Ontology` | RDS-TS Ontology |
| `RDS-Ontology` | Integrated RDS Ontology |

The evaluation was performed twice: on the ontologies with the complete classification tables (`RDS_Ontology/`), which cannot be distributed because of copyright restrictions, and on the published ontologies with sample codes (`RDS_Ontology_sample/`, folders ending in `_sample`). Comparing both shows how the size of the classification tables affects the quality scores.

Each folder contains three CSV files exported from QASAR:

| File | Columns | Content |
| --- | --- | --- |
| `characteristics.csv` | `Characteristic`, `IRI`, `Value` | Scores (1–5) by OQuaRE characteristic and subcharacteristic |
| `metrics.csv` | `Metric`, `IRI`, `Value`, `Scaled Value`, `Class` | Raw and scaled (1–5) value of each metric |
| `issues.csv` | `HostAsset`, `HostAssetLabel`, `Title`, `Severity`, `Metric` | Issues detected for each entity, with their severity (INFO, MINOR, MAJOR, CRITICAL) and the metric that triggered them |

In OQuaRE, scores range from 1 (not acceptable) to 5 (exceeds requirements); 3 is the minimum acceptable value. A summary of these results is in [`../../docs/Tables.xlsx`](../../docs/Tables.xlsx).

The evaluations are also available in the corresponding QASAR projects:
- [RDS Ontology](https://semantics.inf.um.es/qasar/public/projects/6b226d06a2f93d46469bb856)
- [RDS Ontology sample](https://semantics.inf.um.es/qasar/public/projects/6b211fe3a2f93d46469bafab)