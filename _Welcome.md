# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to use our RACK-in-a-Box. RACK is a database providing a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program. It contains a data ingestion interface for use by ARCOS TA1 performers, a query interface for use by ARCOS TA3 performers, and a data model browsing interface for use by all ARCOS performers. Additionally, we offer a suite of tools for data curation and assurance interpretation. While RACK aims to support the needs of ARCOS performers, we emphasize that it is research-grade software with an evolving data model.

## RACK Release v10.9 Notes

This release has the following changes:

* RACK UI [#752](https://github.com/ge-high-assurance/RACK/pull/752) [#764](https://github.com/ge-high-assurance/RACK/pull/764) [#765](https://github.com/ge-high-assurance/RACK/pull/765) [#769](https://github.com/ge-high-assurance/RACK/pull/769) [#770](https://github.com/ge-high-assurance/RACK/pull/770) [#777](https://github.com/ge-high-assurance/RACK/pull/777)
* Option to load into default graph (for performance) [#761](https://github.com/ge-high-assurance/RACK/issues/761)
* Connection dialog box [#742](https://github.com/ge-high-assurance/RACK/issues/742)
* Loading via manifest [#746](https://github.com/ge-high-assurance/RACK/pull/746
) [#753](https://github.com/ge-high-assurance/RACK/pull/753
)
* Missing columns warning on ingestion [#713](https://github.com/ge-high-assurance/RACK/issues/713)
* Ingestion by class [#709](https://github.com/ge-high-assurance/RACK/pull/709
)
* Updates Scraping Toolkit with ingestion by class [#749](https://github.com/ge-high-assurance/RACK/pull/749)
* Handles SPARQL generation for nodegroup with cycles [#684](https://github.com/ge-high-assurance/RACK/issues/684)

## RACK Services

Use the **RACK-UI** to initilize RACK, load, or verify data. It can be found at:
- [RACK-UI](http://localhost:8050) when the docker container is running, or
- _http://your-ip-address:8050_ for some other installation configurations

The Command-line Interface (CLI) can be used for custom or complex operations including initializing RACK, importing data from CSV files, and exporting data to CSV files. Other useful features are also available, documented here:

- [RACK-CLI](documentation.html#RACK-CLI)

You can also visit the SemTK visual graphical query interface here:

- [SPARQLgraph](sparqlGraph/)

If none of these interfaces meet your needs, REST endpoints are available, documented here:

- [NodeGroupService](swagger-ui.html)

## RACK User Guide and Documentation

Full documentation is available online in the [RACK Wiki](https://github.com/ge-high-assurance/RACK/wiki/).

An offline copy of the RACK wiki is [here](documentation.html).
