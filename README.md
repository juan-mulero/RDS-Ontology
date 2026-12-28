# RDS-Ontology

**Reference Designation System Ontology for the ISO/IEC 81346 series.**

This repository contains a modular OWL ontology network that formalizes the Reference Designation System (RDS) defined in the ISO/IEC 81346 series and aligns it with the Industrial Data Ontology (IDO, ISO 23726-3). The network makes explicit the aspects, classification hierarchy and partonomy encoded in RDS reference designations, and links them to the assets they designate and to identifiers from other schemes, such as proprietary catalogs or KKS.

## Ontology network

| Module | Description | File |
| --- | --- | --- |
| RDS Top Ontology | Basic rules shared by all RDS parts (IEC 81346-1): identifiers, codes, aspects, classifications and mappings. | [`ontology/RDS-Top-Ontology/`](ontology/RDS-Top-Ontology/) |
| IEC 81346-2 Ontology | Classification of objects, spaces (locations) and infrastructure objects, one submodule per scheme. | [`ontology/81346-2/`](ontology/81346-2/) |
| RDS-TS Ontology | Siemens Energy specification for power transmission systems: Part 1 (infrastructure), Part 2 (objects) and Part 3 (areas). | [`ontology/RDS-TS/`](ontology/RDS-TS/) |
| RDS Ontology | Imports all modules and IDO into a single ontology. | [`ontology/RDS_Ontology.owl`](ontology/RDS_Ontology.owl) |

![Ontology network](./docs/Figures/ontology_network.jpg)

> **Note on copyright.** ISO/IEC standards, and the RDS-TS specification, are protected by copyright. The published ontologies therefore contain the structure of each classification scheme and a small set of sample codes, not the complete classification tables.

## Repository structure

RDS-Ontology:
- [ontology/](./ontology/): OWL/Turtle files of the ontology network and XML catalogs
- [docs/](./docs/): Documentation (Widoco, OWLDoc), figures and tables
- [evaluation/](./evaluation/): Quality evaluation (QASAR) and use case knowledge graphs

Each folder has its own README with further details.

## Quick start

1. Clone the repository:
   ```
   git clone https://github.com/juan-mulero/RDS-Ontology.git
   ```
2. Open `ontology/RDS_Ontology.owl` in [Protégé](https://protege.stanford.edu/). The `catalog-v001.xml` files resolve the imports to the local files, so the whole network loads without network access, except IDO, which is retrieved from its official location.
3. To work with a single module, open its main file (for example, `ontology/81346-2/RDS-81346-2Ontology.owl`).

The use case in [`evaluation/UseCase/`](evaluation/UseCase/) shows how to instantiate the ontologies for a VSC converter submodule designated `-TB01-GD01-UA01-GD03` and how to link its RDS identifier to OTC and KKS identifiers.

## Documentation

- HTML documentation generated with Widoco: [`docs/Widoco/index-en.html`](docs/Widoco/index-en.html)
- Entity-by-entity documentation generated with OWLDoc: [`docs/OWLDoc/index.html`](docs/OWLDoc/index.html)

## How to cite

If you use these ontologies, please cite:

> J. Mulero-Hernández, A. García Castro, J. T. Fernández-Breis. *ISO/IEC 81346 Ontology: Semantic Modeling of Compositional and Hierarchical Identifiers in Industrial Assets.* [Journal, year, DOI].

## Authors

- Juan Mulero-Hernández (University of Murcia) - ORCID: [0000-0002-6818-3443](https://orcid.org/0000-0002-6818-3443)
- Javier Steven Granda-Ferrero (University of Murcia) - ORCID: [0000-0002-6769-5236](https://orcid.org/0000-0002-6769-5236)
- Alexander García Castro (Siemens Energy)
- Jesualdo Tomás Fernández-Breis (University of Murcia) - ORCID: [0000-0002-7558-2880](https://orcid.org/0000-0002-7558-2880)

## License

See [LICENSE](LICENSE).