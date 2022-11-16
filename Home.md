<!-- markdownlint-disable line-length -->

# Welcome to the RACK Project

Our ARCOS TA2 team welcomes you to our RACK project.  **RACK** is a
database providing a structured semantic data model tuned to the
domain of the [DARPA
ARCOS](https://www.darpa.mil/program/automated-rapid-certification-of-software)
program. It contains a data ingestion interface for use by ARCOS TA1
performers, a query interface for use by ARCOS TA3 performers, and a
data model browsing interface for use by all ARCOS
performers. Additionally, we offer a suite of tools for data curation
and assurance interpretation.  While RACK aims to support the needs of
ARCOS performers, we emphasize that it is research-grade software with
an evolving data model.  See our release schedule
[here](01-Release-Schedule).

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
