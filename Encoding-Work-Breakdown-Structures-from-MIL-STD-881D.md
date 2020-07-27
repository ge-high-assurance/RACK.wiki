# MIL-STD-881D.pdf
One of the documents from Boeing in the first drop of 7/14/2020 is the MIL-STD-881D.pdf which provides the Work Breakdown Structure (WBS) for defense materiel systems. The systems and their WBS is provided in the Appendix and these are listed as follows.
* A: AIRCRAFT SYSTEMS
* B: ELECTRONIC OR GENERIC SYSTEMS
* C: MISSILE/ORDNANCE SYSTEMS
* D: STRATEGIC MISSILE SYSTEMS
* E: SEA SYSTEMS
* F: SPACE SYSTEMS
* G: GROUND VEHICLE SYSTEMS
* H: UNMANNED MARITIME SYSTEMS
* I: LAUNCH VEHICLE SYSTEMS
* J: INFORMATION SYSTEMS/DEFENSE BUSINESS SYSTEMS
* K: COMMON ELEMENTS
* L: RELATIONSHIP BETWEEN THE SUSTAINMENT COST REPORTING STRUCTURE AND THE WORK BREAKDOWN STRUCTURE

# Encoding WBS in Semantic Model
We have encoded the document structure of Appendix A - D including the WBS structure in our semantic model. Note that the Appendix K (which sounds promising) does not have WBS specified in the style of other Appendices and so was not included.

This process of encoding the WBS of the systems is semi-automated via an Excel file. This Excel file provides the instructions for generating the encoding and can be used to generate the encoding of other Appendices as needed. Some of the manual steps involved copying and cleaning up the text from the Appendix as well as correcting typos in the original document (for example, in Appendix C, both "Program Management" and "System Test and Evaluation" are given the WBS string 1.8; "System Test and Evaluation" should have WBS string 1.9).

An example of the encoding from Appendix A in SADL syntax is as follows. Note the use of "uniqueIdentifier", and the use of the "partOf" relationship describes the hierarchical structure.


![](https://github.com/ge-high-assurance/RACK.wiki.git/images/MIL-STD-881D.png)
