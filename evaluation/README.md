# Evaluation

This folder contains the evaluation of the RDS ontology network: the quality assessment performed with QASAR and the knowledge graphs of the use case.

## Structure

```
evaluation/
├── QASAR/
│   ├── RDS_Ontology/          Results for the ontologies with the complete code tables
│   └── RDS_Ontology_sample/   Results for the published ontologies with sample codes
└── UseCase/
    ├── KG_VscConverter.ttl           Complete use case (RDS-TS, OTC and KKS)
    ├── KG_VscConverter_RDS-OTC.ttl   RDS-TS identifiers linked to OTC identifiers
    └── KG_VscConverter_RDS-KKS.ttl   RDS-TS identifiers linked to KKS identifiers
```

## Quality evaluation (QASAR)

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

In OQuaRE, scores range from 1 (not acceptable) to 5 (exceeds requirements); 3 is the minimum acceptable value. A summary of these results is in [`../docs/Tables.xlsx`](../docs/Tables.xlsx).

## Use case

The use case instantiates a Siemens Energy asset: a VSC converter submodule designated `-TB01-GD01-UA01-GD03` in RDS-TS (product aspect). The designation identifies submodule GD03 in converter tower UA01, in the positive converter arm GD01 of the AC/DC converter TB01.

The knowledge graphs show how:

- The asset and its associated systems are linked to their RDS-TS identifiers;
- Each identifier is linked to its letter code, aspect and classification, and to the identifier of its associated assets through `ido:partOf` / `ido:hasPart`;
- RDS-TS identifiers are linked through `rds:isAssociatedTo` to identifiers from other schemes: the Siemens Energy Object Type Catalog (OTC) and KKS.

| File | Content |
| --- | --- |
| `KG_VscConverter_RDS-OTC.ttl` | Asset, RDS-TS identifiers and their mapping to OTC identifiers |
| `KG_VscConverter_RDS-KKS.ttl` | Asset, RDS-TS identifiers and their mapping to KKS identifiers |
| `KG_VscConverter.ttl` | Both mappings in a single graph |

To explore the use case, load the RDS Ontology and the use case file in Protégé or in a triple store, and run SPARQL queries. For example, to retrieve every identifier associated with the RDS-TS identifier of the submodule:

```sparql
PREFIX rds: <http://infohub.siemens-energy.com/rds-ontology/>

SELECT ?other 
WHERE {
  rds:RdsTsPart2Identifier_Product_TB01_GD01_UA01_GD03 rds:isAssociatedTo ?other .
}
```
