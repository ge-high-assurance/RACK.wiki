<!-- markdownlint-disable line-length -->

# Welcome to the RACK Project

Our ARCOS TA2 team welcomes you to our RACK project.  **RACK** is a
research-grade database providing a structured semantic data model
tuned to the domain of the [DARPA
ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software)
program. RACK provides a data ingestion interface for use by ARCOS
TA1 performers, a query interface for use by ARCOS TA3 performers, and
a data model browsing interface for use by all ARCOS performers.
While RACK aims to support the needs of ARCOS performers, we emphasize
that RACK is research-grade software with a preliminary data model. See our
release schedule [here](Release-Schedule).

## Installation Instructions

**RACK-in-a-Box** (RiB) is a fully functional version of RACK, deployable in a [Docker](https://www.docker.com/) container or as a [virtual machine](https://www.virtualbox.org/). We use [containers](https://en.wikipedia.org/wiki/List_of_Linux_containers) because they allow easy deployment of packaged applications including all required libraries and dependencies, without requiring additional effort by the user to install RACK.

RiB runs on Windows, Linux, and MacOS host platforms. We know of no significant resource requirements or version constraints (assuming that your host platform is reasonably current).

* [Instructions](Install-a-Virtual-RACK-Box) for installing RiB as a virtual machine (VM)
* [Instructions](Install-a-Docker-RACK-Box) for installing RiB as a Docker container

Note that there are significant differences between using a Docker container and a VM. Docker containers are faster to transfer and easy to execute, but they do not conveniently allow for session state to easily be retained from one use to the next. In contrast, VM images tend to be very large and somewhat more complex to bring up, but they _do_ allow for saving state and resuming with no lost context. We provide both options. See the section on _How to save your changes in Docker_ [here](Install-a-Docker-RACK-Box#tutorial-how-to-save-changes-to-your-docker-rack-box) for instructions on how to save state if you choose our Docker distribution.

## APIs and Tools
We provide the following interfaces for interacting with RACK. We also provide some tooling to help the end user. 
* [CLI](RACK-CLI): Command-line interface can initialize RiB, import data into RiB from CSV files, and export data from RiB to CSV files. Other useful features are also available. CLI should meet most high-level needs for interacting with the RACK system.
* [ASSIST](RACK-Assist-Tools)
* [ASSIST bin tools](RACK-Assist-Bin-Tools)
* [SPARQLgraph](SPARQLgraph-Startup): we consider SPARQLgraph as the semantic expert's view, but may also be useful for the end-user to explore the imported instance data.
* [REST API Swagger](REST-API-Swagger-Demo): REST calls are available if none of the other interfaces meet your needs. Swagger is one of the many ways a REST API can be explored.

## Example Data and Query Set

The [Turnstile](Turnstile-Example) is a simple example that provides a small set of "realistic" evidence that is captured in RACK. The Turnstile Example describes a small system that you may see at a security gate. This example is created as a living system and as such is expected to change and evolve with the development of the RACK tool suite. The data for this example is part of the RACK repo--data includes CSV files, ingestion templates, and ontology extensions. RACK comes preloaded with [sample query set](RACK-Predefined-Queries). This allows users to start exploring RACK and exercise queries immediately without having to provide their own data.

Users may wish to familiarize themselves with RACK via SPARQLgraph. Review the [generic SemTK wiki](https://github.com/ge-semtk/semtk/wiki). Then, follow these instructions to [ingest Turnstile data](TA1-SPARQLgraph-Turnstile-Demo) and [query Turnstile data](TA3-SPARQLgraph-Turnstile-Demo).

## Behind the Scenes
RACK is built on a data model with a [core ontology](RACK-Data-Model). The data model includes a way to capture the software structure(Software-Structure) of a system. There is also a [MODEL](Using-MODEL) class that can be used on performer-specific ontology overlays. We also considered data ingestion order independence(Data-ingestion-order-independence). 

The core RACK ontology is subject to change. We provide the following [changelog](RACK-v5.0-Ontology-Changelog) to assist with forward compatibility.

## Open Questions
* [Multiple Source Data Resolution](Multiple-Source-Data-Resolution)
* [Open Ontology Questions](Open-Ontology-Questions)

## RACK User's Guide

The RACK User's Guide includes (we hope) all you need to know to
prepare for, obtain, install, run, and use our RACK-in-a-Box software
appliance (RiB).  Versions of the guide corresponding to the latest release will
be named appropriately and available here:

- [RACK-in-a-Box User's Guide for ARCOS Performers](RACK-in-a-Box-User-Guide)

As with any data model, the RACK data model can be used in many ways. Because data providers might choose
to use the RACK data model to store data under one set of assumptions, while data consumers might choose to
query and interpret data under another set of assumptions, it's important to make sure that the RACK data
model is used consistently. To that end, we will offer the [RACK Cookbook](RACK-Cookbook) that recommends
usage for common situations that we expect may appear in ARCOS.
