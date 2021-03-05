<!-- markdownlint-disable first-line-heading -->
<!-- markdownlint-disable line-length -->

## MIL-STD-881D

One of the documents from Boeing in the first drop of 7/14/2020 is the MIL-STD-881D.pdf which provides the Work Breakdown Structure (WBS) for defense material systems. The systems and their WBS is provided in the Appendix and these are listed as follows.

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

### Encoding WBS in Semantic Model

We have encoded the document structure of Appendix A - D including the WBS structure in our semantic model. Note that the Appendix K (which sounds promising) does not have WBS specified in the style of other Appendices and so was not included.

This process of encoding the WBS of the systems is semi-automated via an Excel file. This Excel file provides the instructions for generating the encoding and can be used to generate the encoding of other Appendices as needed. Some of the manual steps involved copying and cleaning up the text from the Appendix as well as correcting typos in the original document (for example, in Appendix C, both "Program Management" and "System Test and Evaluation" are given the WBS string 1.8; "System Test and Evaluation" should have WBS string 1.9).

An example of the encoding from Appendix A in SADL syntax is as follows. Note the use of "uniqueIdentifier", and the use of the "partOf" relationship describes the hierarchical structure.

![MIL-STD-881D.png](images/MIL-STD-881D.png)

## ARP-4754

This document discusses the development of aircraft systems taking into account the overall aircraft operating
environment and functions. This includes validation of requirements and verification of the design implementation for
certification and product assurance. It provides practices for showing compliance with the regulations and serves to
assist a company in developing and meeting its own internal standards by considering the guidelines

Appendix A of ARP-4754 outlines the aircraft/system life cycle process objectives as a table. These objectives have been captured in the data model as OBJECTIVE elements with each objective from the table being associated to a unique OBJECTIVE instance.

![ARP-4754](images/ARP-4754-Sadl.png)

## DO-178C

Provides the aviation community with guidance for determining, in a consistent manner and with an acceptable level of confidence, that the software aspects of airborne systems and equipment comply with airworthiness requirements.

Annex A  of DO-178B outlines the the process objectives as tables. These objectives have been captured in the data model as OBJECTIVE elements with each objective from the tables being associated to a unique OBJECTIVE instance.

![DO-178C](images/DO-178C-Sadl.png)

## DO-330

The purpose of this document is to provide tool qualification guidance. Software tools are widely used in multiple domains, to assist in developing, verifying, and controlling other software. In the context of this document a tool is a computer program or a functional part thereof, used to help
develop, transform, test, analyze, produce, or modify another program, its data, or its documentation. This document explains the process and objectives for qualifying tools.

Annex A  of DO-330 outlines the the process objectives as tables. These objectives have been captured in the data model as OBJECTIVE elements with each objective from the tables being associated to a unique OBJECTIVE instance.

![DO-330](images/DO-330-Sadl.png)
