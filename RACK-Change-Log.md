This is a list of changes between RACK V4.1 and RACK V5.
 
The following changes may impact backward compatibility
* "text" not present for REQUIREMENT (use "description" which is a inherited property)
* added DOCUMENT class and a number of other classes that had COLLECTION as range now have DOCUMENT as range
* class name changes
  * ANALYSIS_REPORT -> ANALYSIS_OUTPUT
  * COMPONENT -> SWComponent
* fileParent replaced by definedIn property
* some classes dropped: 
  * SOFTWAREAGENT
  * Probability 
* properties dropped: 
  * "name" of ORGANIZATION and PERSON
* more specific property ranges: properties like .. that had ENTITY as range now have more specific ranges
* property type changes: some properties that were a type of wasDerivedFrom or wasGeneratedBy are no longer subtypes of them
  * identified (describes HAZARD) is no longer a type of wasGeneratedBy
* some properties that were a type of wasGeneratedBy or wasDerivedFrom are now a type of wasImpactedBy
  * assesses (describes CONFIDENCE_ASSESSMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * consumedBy (describes DATA_DICTIONARY_TERM) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * mitigates (describes REQUIREMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * governs (describes REQUIREMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * providedBy (describes DATA_DICTIONARY_TERM) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * reviews (describes REVIEW_LOG) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * satisfies (describes FILE, REQUIREMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
* other property changes
  * compiledBy (describes COMPILE) is a type of wasAssociatedWith (earlier it was a type of used)
  * packagedBy (describes PACKAGE) is a type of wasAssociatedWith (earlier it was a type of used)
  * performedBy (describes PACKAGE) now has domain {Ag:PERSON, Ag:ORGANIZATION} (earlier it was AGENT)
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


Other changes / updates of note
* some properties are inherited (should not affect backward compatibility)
* Turnstile has a dateTime example and details can be found in a wiki page
* Improved performance for data ingestion and querying
* Scripts and data for loading in Boeing: RACK V5 is not preloaded with this data but these were sent to Boeing for their approval.
* wiki page on how column headers in csv files are named