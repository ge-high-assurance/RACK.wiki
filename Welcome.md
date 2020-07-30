# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to our RACK-in-a-Box software appliance.  

## RACK v0.1 Release Notes

Release v0.1 of our RACK box was primarily intended to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface.  A major goal of v0.1 was to solicit feedback from prospective users on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK v1.0 Release Notes

Release v1.0 of our RACK box extends the data model with temporal properties, classes of documents, functions and classes. It also includes the addition of a number of standards:
* ARP-4754A
* DO-178C
* DO-330
* MIL-STD-881D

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
