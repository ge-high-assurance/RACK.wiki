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

 * the data model supported by RACK
 * how to install and verify installation of RACK-in-a-box
 * how to use the various APIs supported by RACK-in-a-Box
 * sample data included in the RACK-in-a-Box distribution for exploration and testing
 * sample queries included in the RACK-in-a-Box distribution for instructional purposes 

## The RACK Data Model

### Data Model Diagrams

### Logical Layer Data Model
The logical layer of a data model describes data in terms of the domain, in the way that users would describe their data. RACK uses a specialization of a [_semantic data model_](https://en.wikipedia.org/wiki/Semantic_data_model) called the [entity-relationship (E-R) model](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) as its conceptual model framework. In this type of data model, there are _entities_ that often have _relationships_ with other _entities_, and both the entities and relationships may have _attributes_.

RACK leverages two distinct sub-classes of logical model: _provenance_ models and _structural_ models.

#### Understanding the diagrams

The diagrams below give a visual representation of the data model using a graph representation.

* **Nodes** in the graph represent classes of data that can be stored in the database.
* The attributes that can be associated with instances of those classes are listed on those nodes.
* **Solid edges** in the graph represent named relationships between instances of these classes.
* **Dashed edges** capture the sub-classing relationships between classes. When presenting the larger portions of the ontology the subclassing relationships are omitted to keep the graph understandable.
* **Blue** nodes are classes being defined in the current diagram
* **Yellow** nodes are classes that are already defined and are imported into the current graph. Notably any attributes or relationships specific to an imported node are not displayed.

![DiagramExample](images/DiagramExample.png)

In this isolated example we can see that:

* *HAZARD* is a class of data that can be stored
* *HAZARD* is a subclass of *ENTITY*
* *HAZARD* has a *source* relationship to other *ENTITY* data
* *HAZARD* has a *definition* attribute
* *HAZARD* is being defined in this section
* *ENTITY* is already defined as is imported from an earlier section

#### Provenance Modeling in RACK

One part of the RACK data model deals with provenance: how and from where things documented in the RACK database came to be. This part of the RACK data model follows the [W3C-PROV](https://www.w3.org/TR/prov-overview/) provenance model:

![PROVmodel](images/PROVbasics.png)

As shown in the figure above, the basic PROV model includes

* **Entities**, that are physical, digital, or other _things_. RACK can describe the _provenance_ of these things, as well as associations between things.
* **Activities**, that explain how entities come into existence, or how the attributes of those entities change over time. Activities include actions by individuals or computer systems, as well as processes that combine multiple actions to achieve creation or alteration of entities. Activities not only create or alter entities: they may also use entities as inputs to control or affect that creation of alteration.
* **Agents**, that take roles in Activities or have responsibility for those Activities. An agent may be physical (a person, for example), digital (a piece of software), an organization, or anything else that may be held accountable for an Activity.
* **Derivation**, that describes how one entity's existence or characteristics are due to or derived in some measure from another entity. A specialized form of derivation is when one entity is a REVISION OF another entity.
* **Traceability**, which is a variant of derivation that describes how an entity satisfies a need expressed by another entity. For example, a piece of software may SATISFY a requirement.

In this model all objects added to the system are described by a domain-specific unique identifier string called **uniqueIdentifier** -- effectively a primary key. All of the objects in the model will be instances of **ENTITY**, **AGENT**, **ACTIVITY**, or one of the sub-classes of these three core classes as described below. Note that some relationship classes in the ontology relate sub-class instances to class instances. This approach offers some generality (we hope not too much) in data modeling, that we hope will make it easier for TA1 users to ingest data successfully into RACK.

The full PROV model is more expressive than we currently need for ARCOS. However, as the program progresses, we may leverage other PROV expressions. We might for example use **Roles** that describe the function that an entity played in an Activity; and **Plans** that describe a process used to guide or control an Activity.



#### Structural Modeling in RACK
Another part of the RACK data model deals with _structural_ relationships among entities. Systems for which ARCOS may build assurance cases are complex structures with many interoperable components. Unlike with provenance, we know of no _de facto_ standard for describing the structures we see in the ARCOS domain. Instead, we fall back on intuitive compositional relationships such as _isPartOf_.

### Physical Layer Data Model
The physical layer of a data model describes how data is represented. The aim of RACK is to prevent users from needing insight into our physical layer model, instead providing APIs that operate at the logical layer. At present, RACK aims to use the [Resource Data Framework (RDF)](https://www.w3.org/RDF/) triple store model, and may in future extend to a _polystore_ model that mixes RDF with a graph database.

### Details of the RACK Logical Data Model

The RACK data model is subdivided into modules. Interconnectivity within each module is intended to be rich, but interconnectivity between modules also exists. In the following sections, we describe each module's current definition.

In the diagrams below, elements shown in tan are base PROV classes, while elements in blue are our specializations for ARCOS. In our diagrams, and in some of our narrative descriptions of them, we use informal wording to describe our data model. While intended to be more intuitive than a formal meta-model description, it is also somewhat less precise. For example, we may say that a _Requirement_ is an _ENTITY_, when in a formal description, we would instead say that each instance of the Requirement class is an instance of the ENTITY super-class.


<details>

  <summary>Analysis</summary>

![AnalysisModel](images/Analysis.png)

  _Analysis_ is a sub-class of ACTIVITY. Each instance of Analysis is performed by an instance of the AGENT class. Each Analysis instance produces an instance of _Analysis Report_. Analysis report is a sub-class of ENTITY. Each _Analysis Report_ instance analyzes an instance of ENTITY, and has as a result an instance of _analysis result_.

  **TODO** Add screen shot of ingest templates for this portion of the data model.
  
  See the details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/ANALYSIS.sadl).
</details>

<details>

  <summary>Hazards</summary>

![HazardModel](images/Hazard.png)

  _Hazard_ is a sub-class of ENTITY. A Hazard instance has as its source an instance of ENTITY. _Hazard Identification_ is a sub-class of ACTIVITY. Each instance of Hazard Identification is authored by an instance of AGENT. Not shown yet in this model is the relationship class that connects the Hazard class to the Hazard Identification class.

  **TODO** Add screen shot of ingest templates for this portion of the data model.

  See the details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/HAZARD.sadl).

</details>

<details>

  <summary>Requirements</summary>

![RequirementsModel](images/Requirement.png)

  *Requirement* is a sub-class of ENTITY, and may represent a requirement at any level of abstraction. For example, a low-level requirements may be satisfied by a code files, while a higher-level requirement may be  satisfied by lower-level requirements. A requirement instance has a human-readable representation of the requirement it models, stored in the *text* attribute.

 The **governs** relation connects requirements to entities which are the subject of the requirement. These will typically be **SYSTEM** entities.

 The **satisfies** relation connects requirements to higher-level requirements. These will typically be **REQUIREMENT** entities.

 The **mitigates** relation connects requirements to the hazards being mitigated by the requirement. These will typically be **HAZARD** entities.

 A **DATA_DICTIONARY_TERM** captures input and output elements of requirements. A human-readable representation of the term will be stored in the **text** property. These terms are linked to the requirements that use them as inputs with **consumedBy** and those that use them as outputs with **providedBy**. These terms help requirements to be linked at a finer granularity that a simple **satisfies** relation.

 The **createdBy** relation connects requirements and data dictionary terms to the **REQUIREMENT_DEVELOPMENT** activity that generated them.

 A **REQUIREMENT_DEVELOPMENT** activity tracks all of the data associated with creating one or more requirements.

 The **author** relation connects a requirement development activity to the authors agents.

 The **referenced** relation connects a requirement development activity to the source materials used in development. There currently isn't a detailed class for these materials so they would need to be represented as a generic **ENTITY**.

 The **governedBy** relation connects a requirement development activity to the process documents guiding the development of these requirements. There currently isn't a detailed class for these materials so they would need to be represented as a generic **ENTITY**.

**TODO** Add screen shot of ingest templates for this portion of the data model.

See the details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/REQUIREMENTS.sadl).
</details>

