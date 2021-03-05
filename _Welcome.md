# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to use our RACK-in-a-Box software appliance.  The goal of our release is to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface.  We are soliciting feedback on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK Release v5.0 Notes

- Made some changes to RACK ontology (click [here](https://github.com/ge-high-assurance/RACK/wiki/RACK-v5.0-Ontology-Changelog) for more details)
- Updated ASSIST tooling with ability to use additional recognizers
- Updated Turnstile example to use ASSIST for software structure data generation and ingestion
- Pulled process data into extra data graphs with separate names (ARP-475A, DO-330, DO-178C, MIL-STD-881D)
- Updated names of query nodegroups' returned results to follow naming convention (click [here](https://github.com/ge-high-assurance/RACK/blob/master/nodegroups/queries/README.md) for more details)
- Added example to Turnstile illustrating how to provide dateTime information in a CSV file (click [here](https://github.com/ge-high-assurance/RACK/wiki/RACK-dateTime) for more details)
- Added Ada analysis tooling from Galois
- Improved performance for data ingestion and querying
- Scripts and data for loading in Boeing example: RACK V5 is not preloaded with this data but these have been sent to all ARCOS performers.
- Added support for runtime constraints and multiple data-graphs to the RACK CLI (click [here](https://github.com/ge-high-assurance/RACK/wiki/RACK-CLI) for more details)

## RACK Services

RACK is a research-grade database providing a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program.  RACK provides a data ingestion interface for use by ARCOS TA1 performers, a query interface for use by ARCOS TA3 performers, and a data model browsing interface for use by all ARCOS performers.  While RACK aims to support the needs of ARCOS performers, we emphasize that RACK is research-grade software with a preliminary data model.

You can upload data to be ingested into the RACK database or run queries on the RACK database using the REST endpoints documented here:

- [NodeGroupService](swagger-ui.html)

You also can visit the SemTK visual graphical query interface here too:

- [SPARQLgraph](sparqlGraph/)

## RACK User Guide and Documentation

You can read our RACK User's Guide for ARCOS Performers on our RACK wiki.  If you don't know where it is,

- Go to the [RACK Wiki](https://github.com/ge-high-assurance/RACK/wiki/) now.

You also can read an offline copy of the RACK wiki converted to a single HTML file in case you have no access to the RACK wiki:

- Read the [RACK Documentation](documentation.html) now.
