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

### Launch a SELECT Query

Remembering to substitute localhost for the appropriate IP, try `http://localhost:12058/swagger-ui.html` to access the **nodegroup execution service**.  This service is responsible for executing queries using nodegroups already stored in the **nodegroup store**.  Queries are accessed by id, and different endpoints execute different types of queries.

After you reach the page and expand **node-group-execution-rest-controller**, your screen will look like this:

![swagger-12058-main.png](https://github.com/ge-high-assurance/RACK/wiki/images/swagger-12058-main.png)

Scroll down to find **/nodeGroupExecution/dispatchSelectById** and hit the **try it out** button.

You should see a screen like this:

![swagger-dispatch-select-1.png](https://github.com/ge-high-assurance/RACK/wiki/images/swagger-dispatch-select-1.png)

Paste the following code into the **requestBody** field:

```
{
  "nodeGroupId": "TA3 Hazard structure",
  "runtimeConstraints": "[{\"SparqlID\":\"?hazard\",\"Operator\":\"MATCHES\",\"Operands\":[\"H-1.2\"]}]",
  "sparqlConnection": "NODEGROUP_DEFAULT"
}
```

and hit "Execute".  Scroll down to find a **responseBody** that looks like this:

```
{
  "message": "operations succeeded.",
  "status": "success",
  "simpleresults": {
    "JobId": "req_1edd26ec-04f2-4393-b1a2-4cb5a01b2ed0"
  }
}
```

This response indicates that:
* the job launch succeeded
* there is a JobId

Copy your JobId (which will be different than the one shown "req_1edd26ec-04f2-4393-b1a2-4cb5a01b2ed0").








