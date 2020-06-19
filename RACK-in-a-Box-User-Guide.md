## TODO List for this Document
- [ ] Fill in link and instructions for interactively browsing the ontology [Andy]
- [ ] Fill in the section on how to install RACK (see outline in that section) [John, Paul Meng; Paul Cuddihy for APIs]
- [ ] Fill in the section on using the RACK APIs to ingest data and submit queries [Paul Cuddihy]
- [ ] Expand on the ontology structure [Dan, Abha, Eric]
- [ ] Fill in the description section for the Turnstile example data [Dan]
- [ ] Fill in the description section for the Turnstile example queries [Paul Cuddihy]
- [ ] Where is the WebSADL server to be hosted - talk to Mike Durling about this?
- [x] Add assignments for sections in this document to the github Issues list

## Introduction

**RACK** is a research-grade database that uses a structured semantic data model tuned to the domain of the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software) program. RACK provides a data ingestion interface primarily for use by ARCOS TA1 performers; a query interface for use by TA3 performers; and a data model browsing interface for use by all ARCOS performers. While RACK aims to fully support the needs of the ARCOS program, we emphasize that RACK is _not_ intended to be production-ready software, and its underlying data model is at present very preliminary.

**RACK-in-a-Box** is a fully functional version of RACK, deployable in a [Docker](https://www.docker.com/) container. We use [containers](https://en.wikipedia.org/wiki/List_of_Linux_containers) because they allow easy deployment of packaged applications including all required libraries and dependencies, without requiring additional effort by the user to install the RACK system.

This User Guide describes

 * the data model supported by RACK
 * how to install and verify installation of RACK-in-a-box
 * how to use the various APIs supported by RACK-in-a-Box
 * sample data included in the RACK-in-a-Box distribution for exploration and testing
 * sample queries included in the RACK-in-a-Box distribution for instructional purposes 

## The RACK Data Model

### Logical Layer Data Model
The logical layer of a data model describes data in terms of the domain, in the way that users would describe their data. RACK uses a specialization of a [_semantic data model_](https://en.wikipedia.org/wiki/Semantic_data_model) called the [entity-relationship (E-R) model](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) as its conceptual model framework. In this type of data model, there are _entities_ that often have _relationships_ with other _entities_, and both the entities and relationships may have _attributes_.

RACK leverages two distinct sub-classes of logical model: _provenance_ models and _structural_ models.

#### Provenance Modeling in RACK

One part of the RACK data model deals with provenance: how and from where things documented in the RACK database came to be. This part of the RACK data model follows the [W3C-PROV](https://www.w3.org/TR/prov-overview/) provenance model:

![PROVmodel](https://github.com/ge-high-assurance/RACK/wiki/images/PROVbasics.png)

As shown in the figure above, the basic PROV model includes

* **Entities**, that are physical, digital, or other _things_. RACK can describe the _provenance_ of these things, as well as associations between things.
* **Activities**, that explain how entities come into existence, or how the attributes of those entities change over time. Activities include actions by individuals or computer systems, as well as processes that combine multiple actions to achieve creation or alteration of entities. Activities not only create or alter entities: they may also use entities as inputs to control or affect that creation of alteration.
* **Agents**, that take roles in Activities or have responsibility for those Activities. An agent may be physical (a person, for example), digital (a piece of software), an organization, or anything else that may be held accountable for an Activity.
* **Derivation**, that describes how one entity's existence or characteristics are due to or derived in some measure from another entity. A specialized form of derivation is when one entity is a REVISION OF another entity.
* **Traceability**, which is a variant of derivation that describes how an entity satisfies a need expressed by another entity. For example, a piece of software may SATISFY a requirement.

The full PROV model is more expressive than we currently need for ARCOS. However, as the program progresses, we may leverage other PROV expression. We might for example use **Roles** that describe the function that an entity played in an Activity; and **Plans** that describe a process used to guide or control an Activity.

#### Structural Modeling in RACK
Another part of the RACK data model deals with _structural_ relationships among entities. Systems for which ARCOS may build assurance cases are complex structures with many interoperable components. Unlike with provenance, we know of no _de facto_ standard for describing the structures we see in the ARCOS domain. Instead, we fall back on intuitive compositional relationships such as _isPartOf_.

### Physical Layer Data Model
The physical layer of a data model describes how data is represented. The aim of RACK is to prevent users from needing insight into our physical layer model, instead providing APIs that operate at the logical layer. At present, RACK aims to use the [Resource Data Framework (RDF)](https://www.w3.org/RDF/) triple store model, and may in future extend to a _polystore_ model that mixes RDF with a graph database.

### Details of the RACK Logical Data Model

The RACK data model is subdivided into modules. Interconnectivity within each module is intended to be rich, but interconnectivity between modules also exists. In the following sections, we describe each module's current definition.

<details>

  <summary>Analysis</summary>

![AnalysisModel](https://github.com/ge-high-assurance/RACK/wiki/images/Analysis.png)

  _Analysis_ is an ACTIVITY, performed by an Agent, that analyzes an entity and produces a result that is an _analysis reports_ that include _analysis results_.

  **TODO** Add screen shot of ingest templates for this portion of the data model.
  
  See the details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/ANALYSIS.sadl).
</details>

<details>

  <summary>Hazards</summary>

![HazardModel](https://github.com/ge-high-assurance/RACK/wiki/images/Hazard.png)

  A _Hazard_ is an ENTITY present in one or more _Source_ entities. Each _Hazard_ is the result of a _Hazard_identification_ ACTIVITY authored by an AGENT.

  **TODO** Add screen shot of ingest templates for this portion of the data model.

  See the details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/HAZARD.sadl).

</details>

<details>

  <summary>Requirements</summary>

![RequirementsModel](https://github.com/ge-high-assurance/RACK/wiki/images/Requirement.png)


  A _Requirement_ is an ENTITY described as a string, _createdBy_ a _Requirement Development_ ACTIVITY by an _author_ who may _reference_ other entities (such as safety standards). Each _Requirement_ _governs_ some other ENTITY, and _satisfies_ (perhaps in part) a higher level requirement or some other ENTITY. A _Requirement_ may _mitigate_ a _Hazard_.  

 The **governs** relation connects requirements to entities which are the subject of the requirement. These will typically be **SYSTEM** entities.

 The **satisfies** relation connects requirements to higher-level requirements. These will typically be **REQUIREMENT** entities.

 The **mitigates** relation connects requirements to the hazards being mitigated by the requirement. These will typically be **HAZARD** entities.

 The **createdBy** relation connects requirements to the **REQUIREMENT_DEVELOPMENT** activity that generated them.

The distinction between different levels of requirements is encoded directly in the structure of which elements satisfy that requirement. A low-level requirement is likely to be _satisfied_ by a **CODE_FILE** and is likely to _satisfy_ a higher-level **REQUIREMENT**.

**TODO** Add screen shot of ingest templates for this portion of the data model.

See the details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/REQUIREMENTS.sadl).
</details>

<details>

  <summary>Reviews</summary>

![ReviewModel](https://github.com/ge-high-assurance/RACK/wiki/images/Review.png)


  A _Review_ is and ACTIVITY conducted by an _Author_ and possibly _Reviewers_, governed by a review _Process_. The subject of the _Review_ is the thing _Reviewed_.

  A _Review Log_ documents the _Review_ of the thing _Reviewed_, and describes the _Review Result_, which is one of several possible outcomes. Each _Review Log_ is created by a _Review_.

**TODO** Add screen shot of ingest templates for this portion of the data model.
  

  See details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/REVIEW.sadl).

</details>

<details>

  <summary>Assurance Arguments</summary>

  An _Argument Package_ is comprised of _Argumentation Elements_. This part of our ontology is still in development.

</details>

<details>

  <summary>Structure of Software</summary>

![SoftwareModel](https://github.com/ge-high-assurance/RACK/wiki/images/Software.png)


  This part of the ontology describes the structure of the software entities for which we store evidence. This structure information is meant as a framework off which we can hang that evidence, so we can easily find relevant evidence later, during assurance case construction.

  Software comes in both executable and source flavors. A _Package File_ is deployable as executable and comprised of one or more _Object File_s, while a _Code File_ is something from which a _Package File_ is built. A _Code File_ may satisfy _Requirements_, and is written in one or more _Languages_ (probably one, but you never know who might embed ASM code in C, for example), each possibly with a particular _Version_. A _Code File_ is created by an _Author_ AGENT.

#### Software Entities

* **CODE_FILE** represents a single file-system object containing uncompiled source code. These entities can exist to *satisfy* various **REQUIREMENT**s. They can be implemented in one or more programming *language*s. Their authorship can be *attributed* to one or more **AGENT**s. These files are typically used by **COMPILE** and **CODE_GEN** activities.
* **OBJECT_FILE** represents the output targets of various compilation activities. These files are typically machine-readable and targeted at a specific architecture. A **COMPILE** activity is the most likely source of this entity.
* **LIBRARY** represents collection of object code ready to be linked into an **EXECUTABLE**. These entities will typically be composed of many **OBJECT_FILE**s depending on the language and environment being used to generate them.
* **EXECUTABLE** represents an output of the software system development process that could be invoked on the target system. An executable might be something generated by a **BUILD** activity from **OBJECT_FILE** and **LIBRARY** entities, or it might be an executable **CODE_FILE** in the case of interpreted languages.
* **LANGUAGE** represents the programming languages used to implement **SOURCE_FILE** entities. Languages can be defined at different levels of abstraction. For example there might be a single high-level *C* language or a finer distinction could be made between versions of the language like *C99*, *GNU89*.
* **PACKAGE_FILE** represents bundles of software, documentation, and configuration files suitable for distribution to end-users.
* **CONFIG_FILE** represents both the human and machine-readable configuration information that can be used to influence any of the activities captured in the software structure. It can also represent configuration data used for testing or deployment of the system.

#### Software Agents

Software-specific agents will be programs that are run in the course of building, testing, or developing a software system. These agents are distinct from the system that is actually being developed; they exist as part of the development process itself.

* **COMPILER** agents will typically be *associated* with **COMPILE** activities. These agents correspond to compiler tools like gcc, clang, rustc, icc, etc.
* **PACKAGER** agents will typically be *associated* with **PACKAGE** activities. These agents are responsible for assembling all of the artifacts needed to create a software package as found on various operating systems and software distribution tools.
* **CODE_GENERATOR** agents will typically be *associated* with **CODE_GEN** activities. These agents correspond to code-generation tools that might be responsible for generating object model interfaces, parser generators, project skeleton generators, source-file preprocessors, etc.

#### Software Activities

* **COMPILE** is the activity that uses **CODE_FILE**s in order to create **OBJECT_FILE**s. This will typically be *associated* with a **COMPILER**.
* **CODE_DEVELOPMENT** is the activity of generating **CODE_FILES** and other entities. It can be informed by processes, requirements, 
tests, or any other entity in the ontology. This activity will be *associated* with one or more developers.
* **CODE_GEN** is the activity of running a **CODE_GEN** to produce concrete **CODE_FILE**s.
* **BUILD** is the activity the can include connect many other software activities into a single high-level action. Many other activities are likely to be *informed by* a build activity. This could include the whole process of code-generation, compilation, linking executables, packaging, etc.
* **PACKAGE** is the activity that assembles any number of software executables, source files, configuration files, documentation into a distributable archive.

**TODO** Add screen shot of ingest templates for this portion of the data model.
  
  
  See details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/SOFTWARE.sadl).


</details>

<details>

<summary>System Structure</summary>

![SystemModel](https://github.com/ge-high-assurance/RACK/wiki/images/System.png)


A _System_ is a composable ENTITY that may be part of a larger ENTITY (also a _System). Each _System_ is produced by a _System Development_ ACTIVITY. A _System_ may require other entities to be present in order to work, and may provide entities as output. Each _System_ has _Interfaces_, each of which has _sources_ and _destinations_.

**TODO** Add screen shot of ingest templates for this portion of the data model.


See details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/SYSTEM.sadl).

</details>

<details>

<summary>Testing</summary>

![TestingModel](https://github.com/ge-high-assurance/RACK/wiki/images/Testing.png)


A _Test_ is an ENTITY that _Verifies_ another ENTITY (usually a _Requirement_). _Tests_ are generated by _Test Development_ ACTIVITIES that are conducted by AGENTs. _Tests_ are _Executed_ on ENTITIES (usually _Systems_) and generate _Test Results_ that include a _Status_ (Pass, Fail, Indeterminate) that _Confirms_ an ENTITY (usually a _Requirement_).

**TODO** Add screen shot of ingest templates for this portion of the data model.
 

See details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/TESTING.sadl).
</details>

## Where to Browse the Data Model


## Installing RACK-in-a-Box on Your System

### Overview

### System Requirements

### Installation Instructions

### Testing Instructions

## Using RACK-in-a-Box APIs

### Using the Data Ingest Application Programming Interface

### Using the Query Application Programming Interface

### Using the Data Model Browsing Interface

## Examples

### The Turnstile Example
The Turnstile Example is a simple example that provides a small set of "realistic" evidence that can be captured in RACK. The Turnstile Example describes a small system that you may see at a security gate or other venue: it counts the number people that going in and the number of people that leaving, keeping track of a census for the venue and preventing too many people from being admitted at once.

This example is created as a living system and as such is expected to change and evolve with the development of the RACK tool suite.

### Turnstile Data Examples for Exploration
The Turnstile Example has the following examples (Ontology Class):
* System Architecture (SYSTEM)
* System Interfaces (INTERFACE)
* System Requirements (REQUIREMENT)
* High-Level Software Requirements (REQUIREMENT and DATA_DICTIONARY_TERM)
* Low-Level Software Requirements (REQUIREMENT and DATA_DICTIONARY_TERM)
* Software Architecture (SYSTEM)
* TBD: Software Implementation (SOFTWARE) 
* System Hazards (HAZARD)
* Software Testing (TEST, TEST_RESULT, TEST_EXECUTION) 

## Turnstile Pre-defined Query Examples


