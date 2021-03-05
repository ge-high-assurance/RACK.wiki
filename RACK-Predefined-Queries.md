<!-- markdownlint-disable first-line-heading -->
<!-- markdownlint-disable line-length -->

Below are tables of sample queries along with their descriptions. Structural Queries, Test Case Queries, and Test Result Queries are pre-loaded in RACK's Nodegroup store. Also below is a list of queries not pre-loaded in RACK but are supported by the current fidelity of the ontology. (RACK users can create these queries on their own.) The last section is a list of queries that are not supported by the fidelity of the current ontology but are ideas for inclusion in future releases.

## Queries Pre-loaded in RACK

### Structural Queries

Name | Description
---------- | -----------
query System Structure | Extract system subcomponent structure contained under a given top-level anchor system
query Hazard structure| Find system component associated with the hazards
query Interface structure | Find system source and destination for interface
query Requirement decomposition | Recursively show all requirements satisfied by an original

### Test Case Queries

Name | Description
---------- | -----------
query Requirements with Tests | Find requirements verified by test case
query Requirements with failed test result| Find requirements with test failures
query Requirements without Tests | Find requirements without a verifying test case
query Requirements without passed Tests | No Test, or no test result, or failure
query Terms consumedBy Requirement | Find data dictionary terms consumed by requirement(s)
query Testcase without requirement | Find any test case that doesn't verify a requirement

### Test Result Queries

Name | Description
---------- | -----------
query Trace Hazards to Tests | Trace hazard down to test case
query Trace Requirements to Tests | Recursively show all requirements which satisfy and verify a test case

### Specifications Queries

Name | Description
---------- | -----------
specifications query sections | Select specifications, sections, and optionally content objectives
specifications query meta-data | Select specifications, issue date, issuer, approver

### Software Queries

Name | Description
---------- | -----------
query Compilation Inputs | This query shows the inputs used in the compilation of the various executables, shared libraries, etc. in the Turnstile example.
query Control Flow From Function  | This query takes a runtime-specified function name, and shows the functions that are called by the specified function. Try it out by entering "main" as the function name.
query Files of a Given Format  | This query takes a runtime-specified format name, and shows all the files of that format involved in the Turnstile project. Try it out with different values like `FORMAT-ElfFile`, `FORMAT-ZipFile`, and `FORMAT-CSourceFile`.

### Others

Name | Description
---------- | -----------
query nonuniqueIdentifiers | Find identifiers that are not unique
query test empty thing | Check for non-SYSTEM typed things with identifier and verify a testcase

## Future Queries

These queries should be available in future RACK releases.  All these
queries can be created with the fidelity of the current ontology, as shown
below with the class and property involved in these future queries.

### UnmitigatedHazards

Find all Hazards that do not have any mitigation.

HAZARD <-mitigates- ENTITY

### HazardMitigations

For each (or selected Hazard) find all Mitigating Entities

HAZARD <-mitigates- ENTITY

### HazardMitigationsFull

For each (or selected Hazard) find all Mitigating Entities, for each
mitigating entity find decomposed entities (recursive)

HAZARD <-mitigates- ENTITY[<-satisfies- ENTITY(0..*)]

### UpStreamRequirement

For each (or selected Requirement) find all consumed Data Dictionary
Terms, for each Data Dictionary Term then find all producing
Requirements.

REQUIREMENT <-consumedBy- DATA_DICTIONARY_TERM -providedBy-> REQUIREMENT

### ImplementedCode

For each (or selected Requirement) find all code files that implement
the requirement

REQUIREMENT <-satisfies- CODE_FILE

### CodeVerification

For each (or selected Code File) find all code files that implement
the requirement, then for each requirement find the verifying
TestCases, and for each TestCase get the TestResults.

CODE_FILE <-satisfies- REQUIREMENT <-verifies- TEST_CASE <-confirms- TEST_RESULT

### SystemHazards

For each system (or selected System) find all Hazards associated with
the System.

SYSTEM <-governs- REQUIREMENT [<-satisfies- ENTITY (0..*)] -mitigates-> HAZARD

## Query Ideas

These are some ideas for queries that may be useful to have available.
Some of these queries idea may not be able to be created with the
fidelity of the current ontology, but that may change as RACK matures.

### Ordering of Entity Generation

Queries that identify entities that were create/modified after source
Entity.  While these might not all be mistakes but they could be
information someone would want to audit and a large number of these
may provide indication of the quality of the development process.

* Requirements that have changed after being tested
* Requirements that changed after files that changed
* Files changed after test reports generated

### Independence

Queries that show the same person fulfilled multiple roles during the
development that should have been performed with independence

* Source files that where written by the same person as the test that verify the requirements

### User inspection

Queries that identify the changes by a person.

* Show changes made to the system by a particular user in a particular time window
* Show changes made by users working for a particular organization
* Show changes made outside of working hours

### Software

* Find libraries used in the system that are affected by known CVEs
* Find sources files written in C that don't have a Valgrind test report
* Verify that a subset of source files are built with a specific set of compiler flags
* Show all libraries used by the system

### Input Version

Queries that identify entities that were or were not developed to a
version of a source

* Show all requirements associated with a particular certification standard
* Show subset of source files affected by a particular standard
* Show all software that was developed to a prior version of a standard.
