# Welcome to the RACK Project

Our ARCOS TA2 team welcomes you to our RACK project.  **RACK** is a
research-grade database providing a structured semantic data model
tuned to the domain of the [DARPA
ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software)
program.  RACK provides a data ingestion interface for use by ARCOS
TA1 performers, a query interface for use by ARCOS TA3 performers, and
a data model browsing interface for use by all ARCOS performers.
While RACK aims to support the needs of ARCOS performers, we emphasize
that RACK is research-grade software with a preliminary data model.

## Installation Instructions
RACK can run as either a [Virtual Machine](Install-a-Virtual-RACK-Box.md) or as a [Docker container](Install-a-Docker-RACK-Box.md).

## RACK User's Guide

The RACK User's Guide includes (we hope) all you need to know to
prepare for, obtain, install, run, and use our RACK-in-a-Box software
appliance (RiB).  Versions of the guide corresponding to releases will
be named appropriately and available here:

- [RACK-in-a-Box User's Guide for ARCOS Performers](RACK-in-a-Box-User-Guide-v1.0) - for release v1.0

Release v1.0 of our RACK box extends the RACK v0.0 data model with temporal properties, classes of documents, functions and classes. It also includes the addition of a number of standards:

- ARP-4754A
- DO-178C
- DO-330
- MIL-STD-881D

## RACK Cookbook

As with any data model, the RACK data model can be used in many ways. Because data providers might choose
to use the RACK data model to store data under one set of assumptions, while data consumers might choose to
query and interpret data under another set of assumptions, it's important to make sure that the RACK data
model is used consistently. To that end, we will offer a usage guide, the RACK Cookbook, that recommends
usage for common situations that we expect may appear in ARCOS.

The RACK Cookbook is still under development at this time.

## RACK Release Schedule and Upcoming Enhancements

### Release Schedule

We plan 4 major releases of RACK during Phase 1 of ARCOS. Target dates
for these releases are:

- v0.0 - July 06, 2020
- v1.0 - August 03, 2020
- v2.0 - August 31, 2020
- v3.0 - October 26, 2020

In addition to these major releases, we expect a number of minor
releases, each with full backward compatibility to other revisions
within the relevant major release.  These releases will correspond to
urgent fixes, enhanced data models, and in some cases enhanced
functionality.  This document is a living catalog of planned
enhancements for each major release of RACK.

### Release v0.0 Major Features

- Ontology to support
  - System structure
  - Requirements
  - Test Cases
  - Test Results
  - Hazards

### Release v1.0 Major Features

- Refinement of Release v0.0, with extensions to the base ontology to support
  - Classes of documents
  - Process documents
  - Temporal properties on Entities and Activities
  - Functions and classes
- "notes" on all the properties for better usability
- Data ingestion script
- Preload with data from standards: ARP-4754A, DO-178C, DO-330, MIL-STD-881D

### Release v2.0 Major Features

- Refinement of Release v1.0
- Refinement of Confidence model (in a relationship or an entity)
- Initial Cookbook
- Ontology to support
  - Assurance case fragments (personalizable to DO-178C, DO-330 for instance)
  - Confidence model (in a relationship or an entity) with ability to specify a "belief" function (avg., max., etc.)
  - Analysis results (worse case execution)
  - Formal/structured language for requirements (i.e., extracted from requirements text; at least be able to extract the data dictionary)
  - Evolution of evidence (i.e., updated results of test case, revision of x, SysML was updated; overall, what's been changed since last date)

### Release v3.0 Major Features

- Refinement of Release v2.0
- TBD

### Future Release

The following is dependent on whether or not relevant artifacts will be provided

- Analysis results (requirement analysis, static code analysis, binary execution related analysis, safety analysis)
