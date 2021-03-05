<!-- markdownlint-disable first-line-heading -->
<!-- markdownlint-disable line-length -->

## Introduction

**RACK-in-a-Box** (RiB) is a fully functional version of RACK, deployable in a [Docker](https://www.docker.com/) container or as a VM. We use [containers](https://en.wikipedia.org/wiki/List_of_Linux_containers) because they allow easy deployment of packaged applications including all required libraries and dependencies, without requiring additional effort by the user to install the RACK system.

This User Guide describes

* the data model supported by RACK
* how to use the various APIs supported by RiB
* sample data included in the RiB distribution for exploration and testing
* sample queries included in the RiB distribution for instructional purposes

## RACK Data Model

Explore the RACK data model [here](RACK-Data-Model).

### Properties

#### Notes

Notes have been added to properties to provide informative text. A comprehensive view of all the "notes" is available in the generated file RACK/RACK-Ontology/ontology/Data/PropInfo.csv.

#### Temporal Properties

The ontology has been expanded with temporal properties on *entities* and *activities*. These properties are optional. Entities now support a `generatedAtTime` and `invalidatedAtTime`. Activities now support `startedAtTime` and `endedAtTime`.

It is important to note that these temporal properties are not metadata. They record information about the world being modeled. These properties do not tell us when data was added or removed from the database itself.

It will depend on the particular data to understand what these properties mean and which of them will be used. If an object file is created by a compile activity it might be the case that only the object file has a `generatedAtTime` while the compile activity might have no temporal properties recorded.

Here are some examples:

1. A file might have a `generatedAtTime` to track its creation.
2. A requirement might have an `invalidatedAtTime` when a project's requirements were revised.
3. A requirement development activity might have a `startedAtTime` and `endedAtTime` spanning its lifetime.

## Using SPARQLgraph for Testing and Exploring

The first time you want to start up SPARQLgraph, check [SPARQLgraph-Startup](SPARQLgraph-Startup) for any setup and troubleshooting.

Before you begin exploring the sample data provided with RiB, you may want to review the [generic SemTK wiki](https://github.com/ge-semtk/semtk/wiki).

Once you've finished, choose one of these pages to try out RACK-in-a-box:

* [TA1 SPARQLgraph turnstile demo](TA1-SPARQLgraph-Turnstile-Demo)

* [TA3 SPARQLgraph turnstile demo](TA3-SPARQLgraph-Turnstile-Demo)

## Using RACK-in-a-Box APIs

While SPARQLgraph provides a drag-and-drop interface to experiment with data and queries, we provide an underlying REST API for programmatic interactions with RiB. REST calls in RiB are performed with SemTK, documented on the [REST cookbook page](https://github.com/ge-semtk/semtk/wiki/REST-cookbook). To try REST calls, you must first follow the instructions for the installation method of your choice:

* [PostMan](https://www.postman.com)

* [curl](https://en.wikipedia.org/wiki/CURL)

* [swagger](https://swagger.io/). A good place to start is [http://localhost:12058/swagger-ui.html](http://localhost:12058/swagger-ui.html)

To use the REST API, you must also obtain the relevant IP address to use when making REST calls.  This is the IP address you can substitute for "host" or "localhost" or the IP address that might appear in any of the documentation.

The REST cookbook contains links to python and javascript examples.

### Try out the REST API

To learn more, you may want to try out this [REST API Swagger Demo](REST-API-Swagger-Demo).

## RACK Tools

We provide some tooling to help the end user.

* [Command line interface (CLI)](RACK-CLI)
* [Automated Software Structure Ingestion and System Testing (ASSIST)](RACK-Assist-Tools)

## Example Data and Query Set

The Turnstile Example is a simple example that provides a small set of "realistic" evidence that is captured in RACK. The Turnstile Example describes a small system that you may see at a security gate. This example is created as a living system and as such is expected to change and evolve with the development of the RACK tool suite. The data for this example comes pre-loaded into the RACK Server, this allows users to start exploring data and queries immediately without having to provide data. Additionally, CSV files for the Turnstile Example as well as ingestion templates are included as part of the RACK-in-a-box to allows users to start exploring data import into RACK.

View details of the Turnstile example [here](Turnstile-Example).

We have created an accompanying set of queries specific to the Turnstile example, to show how queries can be formulated. View these sample queries [here](RACK-Predefined-Queries).
