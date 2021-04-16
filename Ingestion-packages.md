# Introduction
First step for creating ingestion packages are to understand what ingestion packages are.  An ingestion package is simply a zip file that includes RACK data that can be loaded into a RACK-in-a-box instance.  A good, well-formed ingestion package should have no dependencies outside the base RACK Ontology and should include a RACK-CLI ingestion script.  When properly created all that should be required to load a ingestion package into RACK is to simply unzip the file and run the load script via the RACK CLI.

Example Zip File Contents:
```
Example.zip
  ├─InstanceData
  |  ├─NewOnt1.csv
  |  ├─REQUIREMENT1.csv
  |  ├─NewOnt2.csv
  |  ├─REQUIREMENT2.csv
  │  └─import.yaml
  ├─nodegroups
  |  ├─IngestNewOnt.json
  │  └─store_data.csv
  ├─OwlModels
  |  ├─NewOnt.owl
  │  └─import.yaml
  └─Load-IngestionExample.sh
```

# Anatomy of a Ingestion Package
An Ingestion Pack will typically consist of the following:
1. An Ingestion Script
1. Ontology Updates (Optional)
1. Additional Nodegroups (Optional)
1. Instance Data



## Ingestion Script
The ingestion script for a ingestion package is a simple sh script that is used invoke the RACK CLI to ingest any Ontology, Nodegroups, or Instance Data into RACK.  Typically it is best to first ingest any Ontology updates, followed by any Nodegroups and lastly the Instance Data. 

Example.zip/Load-IngestionExample.sh contents:
```
#!/bin/sh
# Copyright (c) 2020, General Electric Company and Galois, Inc.
set -eu
BASEDIR=$(dirname "$0")
echo "$BASEDIR"
if ! command -v rack > /dev/null
then
	cat <<-END
		ERROR: rack cli tool not found in PATH
		
		Installation instructions are available at
		https://github.com/ge-high-assurance/RACK/wiki/RACK-CLI#install-dependencies
		or locally in README.md
		
		If you've already installed RACK CLI, please activate your virtual environment
		
		macOS/Linux: source venv/bin/activate
		Windows:     venv\\Scripts\\activate.bat
		PowerShell:  venv\\Scripts\\Activate.ps1
	END
	exit 1
fi

rack model import $BASEDIR/OwlModels/import.yaml

rack nodegroups import $BASEDIR/nodegroups

rack data import $BASEDIR/InstanceData/import.yaml
```

Those familiar with shell scripting will likely need no explanation but for others a short description is as follows:
1. Find the folder that this script is located in and store this as a variable BASEDIR
1. Check to see if the RACK CLI is available, if not print and message about activating the CLI and quit the script.
1. Use RACK CLI to load ontology specified by a import.yaml file located in the OwlModels subdirectory of the BASEDIR
1. Use RACK CLI to load nodegroups specified by a stor_data.csv file located in the nodegroups subdirectory of the BASEDIR
1. Use RACK CLI to load instance data specified by a import.yaml file located in the InstanceData subdirectory of the BASEDIR

This order of loading to the RACK is typically important, the loading of Instance Data, maybe dependent on the Additional Nodegroups, and those nodegroups may be dependent on the Ontology Updates. While this may not always be the case it is best use this ingestion order to mitigate any risk of unknown dependencies.

Additionally multiple lines for each RACK CLI step could be included, if multiple lines are used care should be taken on the ingestion of Instance Data to ensure that a correct load order for the multiple lines.  Typically data should be ingested from a higher level to lower level order (i.e. System Requirements are ingested before Software Requirements, Software Requirements are ingested before Source or Testing Data).

## Ontology Updates
Ontology Updates are provided in owl formats, generation of the owl files is outside the scope of this readme, but typically the owl files are created through the use of another tool such as SADL. One or more Owl Model can be housed in the directory and the import.yaml is used to define what is to be loaded into RACK at ingestion time.

Example.zip/OwlModels/import.yaml contents:
```
# This file is intended to be used using the rack.py script found
# in RACK-Ontology/scripts/
#
# Script documentation is available in RACK-Ontology/scripts/README.md
files:
- NewOnt.owl
```
This is simply says that the single owl file is being loaded into RACK.

## Additional Nodegroups
Additional Nodegroups are provided in owl formats, again the generation of the json files is not covered by this README, but typically the json files are created by using SemTK. One or more Nodegroups can be present in the directory and the store_data.csv is used to define what nodegroups are to be uploaded to RACK, as well as the description data that is to be included in the Nodegroup store.

