This is a list of ontology changes between RACK V4.1 and RACK V5.
 
**The following changes may impact backward compatibility**
* "text" not present for REQUIREMENT (use "description" which is a inherited property)
* added DOCUMENT class and properties for it; and for the following classes they are now a type of DOCUMENT (earlier they were a type of COLLECTION) and for these classes all their properties are dropped (they have properties via inheritance from DOCUMENT)
  * DESCRIPTION, PLAN, PROCEDURE, REPORT, REQUEST, SPECIFICATION
* class name changes
  * ANALYSIS_REPORT -> ANALYSIS_OUTPUT
  * COMPONENT -> SWComponent (note this is also present in STR-Ontology) 
     * dropped annotations, controlFlowsToConditionally, controlFlowsToUnconditionally, definedIn, requirements properties on it
     * mentions and subcomponentOf property range is made more specific (from ENTITY to SWCOMPONENET)
* fileParent (describes ENTITY) replaced by definedIn property
* some classes dropped: 
  * SOFTWAREAGENT
  * Probability 
* properties dropped: 
  * "name" of ORGANIZATION and PERSON
  * envConstraint on OP_ENV
* more specific property ranges:
  * partOf (describes SYSTEM) range changed from ENTITY to SYSTEM
* property type changes: some properties that were a type of wasDerivedFrom or wasGeneratedBy are no longer subtypes of them
  * identified (describes HAZARD) is no longer a type of wasGeneratedBy
  * identified (describes INTERFACE) is no longer a type of wasGeneratedBy
  * parentFunction (describes FUNCTION) is no longer a type of wasDerivedFrom
* some properties that were a type of wasGeneratedBy or wasDerivedFrom are now a type of wasImpactedBy (or dropped)
  * assesses (describes CONFIDENCE_ASSESSMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * confirms (describes TEST_RESULT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * consumedBy (describes DATA_DICTIONARY_TERM) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * mitigates (describes REQUIREMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * governs (describes REQUIREMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * partOf, provides, requires (all describe SYSTEM) were each a type of wasDerivedFrom, now they are no longer a type of wasDerivedFrom
  * providedBy (describes DATA_DICTIONARY_TERM) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * reviews (describes REVIEW_LOG) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * satisfies (describes FILE, REQUIREMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * verifies (describes TEST) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
* other property changes
  * compiledBy (describes COMPILE) is a type of wasAssociatedWith (earlier it was a type of used)
  * function (describes SYSTEM) is a type of wasImpactedBy (earlier each was of type wasDerivedFrom)
  * packagedBy (describes PACKAGE) is a type of wasAssociatedWith (earlier it was a type of used)
  * performedBy (describes PACKAGE) now has domain {Ag:PERSON, Ag:ORGANIZATION} (earlier it was AGENT)
  * source, destination (all describe INTERFACE) each is now a type of wasImpactedBy (earlier each was of type wasDerivedFrom)
* case changes for some instances: this is for uniformity of names used 
  * BINARY_BASIC_BLOCK -> BinaryBasicBlock
  * BINARY_FUNCTION -> BinaryFunction
  * BINARY_GLOBAL_VARIABLE -> BinaryGlobalVariable
  * CLASS_CONSTRUCTOR -> ClassConstructor
  * CLASS_DEFINITION -> ClassDefinition
  * CLASS_MEMBER_VARIABLE -> ClassMemberVariable
  * CLASS_METHOD -> ClassMethod
  * MODULE -> Module
  * NAMESPACE -> Namespace
  * SOURCE_FUNCTION -> SourceFunction
  * SOURCE_GLOBAL_VARIABLE -> SourceGlobalVariable


**Other changes / updates of note**
* some properties are inherited (should not affect backward compatibility)
* Turnstile has a dateTime example and details can be found in a wiki page **https://github.com/ge-high-assurance/RACK/wiki/RACK-dateTime**
* Improved performance for data ingestion and querying
* Scripts and data for loading in Boeing: RACK V5 is not preloaded with this data but these were sent to Boeing for their approval.
* **wiki page on how column headers in csv files should be named**