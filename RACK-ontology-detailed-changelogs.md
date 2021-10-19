# Changes for v8.0 (link to be added when tag is ready)

[Add baselines to the ontology (#560)](https://github.com/ge-high-assurance/RACK/commit/698bd1306d2e6efdc7b53bf0b6792ab2054d5389)

- Class http://arcos.rack/BASELINE#BASELINE was created.

[Merge pull request #550 from ge-high-assurance/correctForDomainRange](https://github.com/ge-high-assurance/RACK/commit/c41222325db52df0eb5c1e7cb3a091f8c62f5b57)

> - [Corrected domain, range and cardinality](https://github.com/ge-high-assurance/RACK/commit/0526d2b35150b59d0bcf0f3d3bfd0277e34ee96e)<br/>

- Property http://arcos.rack/AGENTS#employedBy (ranging over http://arcos.rack/AGENTS#PERSON) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#dataInsertedBy (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.

[Disable ranges in HAZARD ontology (#553)](https://github.com/ge-high-assurance/RACK/commit/df67562c4e5305fc9082fc369570de0a49089ccf)

- Removed unchecked ranges from certain classes.

[Removed 2 inverse properties in SYSTEM.sadl (#523)](https://github.com/ge-high-assurance/RACK/commit/42ceaff2d4c837e766d5481599a4ab94556255a2)

- Removed inverse relationships for SYSTEM#source and SYSTEM#destination.

# Changes for [v7.0](https://github.com/ge-high-assurance/RACK/tree/v7.0)

> - [Revert "Changed and moved definedIn property."](https://github.com/ge-high-assurance/RACK/commit/c5dda1e3dad3cd36522e981ec4c62477494de5f7)<br/>

- Property http://arcos.rack/PROV-S#definedIn (ranging over http://arcos.rack/PROV-S#ENTITY) was renamed to http://arcos.rack/FILE#definedIn (ranging over http://arcos.rack/FILE#THING).
- Range of property http://arcos.rack/FILE#definedIn was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/FILE#FILE.

[Merge pull request #404 from ge-high-assurance/Prop-definedIn](https://github.com/ge-high-assurance/RACK/commit/183dbba72623c2585a0451a19ac1ddb30f8a0ea6)

> - [Changed and moved definedIn property.](https://github.com/ge-high-assurance/RACK/commit/c14c6ea7e3ffa4950cdccf4275536c87a4c8bc61)<br/>

- Property http://arcos.rack/FILE#definedIn (ranging over http://arcos.rack/FILE#THING) was renamed to http://arcos.rack/PROV-S#definedIn (ranging over http://arcos.rack/PROV-S#ENTITY).
- Range of property http://arcos.rack/FILE#definedIn was changed from http://arcos.rack/FILE#FILE to http://arcos.rack/PROV-S#ENTITY.

# Changes for [v6.0](https://github.com/ge-high-assurance/RACK/commit/76de25ee930683871febc1b4cc1e4386aca16d42)

[Added SACM in new LM-Ontology dir. Removed SACM-S. (#344)](https://github.com/ge-high-assurance/RACK/commit/0a89f70ff929380269a79fe2fc82f5dde346ed8c)

- SACM-S.sadl was removed from the RACK-Ontology and moved to LM-Ontology

[Merge pull request #346 from ge-high-assurance/em/single-value](https://github.com/ge-high-assurance/RACK/commit/09b79d6c0e7f72b533a3ad21e776b200a973698a)

> - [some single values should be at most 1 values](https://github.com/ge-high-assurance/RACK/commit/a53a1ec6e7cab68b6940a460a0e6aba53b92a417)<br/>

- Property http://arcos.rack/HAZARD#effect (ranging over http://arcos.rack/HAZARD#HAZARD) changed cardinality to at most 1 value.
- Property http://arcos.rack/HAZARD#severity (ranging over http://arcos.rack/HAZARD#HAZARD) changed cardinality to at most 1 value.
- Property http://arcos.rack/HAZARD#likelihood (ranging over http://arcos.rack/HAZARD#HAZARD) changed cardinality to at most 1 value.
- Property http://arcos.rack/SYSTEM#parentFunction (ranging over http://arcos.rack/SYSTEM#FUNCTION) changed cardinality to at most 1 value.

[Provide a MODEL concept for attaching different interpretations of RACK data (#299)](https://github.com/ge-high-assurance/RACK/commit/b25d07626e4693cd370a2070e17f6baa825a1d43)

- Class http://arcos.rack/MODEL#MODEL was created.
- Property http://arcos.rack/REQUIREMENTS#givenText was deleted.
- Property http://arcos.rack/REQUIREMENTS#ifText was deleted.
- Property http://arcos.rack/REQUIREMENTS#thenText was deleted.

# Changes for [v5.0](https://github.com/ge-high-assurance/RACK/commit/44da44c6877c881240c418d084ecb17de9443373)

[Merge pull request #310 from ge-high-assurance/em/sw-naming-convention](https://github.com/ge-high-assurance/RACK/commit/78eaae3db5ed184c90f4f14d34a4fc000f04bdac)

> - [Use CamelCasing for software component types](https://github.com/ge-high-assurance/RACK/commit/6d141fa6699de1aa48b8ccd55f6942f791872ff0)<br/>

- Class http://arcos.rack/SOFTWARE#SOURCE_FUNCTION was renamed to http://arcos.rack/SOFTWARE#SourceFunction.
- Class http://arcos.rack/SOFTWARE#BINARY_FUNCTION was renamed to http://arcos.rack/SOFTWARE#BinaryFunction.
- Class http://arcos.rack/SOFTWARE#SOURCE_GLOBAL_VARIABLE was renamed to http://arcos.rack/SOFTWARE#SourceGlobalVariable.
- Class http://arcos.rack/SOFTWARE#BINARY_GLOBAL_VARIABLE was renamed to http://arcos.rack/SOFTWARE#BinaryGlobalVariable.
- Class http://arcos.rack/SOFTWARE#BINARY_BASIC_BLOCK was renamed to http://arcos.rack/SOFTWARE#BinaryBasicBlock.
- Class http://arcos.rack/SOFTWARE#CLASS_DEFINITION was renamed to http://arcos.rack/SOFTWARE#ClassDefinition.
- Class http://arcos.rack/SOFTWARE#CLASS_METHOD was renamed to http://arcos.rack/SOFTWARE#ClassMethod.
- Class http://arcos.rack/SOFTWARE#CLASS_MEMBER_VARIABLE was renamed to http://arcos.rack/SOFTWARE#ClassMemberVariable.
- Class http://arcos.rack/SOFTWARE#CLASS_CONSTRUCTOR was renamed to http://arcos.rack/SOFTWARE#ClassConstructor.
- Class http://arcos.rack/SOFTWARE#MODULE was renamed to http://arcos.rack/SOFTWARE#Module.
- Class http://arcos.rack/SOFTWARE#NAMESPACE was renamed to http://arcos.rack/SOFTWARE#Namespace.

[Merge branch 'master' of https://github.com/ge-high-assurance/RACK](https://github.com/ge-high-assurance/RACK/commit/bdfef3d7ea9b3c9fc085defa8e26256f646097d9)

> - [Incorporate ontology review changes to SOFTWARE](https://github.com/ge-high-assurance/RACK/commit/182d0483a73cdc221c692c71e0d4e64f92f5079a)<br/>
> - [Incorporate ontology review for SYSTEM](https://github.com/ge-high-assurance/RACK/commit/7d88c0285a32107a18e439242b9ba326d6a02210)<br/>
> - [Uncomment inverses and fix nodegroups](https://github.com/ge-high-assurance/RACK/commit/404e3e78ff5f554d8edbc4238f64bd3797d8829f)<br/>
> - [Update turnstile for software changes](https://github.com/ge-high-assurance/RACK/commit/1171c00c3c63bc160071d39c539cc5d4c8fc2315)<br/>
> - [Revert changes to system property inverses](https://github.com/ge-high-assurance/RACK/commit/b514352ca75569ec53d607a59c97bdf01d8c6b5c)<br/>
> - [Merge remote-tracking branch 'origin/master' into ontology-review/software](https://github.com/ge-high-assurance/RACK/commit/68534b53c46bbbf7d1e125daf017ab7035eb976c)<br/>
> - [Merge branch 'master' into ks/queryNodegroups](https://github.com/ge-high-assurance/RACK/commit/8abdf1f95fedc7c8beed5198f26cd5c524a7fac6)<br/>
> - [Merge branch 'master' into ontology-review/system](https://github.com/ge-high-assurance/RACK/commit/6ee3dd14cd16d310b1853ef37dd669cb316a5bde)<br/>
> - [Restore SYSTEM#function](https://github.com/ge-high-assurance/RACK/commit/49db2186193711fa5d2609af0c6c30f56ea6ebbd)<br/>

- Property http://arcos.rack/SOFTWARE#compiledBy used to be a type of http://arcos.rack/SOFTWARE#used, is now a type of http://arcos.rack/SOFTWARE#wasAssociatedWith.
- Property http://arcos.rack/SOFTWARE#packagedBy used to be a type of http://arcos.rack/SOFTWARE#used, is now a type of http://arcos.rack/SOFTWARE#wasAssociatedWith.
- Range of property http://arcos.rack/SOFTWARE#mentions was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/SOFTWARE#COMPONENT.
- Range of property http://arcos.rack/SOFTWARE#subcomponentOf was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/SOFTWARE#COMPONENT.
- Property http://arcos.rack/SOFTWARE#name (ranging over http://arcos.rack/SOFTWARE#COMPONENT) was renamed to http://arcos.rack/PROV-S#title (ranging over http://arcos.rack/PROV-S#THING).
- Class http://arcos.rack/SOFTWARE#COMPONENT was renamed to http://arcos.rack/SOFTWARE#SWCOMPONENT.
- Property http://arcos.rack/SOFTWARE#requirements was deleted.
- Property http://arcos.rack/SOFTWARE#annotations was deleted.
- Property http://arcos.rack/SOFTWARE#controlFlowsToUnconditionally was deleted.
- Property http://arcos.rack/SOFTWARE#controlFlowsToConditionally was deleted.
- Property partOf used to be a type of wasDerivedFrom, no longer.
- Property http://arcos.rack/SYSTEM#producedBy (ranging over http://arcos.rack/SYSTEM#SYSTEM) changed cardinality to at most 1 value.
- Property provides used to be a type of wasDerivedFrom, no longer.
- Property requires used to be a type of wasDerivedFrom, no longer.
- Property http://arcos.rack/SYSTEM#function used to be a type of http://arcos.rack/SYSTEM#wasDerivedFrom, is now a type of http://arcos.rack/SYSTEM#wasImpactedBy.
- Property http://arcos.rack/SYSTEM#commodity was created.
- Property http://arcos.rack/SYSTEM#source used to be a type of http://arcos.rack/SYSTEM#wasDerivedFrom, is now a type of http://arcos.rack/SYSTEM#wasImpactedBy.
- Range of property http://arcos.rack/SYSTEM#destination was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/SYSTEM#SYSTEM.
- Property http://arcos.rack/SYSTEM#destination used to be a type of http://arcos.rack/SYSTEM#wasDerivedFrom, is now a type of http://arcos.rack/SYSTEM#wasImpactedBy.
- Property identifiedBy used to be a type of wasGeneratedBy, no longer.
- Property http://arcos.rack/SYSTEM#developedBy is now a type of http://arcos.rack/PROV-S#wasAssociatedWith.
- Property parentFunction used to be a type of wasDerivedFrom, no longer.
- Property http://arcos.rack/SYSTEM#envConstraint was deleted.

[Incorporate ontology review for FILE (#257)](https://github.com/ge-high-assurance/RACK/commit/643839e7d8036731ba1da767942c8e74c2876e2e)

- Property http://arcos.rack/FILE#filename (ranging over http://arcos.rack/FILE#FILE) changed cardinality to single value.
- Property http://arcos.rack/FILE#fileParent (ranging over http://arcos.rack/FILE#FILE) was renamed to http://arcos.rack/FILE#definedIn (ranging over http://arcos.rack/FILE#FILE).
- Property http://arcos.rack/FILE#satisfies used to be a type of http://arcos.rack/FILE#wasDerivedFrom, is now a type of http://arcos.rack/FILE#wasImpactedBy.
- Property http://arcos.rack/FILE#createBy (ranging over http://arcos.rack/FILE#FILE) changed cardinality to at most 1 value.
- Property http://arcos.rack/SOFTWARE#definedIn (ranging over http://arcos.rack/SOFTWARE#FILE) was renamed to http://arcos.rack/FILE#definedIn (ranging over http://arcos.rack/FILE#FILE).
- Range of property http://arcos.rack/FILE#definedIn was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/FILE#FILE.

[revert cardinality change of author property](https://github.com/ge-high-assurance/RACK/commit/b721c16f0f7420a8ccd92bda0d98a96c16dc62b8)

- Property http://arcos.rack/REVIEW#author (ranging over http://arcos.rack/REVIEW#REVIEW) changed cardinality to unconstrained.

[Revert review_log to be an entity](https://github.com/ge-high-assurance/RACK/commit/581f1820855eee2445d9e8bfdbb639e169e9391e)

- Class http://arcos.rack/REVIEW#REVIEW_LOG used to be a type of http://arcos.rack/REVIEW#REPORT, is now a type of http://arcos.rack/REVIEW#ENTITY.

[Incorporate ontology review for REVIEW](https://github.com/ge-high-assurance/RACK/commit/44393cc30bb0ba7482acd21b2e68576b577179f9)

- Class http://arcos.rack/REVIEW#REVIEW_LOG used to be a type of http://arcos.rack/REVIEW#ENTITY, is now a type of http://arcos.rack/REVIEW#REPORT.
- Property http://arcos.rack/REVIEW#reviews used to be a type of http://arcos.rack/REVIEW#wasDerivedFrom, is now a type of http://arcos.rack/REVIEW#wasImpactedBy.
- Property http://arcos.rack/REVIEW#author (ranging over http://arcos.rack/REVIEW#REVIEW) changed cardinality to single value.

[Remove cardinality constraints from REQUIREMENTS conditions](https://github.com/ge-high-assurance/RACK/commit/ff31a28051a5e348fd2474fce5360195999ddb3a)

- Property http://arcos.rack/REQUIREMENTS#givenText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to unconstrained.
- Property http://arcos.rack/REQUIREMENTS#ifText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to unconstrained.
- Property http://arcos.rack/REQUIREMENTS#thenText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to unconstrained.

[Move from text to description](https://github.com/ge-high-assurance/RACK/commit/13ed266ba5730cebe75c0c48f6ba83af69429122)

- Property http://arcos.rack/REQUIREMENTS#text (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) was renamed to http://arcos.rack/PROV-S#description (ranging over http://arcos.rack/PROV-S#THING).
- Property http://arcos.rack/REQUIREMENTS#text (ranging over http://arcos.rack/REQUIREMENTS#DATA_DICTIONARY) was renamed to http://arcos.rack/PROV-S#description (ranging over http://arcos.rack/PROV-S#THING).

[Incorporate ontology review for REQUIREMENTS](https://github.com/ge-high-assurance/RACK/commit/d8271d216704351cf0007a04abac47f4abc993ad)

- Property http://arcos.rack/REQUIREMENTS#text (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to single value.
- Property http://arcos.rack/REQUIREMENTS#givenText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to at most 1 value.
- Property http://arcos.rack/REQUIREMENTS#ifText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to at most 1 value.
- Property http://arcos.rack/REQUIREMENTS#thenText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to at most 1 value.
- Property http://arcos.rack/REQUIREMENTS#text (ranging over http://arcos.rack/REQUIREMENTS#DATA_DICTIONARY_TERM) changed cardinality to at most 1 value.
- Property http://arcos.rack/REQUIREMENTS#governs used to be a type of http://arcos.rack/REQUIREMENTS#wasDerivedFrom, is now a type of http://arcos.rack/REQUIREMENTS#wasImpactedBy.
- Property http://arcos.rack/REQUIREMENTS#satisfies used to be a type of http://arcos.rack/REQUIREMENTS#wasDerivedFrom, is now a type of http://arcos.rack/REQUIREMENTS#wasImpactedBy.
- Property http://arcos.rack/REQUIREMENTS#mitigates used to be a type of http://arcos.rack/REQUIREMENTS#wasDerivedFrom, is now a type of http://arcos.rack/REQUIREMENTS#wasImpactedBy.
- Property http://arcos.rack/REQUIREMENTS#providedBy used to be a type of http://arcos.rack/REQUIREMENTS#wasDerivedFrom, is now a type of http://arcos.rack/REQUIREMENTS#wasImpactedBy.
- Property http://arcos.rack/REQUIREMENTS#consumedBy used to be a type of http://arcos.rack/REQUIREMENTS#wasDerivedFrom, is now a type of http://arcos.rack/REQUIREMENTS#wasImpactedBy.

[Incorporate ontology review changes to PROV-S](https://github.com/ge-high-assurance/RACK/commit/833ef18f5024fee255f77887de2c8e9bc136e56d)

- Property http://arcos.rack/PROV-S#identifier (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#title (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#description (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#dataInsertedBy (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#wasGeneratedBy (ranging over http://arcos.rack/PROV-S#ENTITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#generatedAtTime (ranging over http://arcos.rack/PROV-S#ENTITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#invalidatedAtTime (ranging over http://arcos.rack/PROV-S#ENTITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#startedAtTime (ranging over http://arcos.rack/PROV-S#ACTIVITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#endedAtTime (ranging over http://arcos.rack/PROV-S#ACTIVITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#agentName (ranging over http://arcos.rack/PROV-S#AGENT) was renamed to http://arcos.rack/PROV-S#title (ranging over http://arcos.rack/PROV-S#THING).

[Incorporate ontology-review changes to ANALYSIS Rename ANALYSIS_REPORT to ANALYSIS_OUTPUT](https://github.com/ge-high-assurance/RACK/commit/90f2d4f55668786ffa01bba2a646c7468849c97d)

- Class http://arcos.rack/ANALYSIS#ANALYSIS_REPORT was renamed to http://arcos.rack/ANALYSIS#ANALYSIS_OUTPUT.
- Property http://arcos.rack/ANALYSIS#result (ranging over http://arcos.rack/ANALYSIS#ANALYSIS_OUTPUT) changed cardinality to at most 1 value.
- Property http://arcos.rack/ANALYSIS#analyzes used to be a type of http://arcos.rack/ANALYSIS#wasDerivedFrom, is now a type of http://arcos.rack/ANALYSIS#wasImpactedBy.
- Property http://arcos.rack/ANALYSIS#fromReport (ranging over http://arcos.rack/ANALYSIS#ANALYSIS_ANNOTATION) changed cardinality to single value.
- Property http://arcos.rack/ANALYSIS#annotationType (ranging over http://arcos.rack/ANALYSIS#ANALYSIS_ANNOTATION) changed cardinality to single value.

[Incorporate ontology review for DOCUMENT](https://github.com/ge-high-assurance/RACK/commit/10da69db606ebdc721fd3f8e003ef2099a5fdc43)

- Class http://arcos.rack/DOCUMENT#DOCUMENT was created.
- Property http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#DESCRIPTION) was renamed to http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DESCRIPTION) was renamed to http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#DESCRIPTION) was renamed to http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#references (ranging over http://arcos.rack/DOCUMENT#DESCRIPTION) was renamed to http://arcos.rack/DOCUMENT#references (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#PLAN) was renamed to http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#PLAN) was renamed to http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#PLAN) was renamed to http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#approvalAuthority (ranging over http://arcos.rack/DOCUMENT#PLAN) was renamed to http://arcos.rack/DOCUMENT#approvalAuthority (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#references (ranging over http://arcos.rack/DOCUMENT#PLAN) was renamed to http://arcos.rack/DOCUMENT#references (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#PROCEDURE) was renamed to http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#PROCEDURE) was renamed to http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#PROCEDURE) was renamed to http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#approvalAuthority (ranging over http://arcos.rack/DOCUMENT#PROCEDURE) was renamed to http://arcos.rack/DOCUMENT#approvalAuthority (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#REPORT) was renamed to http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#REPORT) was renamed to http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#REPORT) was renamed to http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#dateOfInitiation (ranging over http://arcos.rack/DOCUMENT#REQUEST) was renamed to http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#REQUEST) was renamed to http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#originatorOfRequest (ranging over http://arcos.rack/DOCUMENT#REQUEST) was renamed to http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#approvalAuthority (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#approvalAuthority (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#references (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#references (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#title (ranging over http://arcos.rack/DOCUMENT#SECTION) was renamed to http://arcos.rack/PROV-S#title (ranging over http://arcos.rack/PROV-S#THING).

[Incorporate ontology-review changes to CONFIDENCE](https://github.com/ge-high-assurance/RACK/commit/fa603aad886439eb6a94e44e2c6f4851af16c9a3)

- Property http://arcos.rack/CONFIDENCE#assesses used to be a type of http://arcos.rack/CONFIDENCE#wasDerivedFrom, is now a type of http://arcos.rack/CONFIDENCE#wasImpactedBy.
- Class http://arcos.rack/CONFIDENCE#Probability was deleted.

[Incorporate ontology review for HAZARD](https://github.com/ge-high-assurance/RACK/commit/05a03cd687e3bdce425794763e0957d3ccaf8ff0)

- Property http://arcos.rack/HAZARD#definition (ranging over http://arcos.rack/HAZARD#HAZARD) changed cardinality to at most 1 value.
- Property identified used to be a type of wasGeneratedBy, no longer.
- Property http://arcos.rack/HAZARD#source used to be a type of http://arcos.rack/HAZARD#wasDerivedFrom, is now a type of http://arcos.rack/HAZARD#wasImpactedBy.
- Property identified used to be a type of wasGeneratedBy, no longer.

[Merge pull request #250 from ge-high-assurance/ontology-review/agents](https://github.com/ge-high-assurance/RACK/commit/9af9030fe191d564875c067f6e0319ca6b52b798)

> - [Ontology review: AGENTS](https://github.com/ge-high-assurance/RACK/commit/d69285ee059a6c2c2b3ec793aa4abe71bce79189)<br/>

- Property http://arcos.rack/AGENTS#employedBy (ranging over http://arcos.rack/AGENTS#PERSON) changed cardinality to at most 1 value.
- Property http://arcos.rack/AGENTS#name (ranging over http://arcos.rack/AGENTS#ORGANIZATION) was renamed to http://arcos.rack/PROV-S#agentName (ranging over http://arcos.rack/PROV-S#AGENT).
- Property http://arcos.rack/AGENTS#name (ranging over http://arcos.rack/AGENTS#PERSON) was renamed to http://arcos.rack/PROV-S#agentName (ranging over http://arcos.rack/PROV-S#AGENT).
- Class http://arcos.rack/AGENTS#SOFTWAREAGENT was deleted.
- Property http://arcos.rack/AGENTS#toolVersion was created.
- Property http://arcos.rack/PROV-S#agentName was created.

[Merge pull request #263 from ge-high-assurance/ontology-review/testing](https://github.com/ge-high-assurance/RACK/commit/2e079bb2a32b3cc1b3153d44ad0c21e27507937f)

> - [Incorporate ontology review for TESTING](https://github.com/ge-high-assurance/RACK/commit/1c25a1b83e76eb9ca94b86402bcd335f79f80528)<br/>

- Property http://arcos.rack/TESTING#verifies used to be a type of http://arcos.rack/TESTING#wasDerivedFrom, is now a type of http://arcos.rack/TESTING#wasImpactedBy.
- Property http://arcos.rack/TESTING#result (ranging over http://arcos.rack/TESTING#TEST_RESULT) changed cardinality to single value.
- Range of property http://arcos.rack/TESTING#confirms was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/TESTING#TEST.
- Property http://arcos.rack/TESTING#confirms used to be a type of http://arcos.rack/TESTING#wasDerivedFrom, is now a type of http://arcos.rack/TESTING#wasImpactedBy.

[Merge pull request #248 from ge-high-assurance/em/wasDerivedFrom](https://github.com/ge-high-assurance/RACK/commit/ae0a7660b0afdd53ff334577fbdea7749abe6cf6)

> - [Create finer wasDerivedFrom distinctions](https://github.com/ge-high-assurance/RACK/commit/14c4d9994099bcea9104677e5fdc99a13549f252)<br/>
> - [Update PROV-S.sadl](https://github.com/ge-high-assurance/RACK/commit/204e15c76baece8ddafe5046248d9e262f91a33f)<br/>
> - [Update PROV-S.sadl](https://github.com/ge-high-assurance/RACK/commit/3588cafe740bc1f7ff0d27896e0259842cd9f0b2)<br/>
> - [Update PROV-S.sadl](https://github.com/ge-high-assurance/RACK/commit/8d386ecf709a334bb8dfa67f1d46c7f3bf492c2a)<br/>

- Property http://arcos.rack/PROV-S#wasRevisionOf was created.
- Property http://arcos.rack/PROV-S#wasImpactedBy was created.