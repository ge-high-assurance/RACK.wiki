# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to use our RACK-in-a-Box software appliance.  The goal of our release is to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface.  We are soliciting feedback on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK Release v5.1 Notes

This release has the following changes:

- Ontology changes
  - MODEL ontology extension ([#299](https://github.com/ge-high-assurance/RACK/pull/299))
  - In STR-Ontology, StrInPort and StrOutPort are subtypes of StrPort
- Migration tool for nodegroups across ontology changes - Beta version ([#323](https://github.com/ge-high-assurance/RACK/pull/323))
- Enhanced nodegroup error detection in SemTK SPARQLgraph
- Quicker RACK-in-a-Box startup ([#315](https://github.com/ge-high-assurance/RACK/issues/315))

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
