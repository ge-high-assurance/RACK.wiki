## Getting Started with the demo

To get started with swagger:
* launch a web browser outside of your RACK-in-a-Box VM or docker image
* check the instructions with your installation instructions to find out how to get the correct IP address

> In all the examples below, **"localhost"** must be replaced with **your IP address**

To summarize the information found in the [REST cookbook page](https://github.com/ge-semtk/semtk/wiki/REST-cookbook), a call sequence for a SELECT query looks like this:
* **dispatch** a query, and recieve a jobId
* **wait** for the jobId to complete, pinging at a frequency that works in your environment
* **retrieve results or message** once your job hits 100% complete

The **retrieve results** step is different depending on what type of original request was issued.  Examples of results include:
* a **table** of SELECT results
* a **status message** for a failed SELECT query
* **JSON** CONSTRUCT query results
* a **status message** for a successful ingestion
* a **table** of ingestion errors

## A SELECT Query

Remembering to substitute localhost for the appropriate IP, try `http://localhost:12058/swagger-ui.html` to access the **nodegroup execution service**.  This service is responsible for executing queries using nodegroups already stored in the **nodegroup store**.  Queries are accessed by id, and different endpoints execute different types of queries.

After you reach the page and expand **node-group-execution-rest-controller**, your screen will look like this:


