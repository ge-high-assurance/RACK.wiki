# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to use our RACK-in-a-Box software appliance.  The goal of our release is to familiarize ARCOS users with RACK's data model, data ingestion interface, and query interface.  We are soliciting feedback on the kind of data that should be supported in RACK's data model, the usability of the data ingestion interface, and the expressivity of the query language.

## RACK Release v10.9 Notes

This release has the following changes:

* Update CPS.sadl by @AbhaMoitra in https://github.com/ge-high-assurance/RACK/pull/704
* fix rack-migration re. PEP508 by @Ptival in https://github.com/ge-high-assurance/RACK/pull/706
* Support semtk's class-derived ingestion mechanism by @glguy in https://github.com/ge-high-assurance/RACK/pull/709
* Fixed errors in Load-TurnstileData by @cuddihyge in https://github.com/ge-high-assurance/RACK/pull/705
* cli: Add --triple-store-type flag by @glguy in https://github.com/ge-high-assurance/RACK/pull/723
* Ontology vis and overlay checking by @AbhaMoitra in https://github.com/ge-high-assurance/RACK/pull/724
* Update turnstile data generation to use new automatic CDRs by @glguy in https://github.com/ge-high-assurance/RACK/pull/728
* Add IDD message-signal data-dictionary support to Boeing ontology by @glguy in https://github.com/ge-high-assurance/RACK/pull/729
* bump cli requirements by @glguy in https://github.com/ge-high-assurance/RACK/pull/738
* Add an import manifest format/command by @glguy in https://github.com/ge-high-assurance/RACK/pull/746
* Add RACK UI by @weisenje in https://github.com/ge-high-assurance/RACK/pull/752
* Capture manifest structure into its own class by @glguy in https://github.com/ge-high-assurance/RACK/pull/753
* Make model-graphs configurable in rack cli by @glguy in https://github.com/ge-high-assurance/RACK/pull/755
* Stk autogeneration by @russell-d-e in https://github.com/ge-high-assurance/RACK/pull/749
* [ASSIST] Update analyze for recent changes in core ASSIST functionality. by @kquick in https://github.com/ge-high-assurance/RACK/pull/710
* Improve RACK UI code patterns by @weisenje in https://github.com/ge-high-assurance/RACK/pull/764
* RACK UI: show manifest details before loading, add default graph option by @weisenje in https://github.com/ge-high-assurance/RACK/pull/765
* RACK UI: Consolidate 2 callbacks. Move styles to css by @weisenje in https://github.com/ge-high-assurance/RACK/pull/769
* RACK UI: display package description if available from manifest by @weisenje in https://github.com/ge-high-assurance/RACK/pull/770
* RACK UI: add capability to load Turnstile data, run ASSIST data verification by @weisenje in https://github.com/ge-high-assurance/RACK/pull/777
* updates Boeing ontology overlay for IDD and Tests by @AbhaMoitra in https://github.com/ge-high-assurance/RACK/pull/732
* Compile SADL files by @tuxji in https://github.com/ge-high-assurance/RACK/pull/778

## RACK Services

RACK is a research-grade database providing a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program.  RACK provides a data ingestion interface for use by ARCOS TA1 performers, a query interface for use by ARCOS TA3 performers, and a data model browsing interface for use by all ARCOS performers.  While RACK aims to support the needs of ARCOS performers, we emphasize that RACK is research-grade software with a preliminary data model.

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
