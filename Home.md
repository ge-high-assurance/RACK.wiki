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
release schedule and planned features [here](Release-Schedule-and-Features).

## Installation Instructions
RACK can run as either a [Virtual Machine](Install-a-Virtual-RACK-Box) or as a [Docker container](Install-a-Docker-RACK-Box).

## RACK User's Guide

The RACK User's Guide includes (we hope) all you need to know to
prepare for, obtain, install, run, and use our RACK-in-a-Box software
appliance (RiB).  Versions of the guide corresponding to releases will
be named appropriately and available here:

- [RACK-in-a-Box User's Guide for ARCOS Performers](RACK-in-a-Box-User-Guide-v1.0) - for release v1.0

Release v1.0 of our RACK box extends the RACK v0.0 data model with temporal properties, classes of documents, functions and classes. It also includes the addition of a number of standards:

- ARP-4754A
- DO-178C
- DO-330
- MIL-STD-881D

## RACK Cookbook

As with any data model, the RACK data model can be used in many ways. Because data providers might choose
to use the RACK data model to store data under one set of assumptions, while data consumers might choose to
query and interpret data under another set of assumptions, it's important to make sure that the RACK data
model is used consistently. To that end, we will offer a usage guide, the RACK Cookbook, that recommends
usage for common situations that we expect may appear in ARCOS.

The RACK Cookbook is still under development at this time.