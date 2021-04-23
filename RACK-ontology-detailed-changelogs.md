Changes prior to version 4.0 have not been tracked

# v4.0 → v4.1

[Commit ae0a7660b0afdd53ff334577fbdea7749abe6cf6](https://github.com/ge-high-assurance/RACK/commit/ae0a7660b0afdd53ff334577fbdea7749abe6cf6)
- Property http://arcos.rack/PROV-S#wasRevisionOf was created.
- Property http://arcos.rack/PROV-S#wasImpactedBy was created.

# v4.1 → v5.0

[Commit 2e079bb2a32b3cc1b3153d44ad0c21e27507937f](https://github.com/ge-high-assurance/RACK/commit/2e079bb2a32b3cc1b3153d44ad0c21e27507937f)
- Property http://arcos.rack/TESTING#verifies used to be a type of http://arcos.rack/TESTING#wasDerivedFrom, is now a type of http://arcos.rack/TESTING#wasImpactedBy.
- Property http://arcos.rack/TESTING#result (ranging over http://arcos.rack/TESTING#TEST_RESULT) changed cardinality to single value.
- Range of property http://arcos.rack/TESTING#confirms was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/TESTING#TEST.
- Property http://arcos.rack/TESTING#confirms used to be a type of http://arcos.rack/TESTING#wasDerivedFrom, is now a type of http://arcos.rack/TESTING#wasImpactedBy.

[Commit 9af9030fe191d564875c067f6e0319ca6b52b798](https://github.com/ge-high-assurance/RACK/commit/9af9030fe191d564875c067f6e0319ca6b52b798)
- Property http://arcos.rack/AGENTS#employedBy (ranging over http://arcos.rack/AGENTS#PERSON) changed cardinality to at most 1 value.
- Property http://arcos.rack/AGENTS#name (ranging over http://arcos.rack/AGENTS#ORGANIZATION) was renamed to http://arcos.rack/AGENTS#name (ranging over http://arcos.rack/AGENTS#AGENT).
- Property http://arcos.rack/AGENTS#name (ranging over http://arcos.rack/AGENTS#PERSON) was renamed to http://arcos.rack/AGENTS#name (ranging over http://arcos.rack/AGENTS#AGENT).
- Class http://arcos.rack/AGENTS#SOFTWAREAGENT was deleted.
- Property http://arcos.rack/AGENTS#toolVersion was created.
- Property http://arcos.rack/PROV-S#agentName was created.

[Commit 05a03cd687e3bdce425794763e0957d3ccaf8ff0](https://github.com/ge-high-assurance/RACK/commit/05a03cd687e3bdce425794763e0957d3ccaf8ff0)
- Property http://arcos.rack/HAZARD#definition (ranging over http://arcos.rack/HAZARD#HAZARD) changed cardinality to at most 1 value.
- Property identified used to be a type of wasGeneratedBy, no longer.
- Property http://arcos.rack/HAZARD#source used to be a type of http://arcos.rack/HAZARD#wasDerivedFrom, is now a type of http://arcos.rack/HAZARD#wasImpactedBy.
- Property identified used to be a type of wasGeneratedBy, no longer.

[Commit fa603aad886439eb6a94e44e2c6f4851af16c9a3](https://github.com/ge-high-assurance/RACK/commit/fa603aad886439eb6a94e44e2c6f4851af16c9a3)
- Property http://arcos.rack/CONFIDENCE#assesses used to be a type of http://arcos.rack/CONFIDENCE#wasDerivedFrom, is now a type of http://arcos.rack/CONFIDENCE#wasImpactedBy.
- Class http://arcos.rack/CONFIDENCE#Probability was deleted.

[Commit 10da69db606ebdc721fd3f8e003ef2099a5fdc43](https://github.com/ge-high-assurance/RACK/commit/10da69db606ebdc721fd3f8e003ef2099a5fdc43)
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
- Property http://arcos.rack/DOCUMENT#dateOfInitiation (ranging over http://arcos.rack/DOCUMENT#REQUEST) was renamed to http://arcos.rack/DOCUMENT#dateOfInitiation (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#REQUEST) was renamed to http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#originatorOfRequest (ranging over http://arcos.rack/DOCUMENT#REQUEST) was renamed to http://arcos.rack/DOCUMENT#originatorOfRequest (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#dateOfIssue (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#status (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#issuingOrganization (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#approvalAuthority (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#approvalAuthority (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#references (ranging over http://arcos.rack/DOCUMENT#SPECIFICATION) was renamed to http://arcos.rack/DOCUMENT#references (ranging over http://arcos.rack/DOCUMENT#DOCUMENT).
- Property http://arcos.rack/DOCUMENT#title (ranging over http://arcos.rack/DOCUMENT#SECTION) was renamed to http://arcos.rack/DOCUMENT#title (ranging over http://arcos.rack/DOCUMENT#THING).

[Commit d48e208669c589d070c7c5fb7e3129ababbb9193](https://github.com/ge-high-assurance/RACK/commit/d48e208669c589d070c7c5fb7e3129ababbb9193)

[Commit 90f2d4f55668786ffa01bba2a646c7468849c97d](https://github.com/ge-high-assurance/RACK/commit/90f2d4f55668786ffa01bba2a646c7468849c97d)
- Class http://arcos.rack/ANALYSIS#ANALYSIS_REPORT was renamed to http://arcos.rack/ANALYSIS#ANALYSIS_OUTPUT.
- Property http://arcos.rack/ANALYSIS#result (ranging over http://arcos.rack/ANALYSIS#ANALYSIS_OUTPUT) changed cardinality to at most 1 value.
- Property http://arcos.rack/ANALYSIS#analyzes used to be a type of http://arcos.rack/ANALYSIS#wasDerivedFrom, is now a type of http://arcos.rack/ANALYSIS#wasImpactedBy.
- Property http://arcos.rack/ANALYSIS#fromReport (ranging over http://arcos.rack/ANALYSIS#ANALYSIS_ANNOTATION) changed cardinality to single value.
- Property http://arcos.rack/ANALYSIS#annotationType (ranging over http://arcos.rack/ANALYSIS#ANALYSIS_ANNOTATION) changed cardinality to single value.

[Commit 833ef18f5024fee255f77887de2c8e9bc136e56d](https://github.com/ge-high-assurance/RACK/commit/833ef18f5024fee255f77887de2c8e9bc136e56d)
- Property http://arcos.rack/PROV-S#identifier (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#title (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#description (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#dataInsertedBy (ranging over http://arcos.rack/PROV-S#THING) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#wasGeneratedBy (ranging over http://arcos.rack/PROV-S#ENTITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#generatedAtTime (ranging over http://arcos.rack/PROV-S#ENTITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#invalidatedAtTime (ranging over http://arcos.rack/PROV-S#ENTITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#startedAtTime (ranging over http://arcos.rack/PROV-S#ACTIVITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#endedAtTime (ranging over http://arcos.rack/PROV-S#ACTIVITY) changed cardinality to at most 1 value.
- Property http://arcos.rack/PROV-S#agentName (ranging over http://arcos.rack/PROV-S#AGENT) was renamed to http://arcos.rack/PROV-S#agentName (ranging over http://arcos.rack/PROV-S#THING).

[Commit d8271d216704351cf0007a04abac47f4abc993ad](https://github.com/ge-high-assurance/RACK/commit/d8271d216704351cf0007a04abac47f4abc993ad)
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

[Commit 13ed266ba5730cebe75c0c48f6ba83af69429122](https://github.com/ge-high-assurance/RACK/commit/13ed266ba5730cebe75c0c48f6ba83af69429122)
- Property http://arcos.rack/REQUIREMENTS#text (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) was renamed to http://arcos.rack/REQUIREMENTS#text (ranging over http://arcos.rack/REQUIREMENTS#THING).
- Property http://arcos.rack/REQUIREMENTS#text (ranging over http://arcos.rack/REQUIREMENTS#DATA_DICTIONARY) was renamed to http://arcos.rack/REQUIREMENTS#text (ranging over http://arcos.rack/REQUIREMENTS#THING).

[Commit ff31a28051a5e348fd2474fce5360195999ddb3a](https://github.com/ge-high-assurance/RACK/commit/ff31a28051a5e348fd2474fce5360195999ddb3a)
- Property http://arcos.rack/REQUIREMENTS#givenText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to unconstrained.
- Property http://arcos.rack/REQUIREMENTS#ifText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to unconstrained.
- Property http://arcos.rack/REQUIREMENTS#thenText (ranging over http://arcos.rack/REQUIREMENTS#REQUIREMENT) changed cardinality to unconstrained.

[Commit 44393cc30bb0ba7482acd21b2e68576b577179f9](https://github.com/ge-high-assurance/RACK/commit/44393cc30bb0ba7482acd21b2e68576b577179f9)
- Class http://arcos.rack/REVIEW#REVIEW_LOG used to be a type of http://arcos.rack/REVIEW#ENTITY, is now a type of http://arcos.rack/REVIEW#REPORT.
- Property http://arcos.rack/REVIEW#reviews used to be a type of http://arcos.rack/REVIEW#wasDerivedFrom, is now a type of http://arcos.rack/REVIEW#wasImpactedBy.
- Property http://arcos.rack/REVIEW#author (ranging over http://arcos.rack/REVIEW#REVIEW) changed cardinality to single value.

[Commit 581f1820855eee2445d9e8bfdbb639e169e9391e](https://github.com/ge-high-assurance/RACK/commit/581f1820855eee2445d9e8bfdbb639e169e9391e)
- Class http://arcos.rack/REVIEW#REVIEW_LOG used to be a type of http://arcos.rack/REVIEW#REPORT, is now a type of http://arcos.rack/REVIEW#ENTITY.

[Commit b721c16f0f7420a8ccd92bda0d98a96c16dc62b8](https://github.com/ge-high-assurance/RACK/commit/b721c16f0f7420a8ccd92bda0d98a96c16dc62b8)
- Property http://arcos.rack/REVIEW#author (ranging over http://arcos.rack/REVIEW#REVIEW) changed cardinality to unconstrained.

[Commit c6692fed3e150e7df53d4a2a8f8c84f760087420](https://github.com/ge-high-assurance/RACK/commit/c6692fed3e150e7df53d4a2a8f8c84f760087420)

[Commit 4f9fce78e36a6dc75f1702ab50da6a4ac801dd5e](https://github.com/ge-high-assurance/RACK/commit/4f9fce78e36a6dc75f1702ab50da6a4ac801dd5e)

[Commit 643839e7d8036731ba1da767942c8e74c2876e2e](https://github.com/ge-high-assurance/RACK/commit/643839e7d8036731ba1da767942c8e74c2876e2e)
- Property http://arcos.rack/FILE#filename (ranging over http://arcos.rack/FILE#FILE) changed cardinality to single value.
- Property http://arcos.rack/FILE#fileParent (ranging over http://arcos.rack/FILE#FILE) was renamed to http://arcos.rack/FILE#fileParent (ranging over http://arcos.rack/FILE#FILE).
- Property http://arcos.rack/FILE#satisfies used to be a type of http://arcos.rack/FILE#wasDerivedFrom, is now a type of http://arcos.rack/FILE#wasImpactedBy.
- Property http://arcos.rack/FILE#createBy (ranging over http://arcos.rack/FILE#FILE) changed cardinality to at most 1 value.
- Property http://arcos.rack/SOFTWARE#definedIn (ranging over http://arcos.rack/SOFTWARE#FILE) was renamed to http://arcos.rack/SOFTWARE#definedIn (ranging over http://arcos.rack/SOFTWARE#FILE).
- Range of property http://arcos.rack/FILE#definedIn was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/FILE#FILE.

[Commit bdfef3d7ea9b3c9fc085defa8e26256f646097d9](https://github.com/ge-high-assurance/RACK/commit/bdfef3d7ea9b3c9fc085defa8e26256f646097d9)
- Property http://arcos.rack/SOFTWARE#compiledBy used to be a type of http://arcos.rack/SOFTWARE#used, is now a type of http://arcos.rack/SOFTWARE#wasAssociatedWith.
- Property http://arcos.rack/SOFTWARE#packagedBy used to be a type of http://arcos.rack/SOFTWARE#used, is now a type of http://arcos.rack/SOFTWARE#wasAssociatedWith.
- Range of property http://arcos.rack/SOFTWARE#mentions was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/SOFTWARE#COMPONENT.
- Range of property http://arcos.rack/SOFTWARE#subcomponentOf was changed from http://arcos.rack/PROV-S#ENTITY to http://arcos.rack/SOFTWARE#COMPONENT.
- Property http://arcos.rack/SOFTWARE#name (ranging over http://arcos.rack/SOFTWARE#COMPONENT) was renamed to http://arcos.rack/SOFTWARE#name (ranging over http://arcos.rack/SOFTWARE#THING).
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

[Commit 78eaae3db5ed184c90f4f14d34a4fc000f04bdac](https://github.com/ge-high-assurance/RACK/commit/78eaae3db5ed184c90f4f14d34a4fc000f04bdac)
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

# v5.0 → v5.1

[Commit b25d07626e4693cd370a2070e17f6baa825a1d43](https://github.com/ge-high-assurance/RACK/commit/b25d07626e4693cd370a2070e17f6baa825a1d43)
- Class http://arcos.rack/MODEL#MODEL was created.
- Property http://arcos.rack/REQUIREMENTS#givenText was deleted.
- Property http://arcos.rack/REQUIREMENTS#ifText was deleted.
- Property http://arcos.rack/REQUIREMENTS#thenText was deleted.

# v5.1 → master (as of April 23rd 2021)

[Commit 09b79d6c0e7f72b533a3ad21e776b200a973698a](https://github.com/ge-high-assurance/RACK/commit/09b79d6c0e7f72b533a3ad21e776b200a973698a)
- Property http://arcos.rack/HAZARD#effect (ranging over http://arcos.rack/HAZARD#HAZARD) changed cardinality to at most 1 value.
- Property http://arcos.rack/HAZARD#severity (ranging over http://arcos.rack/HAZARD#HAZARD) changed cardinality to at most 1 value.
- Property http://arcos.rack/HAZARD#likelihood (ranging over http://arcos.rack/HAZARD#HAZARD) changed cardinality to at most 1 value.
- Property http://arcos.rack/SYSTEM#parentFunction (ranging over http://arcos.rack/SYSTEM#FUNCTION) changed cardinality to at most 1 value.

[Commit e18de6ebaa298881aab7e8e69580905ffb97e0c4](https://github.com/ge-high-assurance/RACK/commit/e18de6ebaa298881aab7e8e69580905ffb97e0c4)

[Commit 7202dbdb81274e521b0e2cdd3afedeb2a6204567](https://github.com/ge-high-assurance/RACK/commit/7202dbdb81274e521b0e2cdd3afedeb2a6204567)