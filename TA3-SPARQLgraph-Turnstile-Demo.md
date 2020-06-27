This demo will show you how to run queries against the Turnstyle demo.

Before diving into this demo, you may want to spend some time with the [Hello World SPARQLgraph](https://github.com/ge-semtk/semtk/wiki/Hello-World-SPARQLgraph) demo to get a general sense of how SPARQLgraph interacts with a triplestore.

A quick summary of constructs and terms you'll want to understand about SPARQLgraph:
* it works on top of a semantic triplestore, in this installation we use [Apache Fuskeki Server](https://jena.apache.org/documentation/fuseki2/fuseki-main.html), but this is very likely to be replaced in later versions of RACK-in-a-Box.
* it manages queries (SELECT, INSERT, and others) through a construct called "nodegroups", which are displayed graphically on the main screen
* nodegroups can be stored in the nodegroup store, or as json files

## Turnstile TA3 Demo Overview

When you start SPARQLgraph, your screen should look like this:

![SPARQLgraph-main.png](https://github.com/ge-high-assurance/RACK/wiki/images/SPARQLgraph-main.png)

If you do not see the model in the left pane, it will appear after you load your first nodegroup.

The demo will proceed by loading "nodegroups" from the nodegroup store.  Each nodegroup can be used to generate a SELECT query.  Many nodegroups will prompt for "runtime constraints" when a SELECT query is run.  These can be used to limit the returns from the query, or they can be left blank, and the query will return a broader data set.

## Load a Nodegroup


Choose **Nodegroup->Load from store...** from the SPARQLgraph menu, and you will see a the nodegroup store dialog.

![SPARQLgraph-ngstore1.png](https://github.com/ge-high-assurance/RACK/wiki/images/SPARQLgraph-ngstore1.png)

Now load a nodegroup with these steps:
* click on any entry that starts with "TA3," starting with "TA3 Hazard Structure"
* hit the "OK" button
* you may be asked to save the connection locally.  Hit "Save" to store this connection to the RACK data in your browser for use by the load dialog discussed below
* if you are prompted with "Nodegroup is from a different SPARQL connection," choose "From file"

You will see a graphical representation of the nodegroup which can be used to run a SELECT query.  After you load "TA3 Hazard Structure" your screen will look like this:

![SPARQLgraph-hazards.png](https://github.com/ge-high-assurance/RACK/wiki/images/SPARQLgraph-hazards.png)

## Run a Query

Back on the main SPARQLgraph screen, hit "Run" and scroll down to see results.

### Runtime constraints

When you run a query with which contains runtime constraints, the first step will be a dialog that looks like this:

![SPARQLgraph-rtconstraints.png](https://github.com/ge-high-assurance/RACK/wiki/images/SPARQLgraph-rtconstraints.png)

This is allowing you to narrow the values for "hazard".  You may ignore this dialog or try it out:
* keep the default "=" to search only for information about hazards equal to a particular id
* hit the ">>" button to ask SPARQLgraph to generate a query to find all existing values.  Choose one.
* hit "Run" to continue

> NOTE: The Turnstile data set may only contain one hazard.  So this step is a demonstration only.


### Results

Tables of results returned by SELECT queries contain a row for every unique permutation of values.

Results may be saved using the link provided at the top-left of the results, or the drop down at the top-right of the results.

![SPARQLgraph-hazard-results.png](https://github.com/ge-high-assurance/RACK/wiki/images/SPARQLgraph-hazard-results.png)


### Feature preview: CONSTRUCT

You may select "construct" from the drop-down under the nodegroup canvas (instead of "select distinct") and hit "Run" again to preview an upcoming feature that returns [JSON-LD](https://json-ld.org) which is rendered by [visJs](https://https://visjs.org/)

> NOTE: this is a pre-release of the CONSTRUCT feature which will receive further testing and enhancements



## Repeat for All Queries

This process may be repeated by pulling the other TA3 queries from the nodegroup store and running them.   Descriptions of the queries is found on the [RACK Predefined Queries page](rack-predefined-queries)

