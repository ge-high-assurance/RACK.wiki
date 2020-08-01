# RACK-in-a-Box User Guide v1.0

This release includes features that are broadly categorized into the following categories: extensions to the base ontology; incorporation of standards; and automation scripts. Please also reference [User Guide v0.0](RACK-in-a-Box-User-Guide-v0.0) for a comprehensive view of all RACK features.

## For "Base Ontology"

* [Addition of temporal properties](Temporal-properties)
* [Addition of functions, classes, and other elements of software structure](Software-Structure)
* [Addition of property notes](Property-Notes)
* [Addition of Document and Process](RACK-data-model)

## Standards

* We have incorporated the following standards: ARP-4754A, DO-178C, DO-330, MIL-STD-881D. Some of the details for these documents can be found in [RACK Preloaded Documents](RACK-Preloaded-Documents).
* Pre-loaded queries on this data are described in [RACK-Predefined-Queries](RACK-Predefined-Queries).

## SemTK

* Tooltips in SparqlGraph
* Support for querying on sub-properties

These are documented on the [SemTK wiki](https://github.com/ge-semtk/semtk/wiki#semtk-semantics-toolkit)

## Data Ingestion

* [data/nodegroup ingestion script](Command-line-script-rack.py)

Note that the rack script is not included in the RACK box.  It is
undergoing rapid development and can be found in the GitHub RACK
repository
[here](https://github.com/ge-high-assurance/RACK/tree/master/RACK-Ontology/cli).
