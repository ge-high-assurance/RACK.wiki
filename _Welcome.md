# Welcome to RACK-in-a-Box

**R**apid **A**ssurance **C**uration **K**it is a semantic triplestore backed by an ontology. The ontology (or what we also call the data model) is tailored for curating evidence from certification artifacts of software systems. It provides a data ingestion interface for use by data providers whose primary focus is to generate evidence from which assurance arguments can be crafted. RACK also provides a query interface for use by data consumers whose primary focus is the construction of compelling assurance arguments. RACK queries allow users to find evidence related to diverse parts of the target system, understand where that evidence came from, and what the evidence infers about that system.

## RACK Release v12.0 Notes

This release has the following changes:

- Entity resolution release [#848](https://github.com/ge-high-assurance/RACK/pull/848)
- Core ontology changes [#804](https://github.com/ge-high-assurance/RACK/pull/804) [#816](https://github.com/ge-high-assurance/RACK/pull/816) [#834](https://github.com/ge-high-assurance/RACK/pull/834)
- RACK UI improvements [#807](https://github.com/ge-high-assurance/RACK/pull/807) [#814](https://github.com/ge-high-assurance/RACK/pull/814) [#817](https://github.com/ge-high-assurance/RACK/pull/817) [#856](https://github.com/ge-high-assurance/RACK/pull/856) [#857](https://github.com/ge-high-assurance/RACK/pull/857) [#922](https://github.com/ge-high-assurance/RACK/pull/922) [#873](https://github.com/ge-high-assurance/RACK/pull/873) [#875](https://github.com/ge-high-assurance/RACK/pull/875) [#858](https://github.com/ge-high-assurance/RACK/pull/858)
- RACK CLI extensions [#826](https://github.com/ge-high-assurance/RACK/pull/826) [#854](https://github.com/ge-high-assurance/RACK/pull/854) [#868](https://github.com/ge-high-assurance/RACK/pull/868) [#877](https://github.com/ge-high-assurance/RACK/pull/877) [#903](https://github.com/ge-high-assurance/RACK/pull/903) [#913](https://github.com/ge-high-assurance/RACK/pull/913) [#918](https://github.com/ge-high-assurance/RACK/pull/918)
- ASSIST-DC improvements [#828](https://github.com/ge-high-assurance/RACK/pull/828) [#833](https://github.com/ge-high-assurance/RACK/pull/833) [#859](https://github.com/ge-high-assurance/RACK/pull/859)
- RACK box improvements [#825](https://github.com/ge-high-assurance/RACK/pull/825) [#878](https://github.com/ge-high-assurance/RACK/pull/878) [#917](https://github.com/ge-high-assurance/RACK/pull/917) 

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
