<!-- markdownlint-disable first-line-heading -->
<!-- markdownlint-disable line-length -->

# Start SPARQLgraph

***

**Important:** If you have used previous versions of RACK, it is important to clear your browsers cache before proceeding.

***

Depending upon your installation method, the SPARQLgraph application may initialize slightly differently.  The goal of this page is to troubleshoot so that you can bring up <http://localhost/sparqlGraph/> in your browser, and see a screen that looks like this:

![SPARQLgraph-main.png](images/SPARQLgraph-main.png)

## What you might see instead

If you see **no connection** has been loaded and there is **no model** shown on the left, then no connection is loaded.  Continue with the instructions below.

If you see javascript errors or unexpected behavior, be sure your browser cache has been cleared and reload.

## Load the connection

The SPARQLgraph web app uses your browser's cookies to store connections to triplestores.
After you set up a connection and save it, the last used connection will always reload.
If you perform an operation that resets or clears cookies, the connection at start-up may be empty again.

To load the default RACK connection, select **Nodegroup->Load from store...** from the menu.  You will see this dialog:

![SPARQLgraph-main.png](images/SPARQLgraph-ngstore1.png)

Choose the first TA1 row and hit **OK**.  You will see this dialog:

![SPARQLgraph-conn-not-saved-dialog.png](images/SPARQLgraph-conn-not-saved-dialog.png)

Hit **Save**.

You may want to hit the **Clear** button near the top right of your screen to remove the nodegroup.

You are now at the default starting screen shown at the top of this page, and ready to run through demos.
