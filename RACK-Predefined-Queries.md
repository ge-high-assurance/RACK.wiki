## RACK-in-a-Box current release queries

###  Structural Queries 

Query Name | Description
---------- | -----------
TA3 System Structure	|	Find system component structure
TA3 Hazard structure| Find sources
TA3 Interface structure	| Find system source and destination for interface
TA3 Requirement decomposition	|	Recursively show all requirements satisfied by an original

### Test Case Queries

Query Name | Description
---------- | -----------
TA3 Requirements with Tests	| Find requirements verified by test case
TA3 Requirements with failed test result|	Find requirements with test failures
TA3 Requirements without Tests	|	Find requirements without a verifying test case
TA3 Testcase without requirement	|	Find any test case that doesn't verify a requirement

### Test Result Queries

Query Name | Description
---------- | -----------
TA3 Trace Hazards to Tests	|	Trace hazard down to test case
TA3 Trace Requirements to Tests	|	Recursively show all requirements which satisfy and verify a test case

***

<details>

<summary>Future Queries</summary>

These are queries should be available in future versions. All these queries should be able to be created with the fidelity of the current ontology.

###  HazardMitigations 
For each (or selected Hazard) find all Mitigating Entities

HAZARD <-mitigates- ENTITY

### HazardMitigationsFull 
For each (or selected Hazard) find all Mitigating Entities, for each mitigating entity find decomposed entities (recursive)

HAZARD <-mitigates- ENTITY[<-satisfies- ENTITY(0..*)]

### UpStreamRequirement 
For each (or selected Requirement) find all consumed Data Dictionary Terms, for each Data Dictionary Term then find all producing Requirements.

REQUIREMENT <-consumedBy- DATA_DICTIONARY_TERM -providedBy-> REQUIREMENT

### ImplementedCode 
For each (or selected Requirement) find all code files that implement the requirement

REQUIREMENT <-satisfies- CODE_FILE 

### CodeVerification 
For each (or selected Code File) find all code files that implement the requirement, then for each requirement find the verifying TestCases, and for each TestCase get the TestResults.

CODE_FILE <-satisfies- REQUIREMENT <-verifies- TEST_CASE <-confirms- TEST_RESULT

### SystemHazards 
For each system (or selected System) find all Hazards associated with the System. 

SYSTEM <-governs- REQUIREMENT [<-satisfies- ENTITY (0..*)] -mitigates-> HAZARD

</details>

<details>

<summary>Query Ideas</summary>

These are some ideas for queries that may be useful to have available. Some of these queries idea may not be able to be created with the fidelity of the current ontology, but that may change as RACK matures.

### Ordering of Entity Generation
Perform queries that identify entities that were create/modified after source Entity. While these might not all be mistakes but they could be information someone would want to audit and a large number of these may provide indication of the quality of the development process.

* Requirements that have changed after being tested
* Requirements that changed after files that changed
* Files changed after test reports generated

### Coverage (Gaps)

Queries that show the links between these concepts or list instances where there are no links

* High-level requirements that are not satisfied by low-level requirements
* Source files without tests
* Tests without reports/results
* Hazards without mitigation.

### Independence
Queries that show the same person fulfilled multiple roles during the development that should have been performed with independence 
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
Queries that identify entities that were or were not developed to a version of a source
* Show all requirements associated with a particular certification standard
* Show subset of source files affected by a particular standard
* Show all software that was developed to a prior version of a standard.

</details>