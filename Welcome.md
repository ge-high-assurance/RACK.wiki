# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to our RACK-in-a-Box software appliance. The goal of our releases is to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface. We are soliciting feedback on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK v2.0 Release Notes

Release v2.0 of our RACK box refines the data model ontology from v1.0 to support:

- Assurance case fragments (personalizable to DO-178C, DO-330 for instance)
- Confidence model (in a relationship or an entity) with ability to specify a "belief" function (avg., max., etc.)
- Analysis results (worse case execution)
- Formal/structured language for requirements (i.e., extracted from requirements text; at least be able to extract the data dictionary)
- Evolution of evidence (i.e., updated results of test case, revision of x, SysML was updated; overall, what's been changed since last date)

We also added an initial cookbook to provide a common usage guide of the RACK data model for data providers and data consumers.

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
