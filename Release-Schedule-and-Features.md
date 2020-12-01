Target dates for major RACK releases during Phase 1 of ARCOS are:

- v0.0 - July 06, 2020
- v1.0 - August 03, 2020
- v2.0 - August 31, 2020
- v3.0 - October 26, 2020
- v4.0 - December 7, 2020
- v5.0 - March 15, 2021 (for TA1-TA2 Final Assessment)
- v6.0 - May 3, 2021
- v7.0 - June 14, 2021 (for TA2-TA3 Final Assessment)

In addition to these major releases, we expect a number of minor
releases.  These releases will correspond to
urgent fixes, enhanced data models, and in some cases enhanced
functionality.  This document is a living catalog of planned
enhancements for each major release of RACK. See also RACK [release notes](https://github.com/ge-high-assurance/RACK/releases).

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

- Refinement of Release v1.0, with extensions to the base ontology to support
  - Numerical value from an analysis
  - Precondition/Postcondition/Invariant constraints on code
  - Evolution of evidence
  - Ability to represent logical component on physical implementation
  - Control flow for components
- Enhancement to script for loading ontology and data into RACK
- More pre-loaded queries for Software Structure of Turnstile example
- Streamlined RACK Wiki

### Release v3.0 Features

- Refinement of Release v2.0
- First release of RACK Automated Software Structure Ingestion and System Testing (ASSIST) tooling for C++.
- SemTK Java support (as requested by a member of the ARCOS community)
- Improved richness of Common Data Representation (CDR), covering more of the ontology. (Note: uniqueIdentifier renamed to identifier.) See the Turnstile model for sample instance data. 
- Order independence of data ingestion, demonstrated on our Turnstile example.
- Command line interface supports count query

### Future Release

The following is dependent on whether or not relevant artifacts will be provided

- Analysis results (requirement analysis, static code analysis, binary execution related analysis, safety analysis)