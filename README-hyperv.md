# Install a Hyper-V RACK Box

## Step 1. Set up Hyper-V Manager

If you have not set up Hyper-V on your Windows 10 computer yet, follow
Microsoft's instructions to enable Hyper-V Manager:

https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v

To start Hyper-V Manager, open your Start Menu, scoll down until you
find Windows Administrative Tools, click it to expand it, look for
Hyper-V Manager, and click on it.

Another way to start Hyper-V Manager is to click inside the "Type here
to search" box in the lower left corner of your Windows 10 screen,
type "hyper", and wait until a menu to run the Hyper-V Manager
appears.

If this is the first time you have started Hyper-V Manager, then you
may see "Connect to Server" in the top right of the Manager page.
Click that and choose "Local Computer" for the server.  The "Action"
pane (the right side of the Manager pane) will then populate and you
can proceed.

## Step 2: Get a Hyper-V RACK box

To get a Hyper-V RACK box on your computer, perform the following
steps:

1. Download, zip back together, and unzip the
   rack-box-hyperv-unsplit.zip archive somewhere on your computer.
2. Start Hyper-V Manager.
3. In the Actions pane, select "Import Virtual Machine" to open the
   Import Virtual Machine wizard.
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

## Step 3: Change your RACK box's network adapter

Once the import is complete, you will find the imported VM with the
name "rack-box" in Hyper-V Manager's Virtual Machines pane.  Click on
the VM's name to select it and then click on "Settings" to check the
VM's network adapter's setting.

If the VM's network adapter is connected to the Default Switch and you
do not see an External Switch as an alternative choice, dismiss the
Settings window and click "Virtual Switch Manager" in the Manager's
upper right pane.  Create a new external switch with the name
"External Switch", connect it to one of your computer's existing
network adapters, and save your change.  Re-open the VM's Settings and
connect its network adapter to the External Switch.

## Step 4: Start your RACK box

In the Hyper-V Manager window, click on "Connect..." or "Start" to
start the VM running.  You can choose between "Connect..." or "Start"
depending on whether you want to see a new window appear or not.
"Start" will start the VM running without a new window appearing.
"Connect..."  will pop up a new window and show you the virtual
machine's console output while it is running (you will see all the
boot and log messages in real time).

## Step 5: Visit your RACK box's welcome page

You will need to know which IP address the VM is using after it starts
up.  The Hyper-V Manager will display information about the running
virtual machine in the bottom of its window.  Find the Networking tab
under the VM's summary information and click it to show what IP
address was assigned to the VM's network adapter.

Type that IP address in your web browser's address bar, hit Enter, and
you should see your RACK box's welcome page appear in your browser.
The welcome page will tell you some things you can do with your RACK
box.
