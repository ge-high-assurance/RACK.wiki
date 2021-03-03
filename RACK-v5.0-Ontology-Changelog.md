This is a list of ontology changes between RACK V4.1 and RACK V5.0 to assist with forward compatibility.

### property changes
|CLASS|properties removed|use instead|comment|
|-----|----------------|-----------|-------|
|REQUIREMENT|text|description|description is inherited from ENTITY. Use this property instead.
|SWCOMPONENET|annotations; controlFlowsToConditionally; controlFlowsToUnconditionally; definedIn;||
|ORGANIZATION|name||
|PERSON|name||
|OP_ENV|envConstraint||
|ENTITY|fileParent|definedIn|

### class changes
|removed CLASS|new CLASS|comment|
|-------------|---------|-------|
|COLLECTION|DOCUMENT|For the following classes, they are now a type of DOCUMENT. (Earlier they were a type of COLLECTION.) For these classes, all their properties are dropped: DESCRIPTION, PLAN, PROCEDURE, REPORT, REQUEST, SPECIFICATION. (They have properties via inheritance from DOCUMENT.)
|ANALYSIS_REPORT|ANALYSIS_OUTPUT||
|COMPONENT|SWCOMPONENT|(note: this is also present in STR-Ontology). Dropped annotations, controlFlowsToConditionally, controlFlowsToUnconditionally, definedIn, requirements properties on it. Mentions and subcomponentOf property range is made more specific (from ENTITY to SWCOMPONENET)|SOFTWAREAGENT|none||

### range changes
|property|CLASS|comment|
|--------|-----|-------|
|identified|HAZARD|no longer a type of wasGeneratedBy|
|identified|INTERFACE|no longer a type of wasGeneratedBy|
|parentFunction|FUNCTION|no longer a type of wasGeneratedBy|
|assesses|CONFIDENCE_ASSESSMENT|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|confirms|TEST_RESULT|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|consumedBy|DATA_DICTIONARY_TERM|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|mitigates|REQUIREMENT|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|governs|REQUIREMENT|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|partOf|SYSTEM|range changed from ENTITY to SYSTEM; no longer a type of was DerivedFrom|
|provides|SYSTEM|no longer a type of was DerivedFrom|
|requires|SYSTEM|no longer a type of was DerivedFrom|
|providedBy|DATA_DICTIONARY_TERM|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|reviews|REVIEW_LOG|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|satisfies|FILE|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|satisfies|REQUIREMENT|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|verifies|TEST|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|compiledBy|COMPILE|now a type of wasAssociatedWith (earlier it was a type of used)|
|function|SYSTEM|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|packagedBy|PACKAGE|now a type of wasAssociatedWith (earlier it was a type of used)|
|performedBy|PACKAGE|now has domain {Ag:PERSON, Ag:ORGANIZATION} (earlier it was of type wasDerivedFrom)|
|source|INTERFACE|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|
|destination|INTERFACE|now a type of wasImpactedBy (earlier it was a type of wasDerivedFrom)|

### COMPONENT_TYPE and ANALYSIS_ANNOTATION changes
The following types have been updated to follow camel casing naming convension for none CLASS types.
|CLASS|old instance name|new instance name|
|-----|-----------------|-----------------|
|COMPONENT_TYPE|BINARY_BASIC_BLOCK|BinaryBasicBlock|
|COMPONENT_TYPE|BINARY_FUNCTION|BinaryFunction|
|COMPONENT_TYPE|BINARY_GLOBAL_VARIABLE|BinaryGlobalVariable|
|COMPONENT_TYPE|CLASS_CONSTRUCTOR|ClassConstructor|
|COMPONENT_TYPE|CLASS_DEFINITION|ClassDefinition|
|COMPONENT_TYPE|CLASS_MEMBER_VARIABLE|ClassMemberVariable|
|COMPONENT_TYPE|CLASS_METHOD|ClassMethod|
|COMPONENT_TYPE|MODULE|Module|
|COMPONENT_TYPE|NAMESPACE|Namespace|
|COMPONENT_TYPE|SOURCE_FUNCTION|SourceFunction|
|COMPONENT_TYPE|SOURCE_GLOBAL_VARIABLE|SourceGlobalVariable|
|ANALYSIS_ANNOTATION_TYPE|INVARIANT|Invariant|
|ANALYSIS_ANNOTATION_TYPE|POSTCONDITION|Postcondition|
|ANALYSIS_ANNOTATION_TYPE|PRECONDITION|Precondition|

### Other changes / Updates of note
* Turnstile has a dateTime example and details can be found in this [wiki page](https://github.com/ge-high-assurance/RACK/wiki/RACK-dateTime)
* Improved performance for data ingestion and querying
* Scripts and data for loading in Boeing: RACK V5 is not preloaded with this data but these have been sent to all ARCOS performers.
* The returned results from our preloaded query nodegroups follow a naming convension. See this [README](https://github.com/ge-high-assurance/RACK/blob/master/nodegroups/queries/README.md) for more details.