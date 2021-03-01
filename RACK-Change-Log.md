This is a list of changes between RACK V4.1 and RACK V5.
 
The following changes may impact backward compatibility
* "text" not present for REQUIREMENT (use "description" which is a inherited property)
* added DOCUMENT class and a number of other classes that had COLLECTION as range now have DOCUMENT as range
* ANALYSIS_REPORT is replaced by ANALYSIS_OUTPUT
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
  * governs (describes REQUIREMENT) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
  * satisfies (describes FILE) is now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)
* case changes for some instances: 

Other changes / updates of note
* some properties are inherited (should not affect backward compatibility)
* Turnstile has a dateTime example and details can be found in a wiki page
* Improved performance for data ingestion and querying
* Scripts and data for loading in Boeing: RACK V5 is not preloaded with this data but these were sent to Boeing for their approval.
* wiki page on how column headers in csv files are named