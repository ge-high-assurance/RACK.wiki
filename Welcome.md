# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to use our RACK-in-a-Box software appliance. The goal of our release is to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface. We are soliciting feedback on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK Release v4.1 Notes

- [STR ontology](https://github.com/ge-high-assurance/RACK/tree/master/STR-Ontology) overlays
- a set of generic [ingestion nodegroups](https://github.com/ge-high-assurance/RACK/tree/master/nodegroups/ingestion) and [CDRs](https://github.com/ge-high-assurance/RACK/tree/master/nodegroups/CDR)
- Includes the following from v4.0
  - [GrammaTech ontology](https://github.com/ge-high-assurance/RACK/tree/master/GrammaTech-Ontology) overlays
  - SPARQLgraph [union queries](https://github.com/ge-semtk/semtk/wiki/Queries-Advanced-Topics)
  - updated RACK-Ontology file structure (i.e., [Turnstile](https://github.com/ge-high-assurance/RACK/tree/master/Turnstile-Ontology) has been moved out of RACK-Ontology)
  - Turnstile sample data updated with examples of `satisfiedBy` DO-178C objectives. (See [Objective.csv](https://github.com/ge-high-assurance/RACK/blob/master/Turnstile-Ontology/99-Utils/Data/Objective.csv) and the [Objective ingest nodegroup](https://github.com/ge-high-assurance/RACK/blob/master/Turnstile-Ontology/99-Utils/NodeGroups/Ingest-Objective.json).)

## RACK Services

RACK is a research-grade database providing a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program.  RACK provides a data ingestion interface for use by ARCOS TA1 performers, a query interface for use by ARCOS TA3 performers, and a data model browsing interface for use by all ARCOS performers.  While RACK aims to support the needs of ARCOS performers, we emphasize that RACK is research-grade software with a preliminary data model.

You can upload data to be ingested into the RACK database or run queries on the RACK database using the REST endpoints documented here:

- [NodeGroupService](http://localhost:12058/swagger-ui.html) (if needed, use this host's IP address instead of localhost)

You also can visit the SemTK visual graphical query interface here too:

- [SPARQLgraph](../sparqlGraph/)

## RACK User Guide and Documentation

You can read our RACK User's Guide for ARCOS Performers on our RACK wiki.  If you don't know where it is,

- Go to the [RACK Wiki](https://github.com/ge-high-assurance/RACK/wiki/) now.

You also can read an offline copy of the RACK wiki converted to a single HTML file in case you have no access to the RACK wiki:

- Read the [RACK Documentation](documentation.html) now.
