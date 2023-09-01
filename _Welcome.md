# Welcome to RACK-in-a-Box

**R**apid **A**ssurance **C**uration **K**it is a semantic triplestore backed by an ontology. The ontology (or what we also call the data model) is tailored for curating evidence from certification artifacts of software systems. It provides a data ingestion interface for use by data providers whose primary focus is to generate evidence from which assurance arguments can be crafted. RACK also provides a query interface for use by data consumers whose primary focus is the construction of compelling assurance arguments. RACK queries allow users to find evidence related to diverse parts of the target system, understand where that evidence came from, and what the evidence infers about that system.

## RACK Release v13.0 Notes

This release has the following changes:

- Scraping Toolkit Enhancements [#969](https://github.com/ge-high-assurance/RACK/pull/969)
- RACK UI Configurations [#943](https://github.com/ge-high-assurance/RACK/pull/943) [#965](https://github.com/ge-high-assurance/RACK/pull/965) [#841](https://github.com/ge-high-assurance/RACK/pull/841)
- RACK UI Cardinality Checks [#988](https://github.com/ge-high-assurance/RACK/pull/988) [#990](https://github.com/ge-high-assurance/RACK/pull/990)
- Automated Manifest Generation [#935](https://github.com/ge-high-assurance/RACK/pull/935)
- Enhanced Manifest Validations and Ingestion Error Reporting [#962](https://github.com/ge-high-assurance/RACK/pull/962) [#937](https://github.com/ge-high-assurance/RACK/pull/937)
- Enable Ingestion Package Loading via SemTK3 Client [#948](https://github.com/ge-high-assurance/RACK/pull/948) [#929](https://github.com/ge-high-assurance/RACK/pull/929)
- Enhanced ASSIST Data Validations [#968](https://github.com/ge-high-assurance/RACK/pull/968) [#981](https://github.com/ge-high-assurance/RACK/pull/981) [#992](https://github.com/ge-high-assurance/RACK/pull/992) [#995](https://github.com/ge-high-assurance/RACK/pull/995) [#996](https://github.com/ge-high-assurance/RACK/pull/996)
- RACK Triplestore Optimization [#932](https://github.com/ge-high-assurance/RACK/pull/932) [#949](https://github.com/ge-high-assurance/RACK/pull/949) [#953](https://github.com/ge-high-assurance/RACK/pull/953)
- Fuseki and CLI Dependency Updates [#952](https://github.com/ge-high-assurance/RACK/pull/952) [#982](https://github.com/ge-high-assurance/RACK/pull/982) [#984](https://github.com/ge-high-assurance/RACK/pull/984) [#978](https://github.com/ge-high-assurance/RACK/pull/978) [#993](https://github.com/ge-high-assurance/RACK/pull/993)
- Turnstile Data Updates and Addition as Release Asset  [#774](https://github.com/ge-high-assurance/RACK/pull/774) [#963](https://github.com/ge-high-assurance/RACK/pull/963) [#950](https://github.com/ge-high-assurance/RACK/pull/950) [#991](https://github.com/ge-high-assurance/RACK/pull/991) [#983](https://github.com/ge-high-assurance/RACK/pull/983) [#966](https://github.com/ge-high-assurance/RACK/pull/966) [#960](https://github.com/ge-high-assurance/RACK/pull/960) [#959](https://github.com/ge-high-assurance/RACK/pull/959)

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
