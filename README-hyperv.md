## Start Hyper-V Manager

If you do not have Hyper-V on your Windows 10 computer yet, follow
Microsoft's instructions to enable the Hyper-V Manager:

https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v

To start the Hyper-V Manager, look for the Hyper-V Manager under
Windows Administrative Tools on your Start Menu and click it.

Another way is to click inside the "Type here to search" box in the
lower left corner of your Windows 10 screen, type "hyper", and wait
until a menu to run the Hyper-V Manager appears.

If this is the first time you have started the Hyper-V Manager, then
you will see "Connect to Server" in the top right of the Manager page.
Click that and choose "Local Computer" for the server.  The "Action"
pane (the right side of the Manager pane) will then populate and you
can proceed.

## Import the RACK box

To import the RACK box, perform the following steps:

1. Download, zip back together, and unzip the
   rack-box-hyperv-unsplit.zip archive somewhere on your computer.
2. Start the Hyper-V Manager.
3. In the Actions pane, select "Import Virtual Machine" to open the
   Import Virtual Machine.
4. In the Before You Begin section, read what this wizard can do and
   click Next.
5. In the Locate Folder section, select the folder which contains the
   RACK Box folders (Virtual Hard Drive, etc.).
6. In the Select Virtual Machine section, you should see the name of
   the VM to import; click the Next button.
7. In the Choose Import Type section, based on your particular needs,
   you must make the choice between the three import types: Register
   the virtual machine in-place, Restore the virtual machine, and Copy
   the virtual machine.  The quickest import type is Register the
   virtual machine in-place (you won't have to select a new
   destination and wait for files to be copied again), so select it.
8. In the Summary section, you can look through the selections you’ve
   made in this wizard. Click Finish to close the wizard and import
   the RACK box.

## Change the RACK box's network adapter

Once the operation is complete, you will find the imported VM in the
Virtual Machines pane of the Hyper-V Manager.  Click on the VM's name
(rack-box) to select it and then click on "Settings" to check the
VM's network adapter's setting.

If the VM's network adapter is bound to the Default Switch, click
"Hyper-V Network Manager" in the upper right pane.  If an External
Switch does not exist there yet, create a new external switch with the
name "External Switch".  Bind the VM's network adapter to the External
Switch.

## Start the RACK box

Click on "Connect..." or "Start" in the Actions pane to start the VM
running.  You can choose between "Connect..." or "Start" depending on
whether you want to see a new window appear or not.  "Start" will
start the VM running without a new window appearing.  "Connect..."
will pop up a new window and show you the virtual machine's console
output while it is running (you will see all the boot and log messages
in real time).

## View the RACK box's welcome page

You will need to know which IP address the VM is using after it starts
up.  The Hyper-V Manager will display information about the running
virtual machine in the bottom of its window.  Find the Networking tab
under the VM's summary information and click it to show what IP
address was assigned to the VM's network adapter.

Type that IP address in your web browser's address bar, hit Enter, and
you should see the RACK box's welcome page appear in your browser.

### View the RACK box's SPARQLGraph page in Release 0.0

The RACK box's welcome page should have had a clickable link to the
RACK box's SPARQLGraph page, but we made Release 0.0 before we
realized that. You will have to click in your web browser's address bar,
put the cursor at the end of the IP address, concatenate this string
manually, /sparqlGraph/, and hit Enter.

