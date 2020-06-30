# Welcome to the RACK (ARCOS TA2) Project

**RACK** is a research-grade database that uses a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program. RACK provides a data ingestion interface primarily for use by ARCOS TA1 performers; a query interface for use by TA3 performers; and a data model browsing interface for use by all ARCOS performers. While RACK aims to fully support the needs of the ARCOS program, we emphasize that RACK is _not_ intended to be production-ready software, and its underlying data model is at present very preliminary.

<!--
- [Home](Home)
- [Download RACK Box](README-release)
- [Run RACK Box as Docker container](README-docker)
- [Run RACK Box as Hyper-V VM](README-hyperv)
- [Run RACK Box as Virtualbox VM](README-virtualbox)
- [Use RACK Box Guide for TA1 and TA3](RACK-in-a-Box-User-Guide-V0.0)
- [Explore RACK data model](RACK-data-model)
- [Explore TA1 SPARQLgraph Turnstile Demo](TA1-SPARQLgraph-Turnstile-Demo)
- [Explore TA3 SPARQLgraph Turnstile Demo](TA3-SPARQLgraph-Turnstile-Demo)
- [Explore REST API Swagger Demo](REST-API-Swagger-Demo)
- [Explore Turnstile Example](Turnstile-Example)
- [View RACK Predefined Queries](RACK-Predefined-Queries)
-->

## RACK User's Guide
The RACK User's Guide includes (we hope) all you need to know to prepare for, obtain, install, run, and use RACK in its easy-to-use software appliance form, RACK-in-a-Box (RiB). Versions of the guide corresponding to releases will be named appropriately and available here:

[RACK-in-a-Box User's Guide for ARCOS Performers - for release V0.0](RACK-in-a-Box-User-Guide-V0.0)

## RiB Release Notes
<details>
	<summary>RACK v0.0 Release Notes - PLEASE READ</summary>

V0.0 is the firsst release of RACK. This release is primarily intended to familiarize prospective users with RACK and its data model, data ingest API, and query API. A major goal of V0.0 is to solicit feedback from prospective users on what data they may want supported in our data model, on the expressivity of the query language, and on the usability of the data ingest interface.

</details>

## RiB Release Schedule and Upcoming Enhancements

### Release Schedule
We plan 4 major releases of RACK during Phase 1 of ARCOS. Target dates for these releases are:

- v0.0 - July 06, 2020
- v1.0 - August 03, 2020
- v2.0 - August 31, 2020
- v3.0 - October 26, 2020

In addition to these major releases, we expect a number of minor releases, each with full backward compatibility to other revisions within the relevant major release. These releases will correspond to urgent fixes, enhanced data models, and in some cases enhanced functionality. This document is a living catalog of planned enhancements for each major release of RACK

### Release v0.0 Major Features
Ontology to support
- System structure
- Requirements
- Test Cases
- Test Results
- Hazards
### Release v1.0 Major Features
- Refinement of Release v0.0
- Support construction of Pre-condition & Post-condition
- Ontology to support
   - Provenance model 
   - Assurance case fragments (personalizable to DO-178C, DO-330 for instance)
   - System development process (curated according to DO-178C objective tables, for instance)
   - Confidence model (in a relationship or an entity) with ability to specify a "belief" function (avg., max., etc.)
   - Reviews results
   - Analysis results (requirement analysis, static code analysis (binary execution related analysis), safety analysis)
### Release v2.0 Major Features
- Refinement of Release v1.0
- Refinement of Confidence model (in a relationship or an entity)
- Ontology to support
   - Analysis results (worse case execution)
   - Formal/structured language for requirements (i.e., extracted from requirements text; at least be able to extract the data dictionary)
   - Evolution of evidence (i.e., updated results of test case, revision of x, SysML was updated; overall, what's been changed since last date)
### Release v3.0 Major Features
- Refinement of Release v2.0
- TBD