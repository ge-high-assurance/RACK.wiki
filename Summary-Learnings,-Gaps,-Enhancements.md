<h2>Problem is due to missing data in our original artifacts as received</h2>

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 64%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Pertains to:</strong></th>
<th><strong>Specific Problem</strong></th>
<th><p><strong>Long Term /</strong></p>
<p><strong>Short Term /</strong></p>
<p><strong>Will Not Address / Comments</strong></p>
<p><strong>[&amp; Owner]</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Build Info</td>
<td><p>[GrammaTech] No information on build tools or build process</p>
<ul>
<li><p>Compiler and linker vendor and version</p></li>
<li><p>Makefiles or equivalent build scripting</p></li>
</ul>
<ul>
<li><p>When were build steps done, and by whom</p></li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td>Hazard</td>
<td><p>[JHU-APL] No hazard analysis provided</p>
<p>[GrammaTech] No HAZARD information provided</p>
<p>[STR] RACK should contain information about:</p>
<ul>
<li><p>Hazard enumeration</p></li>
<li><p>Hazard mitigation – both system and extra-system</p></li>
<li><p>Requirements used to support mitigation</p></li>
</ul>
<p>[Adelard] E.g. No hazard analysis</p></td>
<td></td>
</tr>
<tr class="odd">
<td>Open Example</td>
<td>[LM-ATL] A broadly accepted surrogate (w/ justification for acceptability) usable without ITAR restrictions would be extremely valuable</td>
<td></td>
</tr>
<tr class="even">
<td>Processes</td>
<td><p>[JHU-APL] No operational data provided</p>
<p>[JHU-APL] Would be optimal to have input/output to actual certification process for this system (what was delivered, comments from certifiers, etc.)</p>
<p>[RTX] Evidence about processes</p></td>
<td></td>
</tr>
<tr class="odd">
<td>Processes</td>
<td><p>[JHU-APL] No process data provided (e.g., version control history; internal process for documentation; issue tracker data)</p>
<p>[RTX] Reviews, check lists, compliance analysis, cost, quality metrics and versions (how many versions of requirements)</p>
<p>[RTX] There is not data about DAL, Algorithms, Hardware Platform, Test Procedure, Reviews (Code reviews, Requirement’s compliance, Code conform with the standard)</p></td>
<td></td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>[STR] (Derived) Requirements should discuss pre/post conditions</td>
<td></td>
</tr>
<tr class="odd">
<td>Requirements</td>
<td><p>[STR] Requirements model details</p>
<ul>
<li><p>Missing (derived) functional requirements and relationships (derives, satisfies, etc.)</p></li>
<li><p>Missing mappings of requirements to software components</p></li>
<li><p>Additional work needed to parse requirements into conditions (e.g., CLEAR specs)</p></li>
<li><p>Missing mapping of requirements to functional pre and post conditions (contracts)</p></li>
</ul>
<p>[RTX] Nav System was not tight to any requirement or Processor. And all the requirements are tight to the processor</p>
<ul>
<li><p>It is need to be defined whether the requirements are tight to the system or the sub systems</p></li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>[Adelard] Gaps in LLR level</td>
<td></td>
</tr>
<tr class="odd">
<td>Simulation</td>
<td>[LM-ATL] No access to a configurable simulator, in source or as binary executable</td>
<td></td>
</tr>
<tr class="even">
<td>System</td>
<td><p>[LM-ATL] Insufficiently described system; all performers should have access to an authoritative ontological description of the system and its target domain</p>
<p>[RTX] There is not data about architecture, partitions</p>
<p>[Adelard] Gaps at the architectural definition level</p></td>
<td></td>
</tr>
<tr class="odd">
<td>System</td>
<td><p>[STR] Component hierarchy: system components only provided at a high level (need detailed subsystem components, interfaces, and functions)</p>
<ol type="1">
<li><p>Top-level requirements (Natural Language) are ok but not machine reasonable</p></li>
<li><p>Need architectural blocks and connections (from architecture diagrams) &amp; system activity diagrams (SysML)</p></li>
<li><p>Need component contracts (from derived requirements) with reference to pre and post condition logic</p></li>
</ol></td>
<td></td>
</tr>
<tr class="even">
<td>Tests</td>
<td>[LM-ATL] Lack of reproducibility; resolvable through access to the test suite &amp; testing environment</td>
<td></td>
</tr>
<tr class="odd">
<td>Tests</td>
<td><p>[LM-ATL] Test data lacks coverage/completeness information</p>
<p>[RTX] There are not test coverage metrics in the data.</p>
<p>[Adelard] Gaps in coverage analysis</p></td>
<td></td>
</tr>
<tr class="even">
<td>Tests</td>
<td>[LM-ATL] Test suite outputs largely define success i.e. variable A should have value a. Need for definitions of failure as well i.e. a+0.5 would be acceptable, a+&gt;0.5 would not.</td>
<td></td>
</tr>
<tr class="odd">
<td>Tests</td>
<td><p>[STR] Testing evidence</p>
<ul>
<li><p>Only unit test driver and log files provided</p></li>
<li><p>Need integration test data for precondition CPTs</p></li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td>Tests</td>
<td>[STR] Tests should refer to conditions, e.g., which pre-conditions are true for a test and which post-conditions are implied by a successful test</td>
<td></td>
</tr>
<tr class="odd">
<td>Traceability</td>
<td><p>[RTX] Current data is not grouped by sub-systems. There is an assumption that the RACK only has one sub system. For example, if a requirement is entered in the RACK, there is no way to know to which system/subsystem belongs. Therefore, for us is hard to judge which subsystem has the untraceable requirements. We thought that the connection govern was used to that, but this connection is not used consistently through all TAs. The same situation happens with other entities. For example, with test. If a test is entered and it is not connected to anything (what can happened). We cannot know to which system/subsystem belongs.</p>
<p>[RTX] There are untraceable entities, such as, requirement, test, software components, etc.</p>
<ul>
<li><p>Traceability is key in the certification process. There should be rules on ingestion that ensure that ingested data is always related to corresponding entities</p></li>
</ul>
<p>[STR] Overall, once we have the required pieces of evidence we must also ensure traceability from test results back to requirements to components!</p>
<ul>
<li><p>Not all of the required links seem present</p></li>
<li><p>(From last slide on RACK queries)</p>
<ol type="1">
<li><p>Top-level Requirements of Target-System</p></li>
<li><p>Derived Requirements of Requirement</p></li>
<li><p>Components of System</p></li>
<li><p>Requirements implemented-by component</p></li>
<li><p>Requirement tested-by Test</p></li>
<li><p>Test part-of Test-plan</p></li>
<li><p>Assumptions of Requirement</p></li>
<li><p>Guarantees of Requirement</p></li>
<li><p>Pre-conditions of Test</p></li>
<li><p>Results of Test</p></li>
</ol></li>
</ul>
<p>[Adelard] Gaps in tracebility</p></td>
<td></td>
</tr>
</tbody>
</table>

