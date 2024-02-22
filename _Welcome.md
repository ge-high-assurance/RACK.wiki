# Welcome to RACK-in-a-Box

**R**apid **A**ssurance **C**uration **K**it is a semantic triplestore backed by an ontology. The ontology (or what we also call the data model) is tailored for curating evidence from certification artifacts of software systems. It provides a data ingestion interface for use by data providers whose primary focus is to generate evidence from which assurance arguments can be crafted. RACK also provides a query interface for use by data consumers whose primary focus is the construction of compelling assurance arguments. RACK queries allow users to find evidence related to diverse parts of the target system, understand where that evidence came from, and what the evidence infers about that system.

## RACK Release v14.0 Notes

This release has the following changes:

- New features: 
   - Verify shapes of data via SHACL (in SPARQLgraph, Explore Tab, Explore mode="SHACL Validation")
   - CLI command for SHACL results [#1008](https://github.com/ge-high-assurance/RACK/pull/1008)
- Enhancements:
   - Better error message when ingesting data that produces a too-long insert query
   - SemTK cardinality violation information accessible to other tools in the RACK ecosystem [#986](https://github.com/ge-high-assurance/RACK/issues/986)

## Getting Started

You can use the **RACK-UI** to initialize RACK, load, or verify data:

- [RACK-UI](http://localhost:8050)

You can use the RACK Command-line Interface (CLI) for custom or complex operations including initializing RACK, importing data from CSV files, and exporting data to CSV files. Other useful features are also available, documented here:

- [RACK-CLI](documentation.html#RACK-CLI)

You can visit the SemTK visual graphical query interface here:

- [SPARQLgraph](sparqlGraph/)

If none of these interfaces meet your needs, REST endpoints are available, documented here:

- [NodeGroupService](swagger-ui.html)

We also provide an Eclipse-based IDE:

- [RITE](https://github.com/ge-high-assurance/RITE) 

## RACK User Guide and Documentation

Full documentation is available online in the [RACK Wiki](https://github.com/ge-high-assurance/RACK/wiki/).

An offline copy of the RACK wiki is [here](documentation.html).
