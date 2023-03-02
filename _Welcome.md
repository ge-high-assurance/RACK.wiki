# Welcome to RACK-in-a-Box

Our ARCOS TA2 team welcomes you to use our RACK-in-a-Box. RACK is a database providing a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program. It contains a data ingestion interface for use by ARCOS TA1 performers, a query interface for use by ARCOS TA3 performers, and a data model browsing interface for use by all ARCOS performers. Additionally, we offer a suite of tools for data curation and assurance interpretation. While RACK aims to support the needs of ARCOS performers, we emphasize that it is research-grade software with an evolving data model.

## RACK Release v12.0 Notes

This release has the following changes:

- suppress warnings on arcos setup by @kityansiu in https://github.com/ge-high-assurance/RACK/pull/796
- Add SPARQLgraph report verification to RACK UI by @weisenje in https://github.com/ge-high-assurance/RACK/pull/807
- rebase EntityResolution Branch to latest master by @russell-d-e in https://github.com/ge-high-assurance/RACK/pull/809
- resolve errors in LM.sadl found by ASSIST-DV regarding property overload by @kityansiu in https://github.com/ge-high-assurance/RACK/pull/805
- adding vim to Docker by @Ptival in https://github.com/ge-high-assurance/RACK/pull/806
- add optimize.sh and set up Docker with tdbstats by @Ptival in https://github.com/ge-high-assurance/RACK/pull/811
- Show list of graphs on RACK UI main page by @weisenje in https://github.com/ge-high-assurance/RACK/pull/814
- change to ingestion by class on NIST, CWE, and ARCOS data by @kityansiu in https://github.com/ge-high-assurance/RACK/pull/794
- Initial claims ontology by @glguy in https://github.com/ge-high-assurance/RACK/pull/804
- Incorporate claims enumerations into ARCOS manifest by @glguy in https://github.com/ge-high-assurance/RACK/pull/816
- Display triple counts on main page of RACK UI by @weisenje in https://github.com/ge-high-assurance/RACK/pull/817
- Run Docker and VirtualBox the same way by @tuxji in https://github.com/ge-high-assurance/RACK/pull/825
- Add copygraph cli command and manifest action by @glguy in https://github.com/ge-high-assurance/RACK/pull/826
- Refactor workflows into fully reusable workflows by @tuxji in https://github.com/ge-high-assurance/RACK/pull/829
- Update docker run instructions for new RACK UI port specification. by @kquick in https://github.com/ge-high-assurance/RACK/pull/827
- Fix satisfies class reference in SubDD-to-SRS assist check. by @kquick in https://github.com/ge-high-assurance/RACK/pull/828
- Update remaining data import.yaml to use class uris by @glguy in https://github.com/ge-high-assurance/RACK/pull/853
- candidate solution for optimize endpoint (#823) by @Ptival in https://github.com/ge-high-assurance/RACK/pull/849
- Add RACK UI endpoint to optimize triplestore by @weisenje in https://github.com/ge-high-assurance/RACK/pull/856
- Add manifest settings for postimport actions by @glguy in https://github.com/ge-high-assurance/RACK/pull/854
- Improved RACK UI for copy to optimized graph by @weisenje in https://github.com/ge-high-assurance/RACK/pull/857
- Assist check updates by @kquick in https://github.com/ge-high-assurance/RACK/pull/833
- Entity resolution by @russell-d-e in https://github.com/ge-high-assurance/RACK/pull/848
- Bump certifi from 2022.6.15 to 2022.12.7 in /cli by @dependabot in https://github.com/ge-high-assurance/RACK/pull/855
- Add call to rackui's optimization endpoint by @glguy in https://github.com/ge-high-assurance/RACK/pull/858
- [ASSIST-DC] Add more quoting for recent shellcheck updates. by @kquick in https://github.com/ge-high-assurance/RACK/pull/859
- Add RACK UI minor improvements by @weisenje in https://github.com/ge-high-assurance/RACK/pull/866
- Fix errors invoking triplestore optimization by @weisenje in https://github.com/ge-high-assurance/RACK/pull/868
- Add RACK UI option to clear graph by @weisenje in https://github.com/ge-high-assurance/RACK/pull/873
- Add RACK UI utility tab with button to restart Fuseki by @weisenje in https://github.com/ge-high-assurance/RACK/pull/875
- Tweak fuseki query timeout by @tuxji in https://github.com/ge-high-assurance/RACK/pull/878
- Bump ludeeus/action-shellcheck from 1.1.0 to 2.0.0 by @dependabot in https://github.com/ge-high-assurance/RACK/pull/882
- Initial support for manifest build by @glguy in https://github.com/ge-high-assurance/RACK/pull/877
- Modify core ontology to require an identifier for all THINGs. by @kquick in https://github.com/ge-high-assurance/RACK/pull/834
- Be more aggressive when restarting fuseki by @glguy in https://github.com/ge-high-assurance/RACK/pull/903
- always generate posix paths in manifests by @glguy in https://github.com/ge-high-assurance/RACK/pull/913
- Upgrade RACK Box by @tuxji in https://github.com/ge-high-assurance/RACK/pull/917
- Copy-to-default-graph-generalization by @glguy in https://github.com/ge-high-assurance/RACK/pull/918
- RACK UI show dropdown option to view arbitrary copy-to graph in SPARQLgraph by @weisenje in https://github.com/ge-high-assurance/RACK/pull/922

## Getting Started

You can use the **RACK-UI** to initilize RACK, load, or verify data:

- [RACK-UI](http://localhost:8050)

You can use the RACK Command-line Interface (CLI) for custom or complex operations including initializing RACK, importing data from CSV files, and exporting data to CSV files. Other useful features are also available, documented here:

- [RACK-CLI](documentation.html#RACK-CLI)

You can visit the SemTK visual graphical query interface here:

- [SPARQLgraph](sparqlGraph/)

If none of these interfaces meet your needs, REST endpoints are available, documented here:

- [NodeGroupService](swagger-ui.html)

## RACK User Guide and Documentation

Full documentation is available online in the [RACK Wiki](https://github.com/ge-high-assurance/RACK/wiki/).

An offline copy of the RACK wiki is [here](documentation.html).
