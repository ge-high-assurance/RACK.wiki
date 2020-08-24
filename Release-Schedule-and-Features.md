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
