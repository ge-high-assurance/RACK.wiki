###  HazardMitigations 
For each (or selected Hazard) find all Mitigating Requirements

HAZARD <-mitigates- REQUIREMENT

### HazardMitigationsFull 
For each (or selected Hazard) find all Mitigating Requirements, for each mitigating requirmements find decomposed requirements (recursive)

HAZARD <-mitigates- REQUIREMENT [<-satisfies- REQUIREMENT(0..*)]

### RequirementVerificationGap 
For each (or selected Requirement) find all requirements that do not have verifying TestCases

REQUIREMENT !<-verifies- TEST_CASE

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