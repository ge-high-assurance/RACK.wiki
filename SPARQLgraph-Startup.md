Depending upon your installation method, the SPARQLgraph application may initialize slightly differently.  The goal of this page is to troubleshoot so that you can bring up `localhost/sparqlGraph/main-oss/sparqlGraph.html` in the browser, and see a screen that looks like this:

![SPARQLgraph-main.png](images/SPARQLgraph-main.png)


### What you might see instead

If you see the **demoConn** has been loaded and the model on the left contains **hardware** and **testconfig** then the default SPARQLgraph demo has been loaded.  You may want to explore the [SemTK wiki](https://github.com/ge-semtk/semtk/wiki/) to learn more, or continue with the instruction below.

If you see **no connection** has been loaded and there is **no model** shown on the left, then no connection is loaded.  Continue with the instructions below.

### Loading the connection

```
The SPARQLgraph web app uses your browser's cookies to store connections to triplestores.
After you set up a connection and save it, the last used connection will always reload.
If you perform an operation that resets or clears cookies, the connection at start-up may be empty again.
```

To load the default RACK connection, pull **nodegroup->load from store...** menu pick.  You will see this dialog:

![SPARQLgraph-main.png](images/SPARQLgraph-ngstore1.png)

Choose the first TA1 row and hit **OK**.    You will see this dialog:

![SPARQLgraph-conn-not-saved-dialog.png](images/SPARQLgraph-conn-not-saved-dialog.png)

Hit **Save**.

You may want to hit the **Clear** button near the top right of your screen to remove the nodegroup.

You are now at the default starting screen shown at the top of this page, and ready to run through demos.


