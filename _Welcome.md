# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to use our RACK-in-a-Box software appliance.  The goal of our release is to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface.  We are soliciting feedback on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK Release v10 Notes

This release has the following changes:

- Core Ontology (see also the [detailed changelogs](RACK-core-ontology-detailed-changelogs.md))
  - Cleaned up ontology [#665](https://github.com/ge-high-assurance/RACK/issues/665)
  - Removed SOFTWARE#performedBy and SOFTWARE#compiledBy [#662](https://github.com/ge-high-assurance/RACK/issues/662)
  - Incorporated MITRE CWE into the core ontology [#660](https://github.com/ge-high-assurance/RACK/issues/660)
  - Added range restrictions on wasGeneratedBy for well-known generation activities [#653](https://github.com/ge-high-assurance/RACK/issues/653)
- SRI Overlay
  - Updated SRI.sadl [#676](https://github.com/ge-high-assurance/RACK/issues/676)
  - Checked in SRI-SS.sadl (model for safety and security) [#673](https://github.com/ge-high-assurance/RACK/issues/673)
- RACK CLI, ASSIST, and Report
  - Added nodegroup store and count to import.yaml [#642](https://github.com/ge-high-assurance/RACK/issues/642)
  - Added flags to specify reports in nodegroup interface [#678](https://github.com/ge-high-assurance/RACK/issues/678)
  - Updated ASSIST-DV checks [#641](https://github.com/ge-high-assurance/RACK/issues/641)
  - Added data verification queries into RACK report [#663](https://github.com/ge-high-assurance/RACK/issues/663)
- Turnstile Example
  - Created a new ACTIVITY instance for SoftwareThread [#675](https://github.com/ge-high-assurance/RACK/issues/675)
  - Made corrections to the Turnstile overlay [#672](https://github.com/ge-high-assurance/RACK/issues/672)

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
