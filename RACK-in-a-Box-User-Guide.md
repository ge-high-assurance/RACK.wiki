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
RACK uses the entity-relationship (E-R) modeling paradigm for all data stored in the RACK system. The foundational data model is the W3C-PROV model

![PROVmodel](https://github.com/ge-high-assurance/RACK/wiki/images/PROVbasics.png)

### Entity Classes and Attributes

### Relationship Classes

### Where to Browse the Data Model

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


