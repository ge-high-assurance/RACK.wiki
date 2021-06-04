<!-- markdownlint-disable first-line-heading -->
<!-- markdownlint-disable line-length -->

This demo will show you how to

* set up a connection using the RACK model graph and your own data graph
* load the Turnstile example data into your own graph
* run a query

Before diving into this demo, you may want to spend some time with the [Hello World SPARQLgraph](https://github.com/ge-semtk/semtk/wiki/Hello-World-SPARQLgraph) demo to get a general sense of how SPARQLgraph interacts with a triplestore.

A quick summary of constructs and terms you'll want to understand about SPARQLgraph:

* it works on top of a semantic triplestore, in this installation we use [Apache Fuskeki Server](https://jena.apache.org/documentation/fuseki2/fuseki-main.html), but this is very likely to be replaced in later versions of RACK-in-a-Box.
* it manages "connections" to the triplestore, which include at least one graph that holds the ontology model and one that holds data
* it manages queries (SELECT, INSERT, and others) through a construct called "nodegroups", which are displayed graphically on the main screen
* nodegroups can be stored in the nodegroup store, or as json files

## View the Turnstile Demo

If you have a RACK-in-a-box setup, you should be able to reach
SPARQLgraph by visiting <http://localhost/sparqlGraph> (you may have
to replace localhost with your RACK Box's IP address if it is
different than localhost).

If you encounter issues, select the menu `Help > Check services...` to
check that all services are reached.  If not, check that the IP
addresses are correct.  You may need to restart the Docker/VM if those
IP addresses are incorrect.

When you start SPARQLgraph, your screen should look like this:

![SPARQLgraph-main.png](images/SPARQLgraph-main.png)

If you do not see the model in the left pane, or simply want to try a query before you get started, follow these steps:

* choose **Nodegroup->Load from store...** from the menu
* click on any entry that starts with "ingest"
* hit the "OK" button
* you may be asked to save the connection locally.  Hit "Save" to store this connection to the RACK data in your browser for use by the load dialog discussed below.
* when back on the main SPARQLgraph screen, hit "Run" and scroll down to see results

## Set up a Temporary Graph Connection

The first step to reloading data is to set up a separate data graph.  This will be a namespace where you can load a separate copy of the data.  Later, you can use this technique to load different data to your own graph.

Choose **File->Load** from the menu, and you will see a dialog that looks like this:

![SPARQLgraph-conn-load1.png](images/SPARQLgraph-conn-load1.png)

> NOTE: If you do not see any connection in the left panel, please hit "cancel" and follow the instructions above for "If you do not see the model.."  Then try again.

This dialog shows your named connections in the left panel, with fields at the right for configuring and building new connections.  The most important features of a connection are the graph names and SPARQL endpoint(s) that specify where your ontology model and data are loaded.

These steps will create a new connection that shares the RACK ontology model, but has a clean data graph:

* on the left pane, hit "copy"
* enter a name like "RACK test data"
* click the "1" next to "data" about halfway down the right pane.  This will show the connection to your data.
* change the "Graph:" entry for this data connection to `http://my/data`
* hit "Submit"

You have successfully set up a new connection that will not interfere with the preloaded Turnstile data.

## Load data

Data can be loaded into RACK using the [CLI](https://github.com/ge-high-assurance/RACK/tree/master/cli) or SPARALgraph. This tutorial will walk you through the latter.

Get ready to load data by locating this folder in git using a tool (e.g. Windows Explorer) that will allow you to drag and drop files into your SPARQLgraph web browser launched in RACK-in-a-Box: [RACK-Ontology/models/Turnstile-Ontology/99-Utils/Data](https://github.com/ge-high-assurance/RACK/tree/master/Turnstile-Ontology/99-Utils/Data)

> NOTE: the link above is a sample.  You'll need to clone to your file system (check the branch!) and open that folder on your machine.

### Load a CSV using a nodegroup

In SPARQLgraph:

* make sure your test connection "RACK" is shown at the top of the Query screen
* choose **Nodegroup->Load from store...** from the menu
* pick the first Ingest nodegroup

Your dialog will look like this:

![SPARQLgraph-ngstore2.png](images/SPARQLgraph-ngstore2.png)

Hit "OK" and you will see another dialog.

![SPARQLgraph-newconn-dialog.png](images/SPARQLgraph-newconn-dialog.png)

Choose **Keep Current**

> NOTE: Nodegroups in the store also contain default connection information.   Since you want to operate on your new connection, you will always want to "Keep the current connection" and not load the connection stored with the nodegroup.
>
> Until you get used to this, it is good to verify that "RACK" is still shown at the top of the Query screen. If it is not, then repeat the Connection->Load procedure above to reload your test connection, and repeat this pull from the nodegroup store.

Now switch to the Import tab in SPARQLgraph, and you'll see a screen like this:

![SPARQLgraph-importtab1.png](images/SPARQLgraph-importtab1.png)

Using your local operating system tools and the Data folder located using the instructions above, drag DataAndControlCouple.csv to the dropzone marked "Drop CSV file" and hit "Import".

### Repeat for different data types

In a final implementation of RACK, different processes and organizations will ingest a small subset of the total data.  Many will use the standard ingestion template and some will have custom templates to match their file formats.  In this example, we simulate many types of data from different sources, and each is ingested separately.

To load the entire Turnstile example, locate each csv in the data directory and each ingest nodegroup in the store:

* nodegroup: "Ingest-DataAndControlCouple" and csv: DataAndControlCouple.csv
* nodegroup: "Ingest-DataDictionary" and csv: DataDictionary.csv
* repeat using the csv filename indicated in the nodegroup name

For each pair, repeat the steps above:

* make sure "RACK" connection is being used
* load the nodegroup from the store, hitting "Keep current" connection
* go the import tab
* drag the CSV
* hit import

When you have completed the load, you may wish to try the [TA3 SPARQLgraph Turnstile Demo](TA3-SPARQLgraph-Turnstile-Demo) to query data.

### Script loads

The steps described above are meant as a demo.  In actual implementations of RACK loads can be scripted using our [Command Line Interface (CLI)](RACK-CLI). An example load script is [Load-TurnstileData.sh](https://github.com/ge-high-assurance/RACK/blob/master/Turnstile-Ontology/99-Utils/Load-TurnstileData.sh) available from the repository .

RACK loads can also be scripted with Python, JavaScript, or Java as described in the [SemTK REST cookbook](https://github.com/ge-semtk/semtk/wiki/REST-API) or by using standalone jars and a scripting language such as bash or bat using the jars described in [SemTK standalone executables](https://github.com/ge-semtk/semtk/wiki/Standalone-Executables).

Large CSV files may overload a web browser, necessitating the use of the scripts and jars.

### Errors

If you attempt to load bad data, you will receive an error table and no ingestion will occur.  The table will show each row that failed ingestion and give at least one specific error message for a cell that failed.

The most common types of errors are:

* type parsing errors - a value can not be parsed to the indicated type, such as integer or date
* URILookup errors - attempting to link to a value that does not exist (e.g. while ingesting a test, referencing a requirement that has not been loaded)