<h3>Suggested things that TA2 can do to help identify (or fill in???) the
data gaps</h3>

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 60%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Pertains to:</strong></th>
<th><strong>Specific Problem</strong></th>
<th><p><strong>Long Term /</strong></p>
<p><strong>Short Term /</strong></p>
<p><strong>Will Not Address / Comments</strong></p>
<p><strong>[&amp; Owner]</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Check for forbidden characters</td>
<td>[RTX] There are software components with characters that are not ingested by the RACK correctly. It would be good to define forbidden characters like *,…, / . Identifiers are allow to have spaces.</td>
<td>This capability exists in ingestion templates but might need upgrades to make it more usable, particularly sharing the same rules easily across many ingestion templates. -Paul</td>
</tr>
<tr class="even">
<td>Data Audit</td>
<td><p>[STR] Responsibility for RACK content quality should rest on all TAs</p>
<ul>
<li><p>TA1 for populating needed content</p></li>
<li><p>TA3 for helping to define needed content and for consuming it</p></li>
<li><p>TA2 for supporting content capture in the RACK (e.g., common ontology) and for performing basic RACK access queries as a means of assuring that the RACK repository contents are fit for program purpose</p></li>
</ul>
<p>[RTX] TA1s/TA2 know how the data is ingested. But it is up to the TA3s to query the data. For that TA3, needs to learn in detail the data structure. It would be more efficient if the TA1s could provide node groups to query their data.</p>
<p>[RTX] Some queries show (e.g., untraceable requirements) more evidence is required. TA3s can point out missing evidence. However, there is not a process that establishes what to do with that. For example, RTX found there are untraceable requirements. Who should resolve this problem?</p></td>
<td>TA2 could build a unified ingestion script that loads provided data packages and runs a set of unit tests to help check that everyone is working from the same view of the combined data. - Eric</td>
</tr>
<tr class="odd">
<td>Data Audit</td>
<td><p>[STR] We should define a set of basic queries and TA2 should run and audit the results of these queries against the RACK as part of a regular QA process</p>
<ul>
<li><p>By audit I mean confirm population of various types in the RACK relevant to the current Phase 2 system under analysis, e.g., for subsystem XXX there should be 42 requirements</p></li>
<li><p>Check traceability, e.g., requirement XXX has 3 associated test cases</p></li>
<li><p>Check harmonization between TA1 sources, e.g., requirement XXX from TA1 provide A traces to test case YYY from TA1 provider B</p></li>
</ul>
<p>[RTX] There should be rules for entering the data. For example, if a source code file is entered, it needs to be connected to a software component and a development activity.</p></td>
<td>This (and more) would be addressed by our idea of putting more (cardinality) constraints in the model then building a tool to check all the constraints and report. -Paul</td>
</tr>
<tr class="even">
<td>RACK queries</td>
<td><p>[STR] Suggested RACK queries</p>
<p>Overall, once we have the required pieces of evidence we must also ensure traceability from test results back to requirements to components!</p>
<ul>
<li><p>Not all of the required links seem present</p></li>
<li><p>(From last slide on RACK queries)</p></li>
</ul>
<ol type="1">
<li><blockquote>
<p>Top-level Requirements of Target-System</p>
</blockquote></li>
<li><blockquote>
<p>Derived Requirements of Requirement</p>
</blockquote></li>
<li><blockquote>
<p>Components of System</p>
</blockquote></li>
<li><blockquote>
<p>Requirements implemented-by component</p>
</blockquote></li>
<li><blockquote>
<p>Requirement tested-by Test</p>
</blockquote></li>
<li><blockquote>
<p>Test part-of Test-plan</p>
</blockquote></li>
<li><blockquote>
<p>Assumptions of Requirement</p>
</blockquote></li>
<li><blockquote>
<p>Guarantees of Requirement</p>
</blockquote></li>
<li><blockquote>
<p>Pre-conditions of Test</p>
</blockquote></li>
<li><blockquote>
<p>Results of Test</p>
</blockquote></li>
</ol>
<p>[RTX] There is need for defining queries that ensure that the ingested data is correct and complete. I know that there is a way in the RACK however, the queries definition should be worked amount all TAs.</p>
<p>[SRI] With heavily connected relationships among object instances multiple classes, it becomes very difficult to</p>
<p>keep track of whether we are using proper foreign key identifiers in a CSV file. We came up with a identifier naming structure/scheme to manage these and help in manual reviews of the evidence being ingested.</p>
<ol type="a">
<li><p>It would be helpful to have some automated checks to verify we have connected the entities and activities properly – e.g., requirements for component1 should point to the identifier for component1 and component2. Manual reviews can be exhausting. Example of a check would be to detect if no requirement is pointing to component2, this would indicate errors in connections.</p></li>
<li><p>If there is no object declared for an identifier used in a foreign key, there should be an automatic ingestion error reported. Not sure if RACK check and ASSIST do this.</p></li>
</ol></td>
<td>This seems like a solid short-term priority. It might be a use case for nodegroup transformation wizards. I.e. define a nodegroup that matches legal/complete version of the 10 items listed. Have a wizard/transformation that runs query(ies) to find all graph patterns that do NOT match, hopefully clearly showing what is wrong. -Paul</td>
</tr>
</tbody>
</table>

