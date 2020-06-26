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

###  HazardMitigations 
For each (or selected Hazard) find all Mitigating Requirements

HAZARD <-mitigates- REQUIREMENT

### HazardMitigationsFull 
For each (or selected Hazard) find all Mitigating Requirements, for each mitigating requirmements find decomposed requirements (recursive)

HAZARD <-mitigates- REQUIREMENT [<-satisfies- REQUIREMENT(0..*)]

### RequirementVerificationGap 
For each (or selected Requirement) find all requirements that do not have TestCase or have TestCase that are not run or have TestCase which failed

### RequirementVerification 
For each (or selected Requirement) find all verifying TestCases, for each TestCase get each TestResult

REQUIREMENT <-verifies- TEST_CASE <-confirms- TEST_RESULT

### RequirementDecomposition 
For each (or selected Requirement) find all decomposing Requirements

REQUIREMENT [<-satisfies- REQUIREMENT(0..*]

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

SYSTEM <-governs- REQUIREMENT [<-satisfies- REQUIREMENT (0..*)] <-mitigates- HAZARD

</details>

<details>

<summary>Query Ideas</summary>


These were my ideas for queries that we might want to include in an initial example. Some of these queries won't be able to be answered given the fidelity of the current ontology.

### Ordering

These might not all be mistakes but they could be information someone would want to audit

* Requirements that have changed after being tested
* Requirements that changed after files that changed
* Files changed after test reports generated

### Coverage (Gaps)

We could produce queries that show the links between these concepts or list instances where there are no links

* High-level requirements should be covered by low-level requirements
* Source files should have tests
* Tests should have reports/results
* Hazards should be mitigated by requirements

### Independence

* Show combinations of requirements, tests, source files written by the same person

### User inspection

* Show changes made to the system by a particular user in a particular time window
* Show changes made by users working for a particular organization
* Show changes made outside of working hours

### Software

* Find libraries used in the system that are affected by known CVEs
* Find sources files written in C that don't have a Valgrind test report
* Verify that a subset of source files are built with a specific set of compiler flags
* Show all libraries used by the system

### Certification Standard

* Show all requirements associated with a particular certification standard
* Show subset of source files affected by a particular standard

</details>