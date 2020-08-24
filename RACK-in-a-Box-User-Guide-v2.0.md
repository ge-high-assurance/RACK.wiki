This release includes the following features. Please also see [User Guide v0.0](RACK-in-a-Box-User-Guide-v0.0) and [User Guide v1.0](Rack-in-a-Box-User-Guide-v1.0) for a comprehensive understanding of all the features of RACK.

* Refinement of Release v1.0, with extensions to the base ontology to support:
  * Numerical value from an analysis: metric property added to ANALYSIS_REPORT to capture a numerical value from the analysis performed.
  * Precondition/Postcondition/Invariant: added common instances of ANALYSIS_ANNOTATION_TYPE to describe constraints on unit of code  
  * Evolution of evidence: dataInsertedBy property added to capture an ACTIVITY that caused data to be added
  * Represent logical and physical view: COMPONENT now has property instantiates for what logical component (system) the physical component (code) instantiates or implements
  * Control flow for components: COMPONENT now has properties for control flow to target component. 
  * Structure for requirements: REQUIREMENT now has properties givenText, ifText, thenText.
* Enhancement to script for loading ontology and data into RACK
* Added more pre-loaded queries for Software Structure of the Turnstile model
* Streamlined RACK Wiki 
