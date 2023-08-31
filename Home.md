<!-- markdownlint-disable line-length -->

# Welcome to the RACK Project

**R**apid **A**ssurance **C**uration **K**it
is a semantic triplestore backed by an ontology. The ontology (or what we also call the data model) is tailored for curating evidence from certification artifacts of software systems. Evidence to show that a software package is fit-for-purpose can come from multiple subsystem providers, each generating data using different tools, in different formats, captured in different levels of granularity. As a curation platform, RACK uses its data model to normalize and organize the data. It also verifies that the ingested data is compliant with constraints specified by the data model, such as data types and cardinalities. RACK also takes as input the provenance of the data, as well as its relationship to the structure of the relevant system. Specifically, RACK provides a data ingestion interface for use by data providers whose primary focus is to generate evidence from which assurance arguments can be crafted. RACK also provides a query interface for use by data consumers whose primary focus is the construction of compelling assurance arguments. RACK queries allow users to find evidence related to diverse parts of the target system, understand where that evidence came from, and what the evidence infers about that system. 

<img src="https://github.com/ge-high-assurance/RACK/wiki/images/RACK_cartoon.jpg" alt="RACK Overview Diagram" width="300" align="middle">

RACK is a vendor agnostic data curation system. Requirements can be maintained in a third-party tool such as DOORS; source code in Git; models in Cameo Teamwork Cloud; and build processes in Jenkins. RACK pulls evidential data from all these sources into a knowledge graph from which it can be queried and the returned results can be used to show whether a system meets its goals of safe and secure operation.

This curation platform is developed under the [DARPA ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software)
program. There are multiple technical areas (TAs) on the research program. The performer teams that generate evidence are known as TA1s and those that use the evidence to assemble assurance cases are known as TA3s. The performer team that provides the use case for ARCOS is known as TA4. The [RACK Project Team](https://github.com/orgs/ge-high-assurance/teams/rack) and the curation effort is known as TA2. RACK is used by all performer teams on ARCOS.

See our release schedule [here](01-Release-Schedule).

# Installation Instructions

**RACK-in-a-Box** (RiB) is a fully functional version of RACK which
can be run using a Linux
[container](https://en.wikipedia.org/wiki/OS-level_virtualization)
with Docker or a [virtual
machine](https://en.wikipedia.org/wiki/Virtual_machine) with
VirtualBox.  Most RACK users run RiB using a Linux container because
they already have Docker installed on their machine but not VirtualBox
which would require additional effort by the user to install
VirtualBox and run RiB using a virtual machine.

RiB runs on Windows, Linux, and MacOS host platforms. We know of no
significant resource requirements or version constraints (assuming
that your host platform is reasonably current).

* [Instructions](02-Run-a-RACK-Box-container) for running RiB using a
  Linux container
* [Instructions](03-Run-a-RACK-Box-VM) for installing RiB using a
  virtual machine

Note that there are some differences between using a Linux container
and a virtual machine.  Linux container images are faster to transfer
and easy to start, but they do not persist RiB state across restarts.
In contrast, virtual machine images tend to be very large and somewhat
more complex to bring up, but they _do_ persist RiB state across
restarts with no lost context.  We provide both options.  See the
section on _How to save your changes to your RACK box container_
[here](02-Run-a-RACK-Box-container#tutorial-how-to-save-changes-to-your-rack-box-container)
for instructions on how to save RiB state across restarts if you
choose our Linux container image.

# Getting Started

You can get started with RACK by following the steps on the [Getting
Started](04-Getting-Started) page which walks you through how to load
and query data using a simple example that provides a small set of
"realistic" evidence. The [Turnstile](Turnstile-Example) describes a
small system that you may see at a security gate. This example is
created as a living system and as such is expected to change and
evolve with the development of the RACK tool suite. The data is part
of the RACK repo and includes CSV files, ingestion templates, and
ontology overlays.

Users may also wish to familiarize themselves with RACK's graphical
interface called SPARQLgraph. Review the [generic SemTK
wiki](https://github.com/ge-semtk/semtk/wiki).

# APIs and Tools

We provide the following interfaces to RACK. We also provide some
tooling to help the end user.

* [CLI](RACK-CLI): Command-line interface can initialize RiB, import
  data into RiB from CSV files, and export data from RiB to CSV
  files. Other useful features are also available. CLI should meet
  most high-level needs for interacting with the RACK system.
* [ASSIST](RACK-Assist-Tools)
* [ASSIST bin tools](RACK-Assist-Bin-Tools)
* [REST API Swagger](REST-API-Swagger-Demo): REST calls are available
  if none of the other interfaces meet your needs. Swagger is one of
  the many ways a REST API can be explored.
* [RITE](https://github.com/ge-high-assurance/RITE/wiki): An Eclipse-based IDE that connects to RACK's triplestore, allows for easy ingestion, integrates with SADL for data model development, and more.
* RACK UI page (http://localhost:8050/): Loads an ingestion package with one click 

# Preparing your own data

Here are some useful topics to help users prepare their own data.

* Create an [ingestion package](05-Preparing-Your-Own-Data) that can
  be shared for others to load into RiB.
  * _**Note**: at present, the recommended order of operation is to
    first clear existing data in RACK, then ingest an entire set of
    instance data. This is reflected in the instructions on how to
    create an ingestion package. In the future, we will support the
    ability to update and "fit" new data into RACK._
* Several methods to [verify the data in RACK](Data-Verification)

## The nature of time in RACK

RACK represents instances of things that _have happened_, rather than
things that might happen or the ways in which things happen in
general. That's why activities or entities in RACK typically contain
_timestamps_: they say when things happened or were created (or
deleted), for example. When you create data to ingest into RACK, or
when you query RACK data to construct an assurance case, remember that
it's all about the past.

# Data Model

RACK is built on a data model with a [core
ontology](RACK-Data-Model). The data model includes a way to capture
the [software structure](Software-Structure) of a system. There is
also a [MODEL](Using-MODEL) class that can be used on
performer-specific ontology overlays.

The core RACK ontology is subject to change. We provide the following
[changelog](RACK-core-ontology-detailed-changelogs) to assist with
forward compatibility.

# Open Questions

* [Multiple Source Data Resolution](Multiple-Source-Data-Resolution)
* [Open Ontology Questions](Open-Ontology-Questions)
