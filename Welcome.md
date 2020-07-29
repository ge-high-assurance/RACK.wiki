# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to our RACK-in-a-Box software appliance.  

## RACK v0.1 Release Notes

Release v0.1 of our RACK box was primarily intended to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface.  A major goal of v0.1 was to solicit feedback from prospective users on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK v1.0 Release Notes

Release v1.0 of our RACK box extends the RACKS' data model with temporal properties, classes of documents, functions and classes. It also includes the addition of a number of standards:
* ARP-4754A
* DO-178C
* DO-330
* MIL-STD-881D

RACK is a research-grade database providing a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program.  RACK provides a data ingestion interface for use by ARCOS TA1 performers, a query interface for use by ARCOS TA3 performers, and a data model browsing interface for use by all ARCOS performers.  While RACK aims to support the needs of ARCOS performers, we emphasize that RACK is research-grade software with a preliminary data model.

Your first option for using RACK-in-a-Box is to visit its SPARQLgraph data model browsing interface.  You can perform many of the REST API operations available in RACK-in-a-Box with this thin web client.

- Go to [SPARQLgraph](../sparqlGraph/) now.  (If you have a problem using SPARQLgraph, please check [SPARQLgraph-Startup](https://github.com/ge-high-assurance/RACK/wiki/SPARQLgraph-Startup) for help.)

Your second option for using RACK-in-a-Box is to examine and call some of its REST API endpoints.  Your application can upload data to be ingested into the RACK database or run queries on the RACK database using these REST endpoints.

- Go to [http://localhost:12058/swagger-ui.html](http://localhost:12058/swagger-ui.html) now.  (If the link doesn't work, replace "localhost" with the IP address you used to reach this page and try the link again.)

## RACK User Guide and Documentation

You can read our RACK User's Guide for ARCOS Performers on our RACK wiki.  If you don't know where it is,

- Go to the [RACK Wiki](https://github.com/ge-high-assurance/RACK/wiki/) now.

You also can read an offline copy of the RACK wiki converted to a single HTML file in case you have no access to the RACK wiki:

- Read the [RACK Documentation](documentation.html) now.


