# Evaluation

This folder contains the evaluation of the RDS ontology network: the quality assessment performed with QASAR (structural quality and logical correctness), the knowledge graphs of the use case (applicability), and competency queries (functional adequacy).

## Structure

```
evaluation/
├── QASAR/
│   ├── RDS_Ontology/          Results for the ontologies with the complete code tables
│   └── RDS_Ontology_sample/   Results for the published ontologies with sample codes
└── UseCase/
│   ├── KG_VscConverter.ttl           Complete use case (RDS-TS, OTC and KKS)
│   ├── KG_VscConverter_RDS-OTC.ttl   RDS-TS identifiers linked to OTC identifiers
│   └── KG_VscConverter_RDS-KKS.ttl   RDS-TS identifiers linked to KKS identifiers
└── CompetencyQuestions/
    └── CompetencyQueries.txt           SPARQL queries of the five competency questions
    └── CompetencyQueries_Results.xlsx  Results of the queries (one sheet per question)
    └── Output_CSV_files                Results of the queries exported from GraphDB as CSV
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


## Competency questions

The functional adequacy of the network was assessed with five competency questions (CQs), formulated as SPARQL queries over the use case. Each query was run in GraphDB on a repository containing the integrated RDS Ontology and `UseCase/KG_VscConverter.ttl`. The queries are in [`CompetencyQuestions/CompetencyQueries.txt`](CompetencyQuestions/CompetencyQueries.txt), and their results in [`CompetencyQuestions/CompetencyQuestions_Results.xlsx`](CompetencyQuestions/CompetencyQuestions_Results.xlsx) and [`CompetencyQuestions/Output_CSV_files/`](CompetencyQuestions/Output_CSV_files/).

| CQ | Question | What the query exercises | Result |
| --- | --- | --- | --- |
| CQ1 | Which asset does the RDS identifier `-TB01-GD01-UA01-GD03` designate, and what is the RDS aspect and classification used in the identification? | Identifier class hierarchy (`rdfs:subClassOf*`), property hierarchy (`rdfs:subPropertyOf*`), aspect and classification of the identifier | `VscConverterSubmodule_UseCase` (`ido:System`, `VscConverterSubmodule`), product aspect, RDS-TS |
| CQ2 | Which other identifiers are associated with this identifier, and what types are they? | Correspondences between identification schemes (`rds:isAssociatedTo`) | `OtcObjectTypeIdentifier_GD111` (OTC) and `KksIdentifier_21BAE01GU001-U01` (KKS) |
| CQ3 | Which systems is the asset (transitively) part of, and what are their corresponding RDS identifiers? | Transitive partonomy (`ido:partOf+`), traversed in two ways: through the identifiers and through the systems | Both queries return the same result: converter tower (`…_TB01_GD01_UA01`), positive converter arm (`…_TB01_GD01`) and AC/DC converter (`…_TB01`) |
| CQ4 | Which assets are classified in code class G (RDS-TS Part 2) or any of its subclasses, and what do these codes mean? | Letter-code taxonomy (`rdfs:subClassOf*`) and code definitions | Submodule and positive converter arm, both classified as `GD` (Initiation of an electrical energy flow by electrical voltage; VSC converter; VSC converter module) |
| CQ5 | To which catalog or standard do the identifiers associated with the CQ1 asset belong, and what ontologies model them? | Common identifier property (`cdm-id:hasComplexIdentifier`) and provenance of the identifier classes (`rdfs:isDefinedBy`) | RDS-TS (RDS-TS Part 2 ontology), OTC (OTC Object Type ontology) and KKS (KKS ontology) |

The queries use property paths (`rdfs:subClassOf*`, `rdfs:subPropertyOf*`, `ido:partOf+`), so they return the same results with or without reasoning enabled in the triple store.

<details>
<summary>SPARQL queries</summary>

```sparql
PREFIX rdf:       <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs:      <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ido:       <http://rds.posccaesar.org/ontology/lis14/rdl/>
PREFIX rds:       <http://infohub.siemens-energy.com/rds-ontology/>
PREFIX cdm-id:    <http://infohub.siemens-energy.com/identifiers#>
PREFIX equipment: <http://infohub.siemens-energy.com/equipment#>
```

**CQ1.** Which asset does the RDS identifier `-TB01-GD01-UA01-GD03` designate, and what is the RDS aspect and classification used in the identification?

```sparql
SELECT DISTINCT ?RdsIdentifier ?asset ?assetType ?aspect ?classification
WHERE {
  ?RdsIdentifiers rdfs:subClassOf* rds:RdsIdentifier .
  ?RdsIdentifier rdf:type ?RdsIdentifiers .
  FILTER (STRENDS(STR(?RdsIdentifier), "TB01_GD01_UA01_GD03"))

  ?asset ?hasID ?RdsIdentifier .
  ?hasID rdfs:subPropertyOf* rds:hasRdsIdentifier .

  OPTIONAL { ?asset rdf:type ?assetType }
  OPTIONAL { ?RdsIdentifier rds:hasRdsAspect ?aspect }
  OPTIONAL { ?RdsIdentifier rds:hasRdsClassification ?classification }
}
```

**CQ2.** Which other identifiers are associated with this identifier, and what types are they?

```sparql
SELECT DISTINCT ?OtherID ?TypeID
WHERE {
  rds:RdsTsPart2Identifier_Product_TB01_GD01_UA01_GD03 rds:isAssociatedTo ?OtherID .
  ?OtherID rdf:type ?TypeID .
}
```

**CQ3.** Which systems is the asset (transitively) part of, and what are their corresponding RDS identifiers?

By partonomy of identifiers:
```sparql
SELECT DISTINCT ?system ?RdsIdentifier
WHERE {
  ?hasRdsID rdfs:subPropertyOf* rds:hasRdsIdentifier .
  rds:RdsTsPart2Identifier_Product_TB01_GD01_UA01_GD03 ido:partOf+ ?RdsIdentifier .
  ?system ?hasRdsID ?RdsIdentifier .
}
```

By partonomy of systems:
```sparql
SELECT DISTINCT ?system ?RdsIdentifier
WHERE {
  ?hasRdsID rdfs:subPropertyOf* rds:hasRdsIdentifier .
  ?asset ?hasRdsID rds:RdsTsPart2Identifier_Product_TB01_GD01_UA01_GD03 ;
    ido:partOf+ ?system .
  ?system ?hasRdsID ?RdsIdentifier .
}
```

**CQ4.** Which assets are classified in code class G (RDS-TS Part 2) or any of its subclasses, and what do these codes mean?

```sparql
SELECT ?asset ?RdsCode (GROUP_CONCAT(DISTINCT ?meaning; separator="\n") AS ?meanings)
WHERE {
  ?RdsCode rdfs:subClassOf* rds:RdsTsPart2_G ;
    rdfs:comment ?meaning .
  FILTER (lang(?meaning) = "en")

  ?asset rds:hasRdsTsPart2Code ?inst_RdsCode ;
    rdf:type ido:System .
  ?inst_RdsCode rdf:type ?RdsCode .
}
GROUP BY ?asset ?RdsCode
```

**CQ5.** To which catalog or standard do the identifiers associated with the CQ1 asset belong, and what ontologies model them?

```sparql
SELECT DISTINCT ?ComplexIdentifier ?ComplexIdentifierType ?Ontology
WHERE {
  ?hasComplexIdentifier rdfs:subPropertyOf* cdm-id:hasComplexIdentifier .
  equipment:VscConverterSubmodule_UseCase ?hasComplexIdentifier ?ComplexIdentifier .
  ?ComplexIdentifier rdf:type ?ComplexIdentifierType .
  ?ComplexIdentifierType rdfs:isDefinedBy ?Ontology .
}
```

</details>