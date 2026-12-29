# Ontology

This folder contains the OWL ontologies of the RDS ontology network. Each RDS part is modeled as an ontology that imports the RDS Top Ontology and the corresponding submodule per classification scheme.

## Structure

```
ontology/
├── RDS_Ontology.owl                  Integrates all modules and IDO
├── catalog-v001.xml                  Resolves imports to local files
├── RDS-Top-Ontology/
│   └── RDS-Top-Ontology.owl          Basic rules of IEC 81346-1
├── 81346-2/
│   ├── RDS-81346-2Ontology.owl       IEC 81346-2 (imports the submodules)
│   ├── RDS-81346-2ObjectOntology.ttl                 Objects
│   ├── RDS-81346-2LocationOntology.ttl               Spaces (locations)
│   ├── RDS-81346-2InfrastructureObjectOntology.ttl   Infrastructure objects
│   └── catalog-v001.xml
└── RDS-TS/
    ├── RDS-TS-Ontology.owl           RDS-TS (imports Parts 1–3)
    ├── RDS_TS_Part1.ttl              Part 1: infrastructure
    ├── RDS_TS_Part2.ttl              Part 2: objects
    ├── RDS_TS_Part3.ttl              Part 3: areas
    └── catalog-v001.xml
```

![Ontology network](../docs/Figures/ontology_network.jpg)

## Modules

| Ontology | IRI (version 1.1) | Imports |
| --- | --- | --- |
| [RDS Top Ontology](./RDS-Top-Ontology/RDS-Top-Ontology.owl) | `http://infohub.siemens-energy.com/rds-ontology/RdsTopOntology/1.1` | — |
| [RDS 81346-2 Ontology](./81346-2/RDS-81346-2Ontology.owl) | `http://infohub.siemens-energy.com/rds-ontology/Rds81346-2Ontology/1.1` | [RDS Top Ontology](./RDS-Top-Ontology/RDS-Top-Ontology.owl), [Object](./81346-2/RDS-81346-2ObjectOntology.ttl), [Location](./81346-2/RDS-81346-2LocationOntology.ttl) and [Infrastructure Object](./81346-2/RDS-81346-2InfrastructureObjectOntology.ttl) submodules |
| [RDS-TS Ontology](./RDS-TS/RDS-TS-Ontology.owl) | `http://infohub.siemens-energy.com/rds-ontology/RdsTsOntology/1.1` | [RDS Top Ontology](./RDS-Top-Ontology/RDS-Top-Ontology.owl), RDS-TS Parts [1](./RDS-TS/RDS_TS_Part1.ttl), [2](./RDS-TS/RDS_TS_Part2.ttl) and [3](./RDS-TS/RDS_TS_Part3.ttl) |
| [RDS Ontology](./RDS_Ontology.owl) | `http://infohub.siemens-energy.com/rds-ontology/RdsOntology/1.1` | [RDS Top Ontology](./RDS-Top-Ontology/RDS-Top-Ontology.owl), [RDS 81346-2](./81346-2/RDS-81346-2Ontology.owl), [RDS-TS](./RDS-TS/RDS-TS-Ontology.owl), [IDO](https://rds.posccaesar.org/ontology/lis14/ont/core/4.0/LIS-14.ttl) (LIS-14 4.0) |

### RDS Top Ontology

Models the concepts and relations shared by all RDS parts, following ISO/IEC 81346-1:

- **Identifiers** (`rds:RdsIdentifier`): composite reference designations that link an object to its RDS code and to its context through `ido:partOf` / `ido:hasPart`.
- **Codes** (`rds:RdsCode`): letter codes organized by level of detail (`rds:OneLetterCode`, `rds:TwoLetterCode`, `rds:ThreeLetterCode`) together with the number that distinguishes objects of the same class.
- **Aspects** (`rds:RdsAspect`): function (`=`), product (`-`), location (`+`) and type (`%`), among others.
- **Classifications** (`rds:RdsClassification`): the RDS part or scheme a code belongs to.
- **Mappings** (`rds:RdsMapping`): association nodes linking an entity to its expected code, with provenance and confidence metadata.

### RDS 81346-2 Ontology

Specializes the Top Ontology for the classification schemes of ISO/IEC 81346-2, each in its own submodule: objects classified by inherent function, spaces classified by the activity they are designed for, and infrastructure objects.

### RDS-TS Ontology

Specializes the Top Ontology for RDS-TS, an specification used by Siemens Energy for power transmission systems based on ISO/IEC 81346. It follows the same modeling pattern as the RDS 81346-2 ontology.

## Sample codes

ISO/IEC standards and the RDS-TS specification are protected by copyright. Each module therefore includes the full structure of its classification scheme but only a few sample codes. To work with the complete tables, add  with prior authorization the remaining codes as subclasses of the corresponding one-, two- or three-letter code classes, following the pattern of the sample codes.

## Usage

Open `RDS_Ontology.owl` in Protégé to load the whole network. The XML catalogs map each ontology IRI to its local file, so the modules load from the repository; IDO is retrieved from `https://rds.posccaesar.org/ontology/lis14/ont/core/4.0/LIS-14.ttl`. To load a single part, open its main file in the corresponding folder; the local catalog resolves its imports.