Example.zip/nodegroups/store_data.csv contents:
```
ID,comments,creator,jsonFile
IngestNewOnt,Nodegroup for ingesting NewOnt class from the Ingestion Package Example,Example,IngestNewOnt.json
```

## Instance Data
Instance Data is the final part of an ingestion package and is likely to consist of the bulk of the data being loaded into RACK. Normally Instance Data will be in the form of CSV files. The examples in this readme are using the files generated by the Scraping Tool Kit, however any source of CSV can be used, it just must be understood that the load order may be important and if it care should be taken with the import.yaml file to load the data in the correct order.

Example.zip/InstanceData/import.yaml contents:
```
data-graph: "http://rack001/data"
ingestion-steps:
#Phase1: Identifiers Only
- {nodegroup: "IngestNewOnt", csv: "NewOnt1.csv"}
- {nodegroup: "ingest_REQUIREMENT", csv: "REQUIREMENT1.csv"}

#Phase2: All Evidence
- {nodegroup: "IngestNewOnt", csv: "NewOnt2.csv"}
- {nodegroup: "ingest_REQUIREMENT", csv: "REQUIREMENT2.csv"}
```

More details on this format are available with the documentation of the RACK CLI, but the short explanation of this file:

`data-graph: "http://rack001/data"` -> Load this data into the specified graph 

`ingestion-steps:` -> Load the data in the following  

`- {nodegroup: "IngestNewOnt", csv: "NewOnt1.csv"}` -> Load NewOnt1.csv using the Nodegroup with an ID of IngestNewOnt 

`- {nodegroup: "ingest_REQUIREMENT", csv: "REQUIREMENT1.csv"}` -> Load REQUIREMENT1.csv using the Nodegroup with an ID of ingest_REQUIREMENT 

`- {nodegroup: "IngestNewOnt", csv: "NewOnt2.csv"}` -> Load NewOnt2.csv using the Nodegroup with an ID of IngestNewOnt 

`- {nodegroup: "ingest_REQUIREMENT", csv: "REQUIREMENT2.csv"}` -> Load REQUIREMENT2.csv using the Nodegroup with an ID of ingest_REQUIREMENT 

A couple of items are worth noting:

Paths of CSV support defining relative paths from the yaml file location, although best practice would be to create a separate ingestion step in the ingestion script if another file location is needed.

NewOnt and IngestNewOnt are using Ontology and Nodesgroups that are added by this ingestion package, if those steps are not preformed prior to loading the instance data an error will occur.

This ingestion uses a two phase ingestion, first all the identifiers are loaded, once all instances have been created for specified identifiers the second phase of ingestion will then load all the other relationship and property data. This two phase ingestion is done to minimize the order dependencies. If this two phase ingestion approach is not used a situation where ENTITY objects that shadow the true intended objects can occur. As an example if you where adding two REQUIREMENT, Sw-R-1 and Sys-R-1, and Sw-R-1 "satisfies" Sys-R-1, the a CDR that describes this could look like:

REQUIREMENT2.csv:
```
identifier, satisfies_identifier
Sw-R-1,Sys-R-1
Sys-R-1,
```

if this is loaded into RACK using can actually result in three different results:
- An error of a failed lookup, when the lookup of statisfies_identifier is an "error if missing".
- The expected two REQUIREMENTS being create, when statisfies_identifier is an "create if missing" and is the satisfies node is typed as a REQUIREMENT.
- three items being create in RACK, two REQUIREMENTS (Sw-R-1 and Sys-R-1) as well as a ENTITY (Sys-R-1), when statisfies_identifier is an "create if missing" and the satisfies node is typed as a ENTITY.

This is because when the lookup for Sys-R-1 is performed for the ingestion of Sw-R-1, it does not exist yet since it is created by the next row. As a result one of the three outcomes occurs depending on how the nodegroup is constructed. By doing a two phase ingestion all the items are first created with CSV that is simply the Identifiers (REQUIREMENT1.csv):

```
identifier
Sw-R-1
Sys-R-1
```

Then the REQUIREMENT2.csv will be ingested correctly regardless of how the nodegroup is constructed as the lookup of Sys-R-1 while ingesting Sw-R-1 will find the intended REQUIREMENT since that was created as part of ingesting REQUIREMENT1.csv.