<details>

  <summary>Reviews</summary>

![ReviewModel](images/Review.png)


  A _Review_ is an ACTIVITY conducted by an _Author_ and possibly _Reviewers_, governed by a review _Process_. The subject of the _Review_ is the thing _Reviewed_.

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

  This part of the ontology describes the structure of the software entities for which we store evidence. This structure information is meant as a framework off which we can hang that evidence, so we can easily find relevant evidence later, during assurance case construction.

  Software comes in both executable and source flavors. A _Package File_ is deployable as executable and comprised of one or more _Object File_, while a _Code File_ is something from which a _Package File_ is built. A _Code File_ may satisfy _Requirements_, and is written in one or more _Languages_ (probably one, but you never know who might embed ASM code in C, for example), each possibly with a particular _Version_. A _Code File_ is created by an _Author_ AGENT.

The Software ontology object properties are shown in this diagram. Due to the higher complexity of this ontology the subclassing relations are hidden from the diagram and are listed below the diagram.

![SoftwareRelations](images/SoftwareRelations.png)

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

![SystemModel](images/System.png)


A _System_ is a composable ENTITY that may be part of a larger ENTITY (also a _System). Each _System_ is produced by a _System Development_ ACTIVITY. A _System_ may require other entities to be present in order to work, and may provide entities as output. Each _System_ has _Interfaces_, each of which has _sources_ and _destinations_.

**TODO** Add screen shot of ingest templates for this portion of the data model.


See details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/SYSTEM.sadl).

</details>

<details>

<summary>Testing</summary>

![TestingModel](images/Testing.png)


A _Test_ is an ENTITY that _Verifies_ another ENTITY (usually a _Requirement_). _Tests_ are generated by _Test Development_ ACTIVITIES that are conducted by AGENTs. _Tests_ are _Executed_ on ENTITIES (usually _Systems_) and generate _Test Results_ that include a _Status_ (Pass, Fail, Indeterminate) that _Confirms_ an ENTITY (usually a _Requirement_).

**TODO** Add screen shot of ingest templates for this portion of the data model.
 

See details [here](https://github.com/ge-high-assurance/RACK/blob/master/RACK-Ontology/ontology/TESTING.sadl).
</details>


## Installing RACK-in-a-Box on Your System

### Overview

### System Requirements

### Installation Instructions
See details [here](https://github.com/ge-high-assurance/RACK-box).

### Testing Instructions

### Bringing up RiB and Getting Ready for Use
**TODO** include:
- [ ] launching SPARQLgraph and the optional battery demo
- [ ] finding the port number for REST API calls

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


