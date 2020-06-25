## TODO List for this Document
- [ ] Move the "Installation" section to the top, use sub-pages for Ontology, Turnstile Model, Queries [Dave]
- [ ] Explain color in diagrams, replace / differentiate "is-a" by color / dashed line to indicate sub-class where needed. And relabel it as "subClassOf" [Dave]
- [ ] Harmonize queries [Dan, Paul]
- [ ] Fill in the section on how to install RACK (see outline in that section) [John, Paul Meng]
- [ ] Expand on the ontology structure [Dan, Abha, Eric]
- [ ] Fill in the description section for the Turnstile example queries [Paul Cuddihy]

## Introduction

**RACK** is a research-grade database that uses a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program. RACK provides a data ingestion interface primarily for use by ARCOS TA1 performers; a query interface for use by TA3 performers; and a data model browsing interface for use by all ARCOS performers. While RACK aims to fully support the needs of the ARCOS program, we emphasize that RACK is _not_ intended to be production-ready software, and its underlying data model is at present very preliminary.

**RACK-in-a-Box** is a fully functional version of RACK, deployable in a [Docker](https://www.docker.com/) container or as a VM. We use [containers](https://en.wikipedia.org/wiki/List_of_Linux_containers) because they allow easy deployment of packaged applications including all required libraries and dependencies, without requiring additional effort by the user to install the RACK system.

This User Guide describes

 * how to install and verify installation of RACK-in-a-box
 * the data model supported by RACK
 * how to use the various APIs supported by RACK-in-a-Box
 * sample data included in the RACK-in-a-Box distribution for exploration and testing
 * sample queries included in the RACK-in-a-Box distribution for instructional purposes 


## Installing RACK-in-a-Box on Your System

### Overview
RACK-in-a-Box can be installed either as a virtual machine image or as a Docker container. 

### System Requirements and Installation Instructions
See details [here](https://github.com/ge-high-assurance/RACK-box).

### Bringing up RiB and Getting Ready for Use
**TODO** include:
- [ ] launching SPARQLgraph and the optional battery demo
- [ ] finding the port number for REST API calls


## RACK Data Model

[link](https://github.com/ge-high-assurance/RACK/wiki/rack-data-model)
[![](https://github.com/ge-high-assurance/RACK/wiki/images/keep-calm-and-follow-the-link-5.png)](https://github.com/ge-high-assurance/RACK/wiki/rack-data-model)
[![](https://github.com/ge-high-assurance/RACK/wiki/images/keep-calm-and-follow-the-link-5.png =250x300)](https://github.com/ge-high-assurance/RACK/wiki/rack-data-model)


## Using SPARQLgraph for Testing and Exploring

Your first option for exploring RACK-in-a-Box and testing inputs and outputs may be the SPARQLgraph application described in the [installation instructions](#Installing-RACK-in-a-box-on-your-system).

SPARQLgraph is part of the [SemTK opensource project](https://github.com/ge-semtk/semtk) and has its own [Hello world wiki page](https://github.com/ge-semtk/semtk/wiki/Hello-World-SPARQLgraph).  It is a thin web client which can be used to perform many of the REST API operations available in RACK-in-a-Box.   Most will find it useful to start with this application to test queries and input files, then move to use the REST API to integrate applications later.  Therefore, this documentation will start with walk-throughs using SPARQLgraph, and address the use of the REST API later.

After reviewing the [generic SemTK wiki](https://github.com/ge-semtk/semtk/wiki), choose one of these pages to try out RACK-in-a-box.

- [ TA1 SPARQLgraph turnstile demo ](ta1-sparqlgraph-turnstile-demo)

- [ TA3 SPARQLgraph turnstile demo ](ta3-sparqlgraph-turnstile-demo)

## Using RACK-in-a-Box APIs

During this first release of RACK-in-the-Box, it is likely most users will want to use SPARQLgraph drag-and-drop interface to experiment with data and queries.  As the program proceeds, the underlying REST API can be used for tighter programmatic integration.

REST calls in RACK-in-a-box are performed with SemTK, whose REST API is documented on its wiki [REST cookbook page](https://github.com/ge-semtk/semtk/wiki/REST-cookbook).

To try REST calls, you must first follow the instructions for the installation method of your choice, and get the appropriate IP address.  This is the IP address you can substitute for "host" or "localhost" or the IP address that might appear in any of the documentation.

The REST cookbook contains links to python and javascript examples.   You may also be familiar with using [PostMan](https://www.postman.com) or [curl](https://en.wikipedia.org/wiki/CURL).   The REST services in RACK-in-a-Box support [swagger](https://swagger.io/).   For example, a good place to start is [http://localhost:12058/swagger-ui.html](http://localhost:12058/swagger-ui.html)

> Remember to substitute the correct IP address for localhost

### Try out the REST API

To learn more, you may want to try out this [REST API Swagger Demo](rest-api-swagger-demo).

## Examples

### The Turnstile Example
The Turnstile Example is a simple example that provides a small set of "realistic" evidence that is captured in RACK. The Turnstile Example describes a small system that you may see at a security gate. This example is created as a living system and as such is expected to change and evolve with the development of the RACK tool suite. The data for this example comes pre-loaded into the RACK Server, this allows users to start exploring data and queries immediately without having to provide data. Additionally, CSV files for the Turnstile Example as well as ingestion templates are included as part of the RACK-in-a-box to allows users to start exploring data import into RACK.

<details>

<summary>Turnstile System Components</summary>

![TurnstileBDD](https://github.com/ge-high-assurance/RACK/wiki/images/TurnstileBDD.png)

This block definition diagram show the basic components of the Turnstile System:
* Ingate is the physical gate that is used to meter the flow of people into the venue
* Outgate is the physical gate that counts the flow of people leaving the venue
* CounterApplication is the software that manages the running census
* Display is a simple display to show the count of people in the venue

</details>

<details>

<summary>Turnstile System Interfaces</summary>

![TurnstileIBD](https://github.com/ge-high-assurance/RACK/wiki/images/TurnstileIBD.png)

This internal block definition diagram show the basic flow of information in the Turnstile System:
* Ingate provides a signal that has the count of the people entering the venue
* Outgate provides a signal that has the count of the people exiting the venue
* CounterApplication provides a signal that has the count of the people in the venue

</details>

<details>

<summary>Turnstile System Hazards</summary>

![TurnstileSystemHazards](https://github.com/ge-high-assurance/RACK/wiki/images/TurnstileSystemHazards.png)

There are two hazards that have been identified in this example:
* The System could crash resulting in a situation where an unknown number of persons are in the venue
* The System could allow the venue to exceed capacity resulting in a situation

Furthermore, the first hazard has been analyzed further to identify two conditions that could lead to this hazard, a integer overflow condition and an integer overflow condition.

</details>

<details>

<summary>Turnstile System Requirements</summary>

The Turnstile Example provides various example requirements. System Level, High-level Software and Low-Level Software requirements are all represented in the example. In addition, Data Dictionary Terms are included to provide relationships between requirements at a given level. Examples of tracing to higher level requirement are included.

</details>

<details>

<summary>Turnstile System Testing</summary>

The Turnstile Example provides examples of testing evidence. This evidence is provided without any source materials; only evidence data is provided. This data includes tests and traces to tested requirements, test results, and test execution.

</details>

<details>

<summary>Turnstile System Software</summary>

The Turnstile Example provides examples of software evidence. Example of this evidence include source files with tracing to requirements, an Executable with tracing to Build details, including object and packaging information.

</details>

### Turnstile Data Examples for Exploration

The Turnstile Example has the following examples (Ontology Class):
* System Architecture (SYSTEM)
* System Interfaces (INTERFACE)
* System Requirements (REQUIREMENT)
* High-Level Software Requirements (REQUIREMENT and DATA_DICTIONARY_TERM)
* Low-Level Software Requirements (REQUIREMENT and DATA_DICTIONARY_TERM)
* Software Architecture (SYSTEM)
* Software Implementation (SOFTWARE) 
* System Hazards (HAZARD)
* Software Testing (TEST, TEST_RESULT, TEST_EXECUTION) 

## Turnstile Pre-defined Query Examples


