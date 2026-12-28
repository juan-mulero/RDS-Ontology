# Use case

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