<h3> Left off from above because they are either questionable or not as
generally applicable </h3>

<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 62%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Pertains to:</strong></th>
<th><strong>Specific Problem</strong></th>
<th><p><strong>Long Term /</strong></p>
<p><strong>Short Term /</strong></p>
<p><strong>Will Not Address / Comments</strong></p>
<p><strong>[&amp; Owner]</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><p>[RTX] Evaluate relevance of the data:</p>
<ul>
<li><blockquote>
<p>GrammaTech provides a very low abstraction level, resulting in approximate 66K software components. It needs to be re-evaluated if that number of components provide relevant evidence, meaning, if they are connected to tests, to coverage metrics, to reviews, to partitions, etc. If there is not value added, the amount of component makes the RACK ingestion and query slower.</p>
</blockquote></li>
<li><blockquote>
<p>Looked Martin has tests names that are not tight to any test in the rack.</p>
</blockquote></li>
</ul>
<p>[RTX] Before ingesting data in the RACK, it should be evaluated in a council whether the data provide a usable evidence and that the purpose of this evidence is clear.</p></td>
<td></td>
</tr>
<tr class="even">
<td>What is the Vision/Purpose of RACK</td>
<td><p>[RTX] What is the vision of the RACK? That the RACK is the truth, is an evidence broker, or an index of the evidence. Our vision of the RACK is:</p>
<ul>
<li><blockquote>
<p>RACK contains evidence about a system and its development process to reason about the level of assurance of a system</p>
</blockquote></li>
</ul>
<ul>
<li><blockquote>
<p>This document does not contain any export controlled technical data.</p>
</blockquote></li>
<li><blockquote>
<p>RACK has entities about the system and its process so that it is possible to connect the entities to the evidence (e.g., RACK has 10 tests and analysis output for each test that ensure that the test covers the requirement to which is traced to)</p>
</blockquote></li>
<li><blockquote>
<p>RACK has the link to the real artifacts</p>
</blockquote></li>
<li><blockquote>
<p>RACK has abstracted enough information in the evidence that high level assurance reasoning can be done without analyzing the artifacts</p>
</blockquote></li>
</ul>
<p>[Adelard] What is the purpose of the RACK?</p>
<ul>
<li><p>The source of all knowledge</p></li>
<li><p>The consolidation of various information sources (an index) but not the source of truth</p></li>
<li><p>A broker for accessing assurance evidence / assurance services</p></li>
<li><p>The semantics of the RACK ontology and the RACK API depend on the answer to this question.</p></li>
</ul></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>[STR] Binary level software component information not relevant to ARBITER case</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>[STR] Gaps in alignment of different TA1 data sets (e.g., reference to common requirements)</td>
<td></td>
</tr>
<tr class="odd">
<td>Processes</td>
<td>[JHU-APL] Gaps in knowledge where details are redacted from documents</td>
<td></td>
</tr>
<tr class="even">
<td>Security Related</td>
<td><p>[STR]</p>
<ul>
<li><p>System security requirements (NL)</p></li>
<li><p>Environmental security plan (audit, patching, surveillance, rapid response)</p></li>
<li><p>Threat model (NL) Threat activity diagram (causal model attack fails)</p>
<ul>
<li><p>Unanticipated paths through the system</p></li>
</ul></li>
<li><p>Process activities for security that should be documented</p>
<ul>
<li><p>Enumerating risks</p></li>
<li><p>Enumerating mitigation for each risk</p></li>
<li><p>Apply mitigation (e.g., running analysis tools, adding to the design)</p></li>
</ul></li>
<li><p>Process leads to requirements that mitigates threat to ensure meeting some security requirement (traceability)?</p></li>
</ul></td>
<td></td>
</tr>
</tbody>
</table>
