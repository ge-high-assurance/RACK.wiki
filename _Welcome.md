# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to use our RACK-in-a-Box software appliance.  The goal of our release is to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface.  We are soliciting feedback on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK Release v7.0 Notes

This release has the following changes:

- Made cli/setup-rack.sh load only core ontology; added cli/setup-arcos.sh to load ARCOS ontology overlays
- Stopped pre-loading Turnstile data; added Turnstile-Ontology/99-Utils/Load-TurnstileData.sh to load it
- Added [ASSIST](https://github.com/ge-high-assurance/RACK/tree/master/assist) tools to collect and ingest activity-related Turnstile data via ASSIST-DC and ASSIST-DI
- Improved RACK ingestion performance and Fuseki reliability
- Added positional arguments to CLI: rack data _clear_ and rack model _clear_
- Moved core and overlay ontologies into separate nodegroups/ingestion subdirectories
- Updated [RACK ontology detailed changelogs](https://github.com/ge-high-assurance/RACK/wiki/RACK-ontology-detailed-changelogs) using RACK migration tool

## RACK Services

RACK is a research-grade database providing a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program.  RACK provides a data ingestion interface for use by ARCOS TA1 performers, a query interface for use by ARCOS TA3 performers, and a data model browsing interface for use by all ARCOS performers.  While RACK aims to support the needs of ARCOS performers, we emphasize that RACK is research-grade software with a preliminary data model.

Use the Command-line Interface (CLI) to initialize RACK, import data from CSV files, and export data to CSV files. Other useful features are also available, documented here:

- [RACK-CLI](documentation.html#RACK-CLI)

You can also visit the SemTK visual graphical query interface here:

- [SPARQLgraph](sparqlGraph/)

If none of these interfaces meet your needs, REST endpoints are available, documented here:

- [NodeGroupService](swagger-ui.html)

## RACK User Guide and Documentation

You can read our RACK wiki.  If you don't know where it is,

- Go to the [RACK Wiki](https://github.com/ge-high-assurance/RACK/wiki/) now.

You also can read an offline copy of the RACK wiki converted to a single HTML file in case you have no access to the online version:

- Read the [RACK Documentation](documentation.html) now.
