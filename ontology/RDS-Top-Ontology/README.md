# RDS Top Ontology

Models the concepts and relations shared by all RDS parts, following ISO/IEC 81346-1:

- **Identifiers** (`rds:RdsIdentifier`): composite reference designations that link an object to its RDS code and to its context through `ido:partOf` / `ido:hasPart`.
- **Codes** (`rds:RdsCode`): letter codes organized by level of detail (`rds:OneLetterCode`, `rds:TwoLetterCode`, `rds:ThreeLetterCode`) together with the number that distinguishes objects of the same class.
- **Aspects** (`rds:RdsAspect`): function (`=`), product (`-`), location (`+`) and type (`%`), among others.
- **Classifications** (`rds:RdsClassification`): the RDS part or scheme a code belongs to.
- **Mappings** (`rds:RdsMapping`): association nodes linking an entity to its expected code, with provenance and confidence metadata.

Excerpt of the RDS Top Ontology:
![Excerpt of the RDS Top Ontology](../../docs/Figures/RdsTopOntology.png)