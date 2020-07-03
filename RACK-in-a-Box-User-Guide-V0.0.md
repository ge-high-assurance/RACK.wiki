# RACK-in-a-Box User Guide

## Introduction

**RACK-in-a-Box** (RiB) is a fully functional version of RACK, deployable in a [Docker](https://www.docker.com/) container or as a VM. We use [containers](https://en.wikipedia.org/wiki/List_of_Linux_containers) because they allow easy deployment of packaged applications including all required libraries and dependencies, without requiring additional effort by the user to install the RACK system.

This User Guide describes

* how to install and verify installation of RiB
* the data model supported by RACK
* how to use the various APIs supported by RiB
* sample data included in the RiB distribution for exploration and testing
* sample queries included in the RiB distribution for instructional purposes

## Installing RiB on Your System

RiB runs on Windows, Linux, and MacOS host platforms. We know of no significant resource requirements or version contraints (assuming that your host platform is reasonably current).

Note that there are significant differences between using a Docker container and a VM. Docker containers are faster to transfer and easy to execute, but they do not conveniently allow for session state to easily be retained from one use to the next. In contrast, VM images tend to be very large and somewhat more complex to bring up, but they _do_ allow for saving state and resuming with no lost context. We provide both options. See the section on _How to Save your changes in Docker_ [here](README-docker) for instructions on how to save state if you choose our Docker distribution.

See [instructions](README-VM) for installing RACK-in-a-Box as a virtual machine.

See [instructions](README-docker) for installing RACK-in-a-Box as a Docker container.

## RACK Data Model

Explore the RACK data model [here](RACK-data-model).

## Using SPARQLgraph for Testing and Exploring

<!-- Your first option for exploring RACK-in-a-Box and testing inputs and outputs may be the SPARQLgraph application described in the [installation instructions](#Installing-RACK-in-a-box-on-your-system). -->

<!-- SPARQLgraph is part of the [SemTK opensource project](https://github.com/ge-semtk/semtk) and has its own [Hello world wiki page](https://github.com/ge-semtk/semtk/wiki/Hello-World-SPARQLgraph).  It is a thin web client which can be used to perform many of the REST API operations available in RACK-in-a-Box.   Most will find it useful to start with this application to test queries and input files, then move to use the REST API to integrate applications later.  Therefore, this documentation will start with walk-throughs using SPARQLgraph, and address the use of the REST API later. -->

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

To learn more, you may want to try out this [REST API Swagger Demo](rest-api-swagger-demo).

## Example Data and Query Set

The Turnstile Example is a simple example that provides a small set of "realistic" evidence that is captured in RACK. The Turnstile Example describes a small system that you may see at a security gate. This example is created as a living system and as such is expected to change and evolve with the development of the RACK tool suite. The data for this example comes pre-loaded into the RACK Server, this allows users to start exploring data and queries immediately without having to provide data. Additionally, CSV files for the Turnstile Example as well as ingestion templates are included as part of the RACK-in-a-box to allows users to start exploring data import into RACK.

View details of the Turnstile example [here](Turnstile-Example).

We have created an accompanying set of queries specific to the Turnstile example, to show how queries can be formulated. View these sample queries [here](RACK-Predefined-Queries).
