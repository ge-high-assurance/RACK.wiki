## TODO List for this Document
- [ ] Fill in link and instructions for interactively browsing the ontology
- [ ] Add assignments for sections in this document to the Issues list

## Introduction

RACK is a research-grade entity-relational database that uses a data model tuned to the domain of the DARPA ARCOS program. RACK provides a data ingestion interface primarily for use by ARCOS TA1 performers; a query interface for use by TA3 performers; and a data model browsing interface for use by all ARCOS performers. While RACK aims to fully support the needs of the ARCOS program, we emphasize that RACK is _not_ intended to be production-ready software. 

RACK-in-a-Box is a fully functional version of RACK, deployable in a Docker container. We use containers because
they allow easy deployment of packaged applications including all required libraries and dependencies, without requiring additional effort by the user to install the RACK system.

This User Guide describes

 * the data model supported by RACK
 * how to install and verify installation of RACK-in-a-box
 * how to use the various APIs supported by RACK-in-a-Box
 * sample data included in the RACK-in-a-Box distribution for exploration and testing
 * sample queries included in the RACK-in-a-Box distribution for instructional purposes 

## The RACK Data Model

### Basic Modeling Concepts
RACK uses the entity-relationship (E-R) modeling paradigm for all data stored in the RACK system. The foundational data model is the W3C-PROV model:

![PROVmodel](https://github.com/ge-high-assurance/RACK/wiki/images/PROVbasics.png)

As shown in the figure above, the basic PROV model includes

* Entities, that are physical, digital, or other _things_. RACK can describe the _provenance_ of these things, as well as associations between things.
* Activities, that explain how entities come into existence, or how the attributes of those entities change over time. Activities include actions by individuals or computer systems, as well as processes that combine multiple actions to achieve creation or alteration of entities. Activities not only create or alter entities: they may also use entities as inputs to control or affect that creation of alteration.
* Agents, that take roles in Activities or have responsibility for those Activities. An agent may be physical (a person, for example), digital (a piece of software), an organization, or anything else that may be held accountable for an Activity.
* Derivation, that describes how one entity's existence or characteristics are due to or derived in some measure from another entity. A specialized form of derivation is when one entity is a REVISION OF another entity.
* Traceability, which is a variant of derivation that describes how an entity satisfies a need expressed by another entity. For example, a piece of software may SATISFY a requirement.

The PROV model is more expressive than we currently need to meet ARCOS needs. However, as the program progresses, we may leverage other PROV expression. We might for example use _Roles_ that describe the function that an entity played in an Activity; and _Plans_ that describe a process used to guide or control an Activity.

### RACK-specific Modeling Concepts

In RACK, we specialize the entity and relationship classes in this model to the ARCOS domain. Below, we describe these classes and the attributes available to describe each class. The current RACK ontology includes data models for
<details>

  <summary>Analysis</summary>

  _Analysis_ is an ACTIVITY, performed by an Agent, that analyzes an entity and produces a result that is an _analysis reports_ that include _analysis results_.
  
</details>

<details>

  <summary>Hazards</summary>

  A _Hazard_ is an ENTITY present in one or more _Source_ entities. Each _Hazard_ is the result of a _Hazard_identification_ ACTIVITY authored by an AGENT.

</details>

<details>

  <summary>Requirements</summary>

  A _Requirement_ is an ENTITY described as a string, _createdBy_ a _Requirement Development_ ACTIVITY by an _author_ who may _reference_ other entities (such as safety standards). Each _Requirement_ _governs_ some other ENTITY, and _satisfies_ (perhaps in part) a higher level requirement or some other ENTITY. A _Requirement_ may _mitigate_ a _Hazard_.  

</details>

* Requirements
* Review
* SACM?
* Structure and development processes for software
* System
* Testing


#### Entity Classes and Attributes

#### Relationship Classes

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

### Turnstile Data Examples for Exploration

## Turnstile Pre-defined Query Examples


