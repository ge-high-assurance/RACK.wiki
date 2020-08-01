# Install a Virtual RACK Box

After you follow these instructions, you will be able to run a RACK
box in a virtual machine (VM) on a Linux, MacOS, or Windows computer.

## Step 1: Install a hypervisor to run virtual machines

You must install a hypervisor before your computer will be able to run
a virtual machine.

<details><summary>VirtualBox</summary>

If Oracle VirtualBox is not installed on your system, go to
VirtualBox's [downloads
page](https://www.virtualbox.org/wiki/Downloads), download the latest
version (6.1.10 or later), and run the VirtualBox installer.

</details>

<details><summary>Hyper-V</summary>

If you have not set up Hyper-V on your Windows 10 computer yet, follow
Microsoft's instructions to enable Hyper-V Manager:

<https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v>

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

</details>

<details><summary>Caveat for Windows Users of VirtualBox</summary>

If you have a Window 10 computer, there is a chance your computer may
be running under Microsoft's Hyper-V hypervisor.  Installing Docker
Desktop on Windows 10, for example, will enable the Hyper-V hypervisor
automatically.  If Hyper-V is running already, you will be able to
install Oracle VirtualBox, start VirtualBox, and import a RACK box but
you will get an error message when you try to start your RACK box:

```text
Failed to open a session for the virtual machine rack-box.
VMMR0_DO_NEM_INIT_VM failed: VERR_NEM_MISSING_KERNEL_API (VERR_NEM_MISSING_KERNEL_API).
VT-x is not available (VERR_VMX_NO_VMX).
```

I'll give you a Windows PowerShell command to run as Administrator
that will turn off the Hyper-V hypervisor at the next reboot.  Once
you run the command and reboot your computer, you'll be able to start
your RACK box without getting the VT-x error.  I'll also give you
another Windows Powershell command to run as Administrator when you
want to switch back to Docker.  After another reboot, Docker will work
again although VirtualBox will have a VT-x error again.

1. Open the Start Menu, expand the Windows PowerShell menu, right
   click on the Windows Powershell command, and select Run as
   Administrator.
2. If you aren't sure whether the Hyper-V hypervisor is enabled, type
   `bcdedit` in the PowerShell window and look at the last line of its
   output which will say `hypervisorlaunchtype Auto` or
   `hypervisorlaunchtype off` or display some CPU virtualization
   technology information if Hyper-V isn't even installed.
3. If you see `hypervisorlaunchtype Auto` in the output, type `bcdedit
   /set hypervisorlaunchtype off` to disable the Hyper-V hypervisor so
   it won't launch at the next reboot.
4. VirtualBox will start working after you reboot your system.
5. When you want to switch back, type `bcdedit /set
   hypervisorlaunchtype auto` to re-enable the hypervisor so it will
   launch at the next reboot.
6. Docker will start working after you reboot your system.  You can
   toggle the hypervisor auto launch setting and reboot your system
   without harming either Docker or VirtualBox; one will stop working
   and the other will start working.

</details>

## Step 2: Install zip and unzip

You will need Zip 3.0 (July 5th 2008) and UnZip 6.00 (20 April 2009)
by Info-ZIP to unpack the split VM files.  Many Unix-like systems
already use these programs as their standard zip and unzip commands.
However, the zip and unzip commands may not always be installed by
default so you may need to add these programs to Mac, Linux, and
Windows computers.  Sometimes your computer may have an ancient zip
program that lacks the necessary -s 0 and --out options (looking at
you, Git Bash).

<details><summary>Linux</summary>

On Linux computers, you may need to add the programs since some
distributions don't include them by default.  On Debian and Ubuntu
distributions, type `sudo apt install zip unzip`.  On other Linux
distributions, the commands you type may differ slightly but will
nearly always be one-liners.

</details>

<details><summary>MacOS</summary>

On Mac computers, you can add the commands using
[Homebew](https://brew.sh/).  Type `homebrew install zip` and
`homebrew install unzip`.

</details>

<details><summary>Windows</summary>

On Windows computers, you can install either Cygwin or a Linux
distribution in Windows Subsystem for Linux (WSL).  I recommend
installing WSL because Microsoft supports WSL well and provides easy
to follow
[instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
for installing WSL on Windows 10.

Follow the instructions for installing WSL 1 since only the newest
version of Windows 10 supports WSL 2 yet.  Type the PowerShell command
given in the instructions, restart your computer, skip the “Update to
WSL 2” instructions, and jump to “Install your Linux distribution of
choice”.  Click the “Ubuntu 18.04 LTS” link, visit the Microsoft Store
page, and click the Get button to install Ubuntu 18.04.  Don’t try to
install Ubuntu 20.04 because you need special expertise to fix a
problem that will occur during the installation.  Read the “Set up a
new distribution” instructions and follow its link to read more
detailed instructions how to create a user account and password and
install additional packages.  You can enter your Windows username and
password if you prefer to use the same username and password as
Windows or you can pick a Unix-specific username; it’s up to you.

When the install is done, you’ll have Ubuntu 18.04 in your Start Menu
and clicking it will open a new window with a shell prompt.  If you
type "zip" right after installing Ubuntu, you will be advised to type
"sudo apt install zip" since WSL's Ubuntu doesn't include zip and
unzip by default.  Type `sudo apt update` and `sudo apt install zip
unzip` to add these programs.  By the way, your C drive will be
mounted in /mnt/c so that’s where you will cd to find your downloaded
split zip files.

</details>

## Step 3: Get a RACK box

<details><summary>VirtualBox</summary>

If you want a VirtualBox RACK box, you will need to download [two
files](https://github.com/ge-high-assurance/RACK/releases/): both
rack-box-virtualbox-v1.0.z01 and rack-box-virtualbox-v1.0.zip.  You
will need to run zip first to put the split zip files back together
into an unsplit zip file, then run unzip to unpack the unsplit zip
file:

```shell
$ zip rack-box-virtualbox-v1.0.zip -s 0 --out rack-box-virtualbox-v1.0-unsplit.zip
 copying: rack-box-virtualbox-v1.0/
 copying: rack-box-virtualbox-v1.0/rack-box-disk001.vmdk
 copying: rack-box-virtualbox-v1.0/rack-box.ovf
$ unzip rack-box-virtualbox-v1.0-unsplit.zip
Archive:  rack-box-virtualbox-v1.0-unsplit.zip
   creating: rack-box-virtualbox-v1.0/
  inflating: rack-box-virtualbox-v1.0/rack-box-disk001.vmdk
  inflating: rack-box-virtualbox-v1.0/rack-box.ovf
```

If you unzip the split zip file by mistake (don't do this) and see
some "bad zipfile offset" messages, throw away the unpacked files and
start over since the unpacked files won't be complete:

```shell
$ unzip rack-box-virtualbox-v1.0.zip
 Archive:  rack-box-virtualbox-v1.0.zip
 warning [rack-box-virtualbox-v1.0.zip]:  zipfile claims to be last disk of a multi-part archive;
   attempting to process anyway, assuming all parts have been concatenated
   together in order.  Expect "errors" and warnings...true multi-part support
   doesn't exist yet (coming soon).
 file #1:  bad zipfile offset (local header sig):  4
 file #2:  bad zipfile offset (local header sig):  82
   inflating: rack-box-virtualbox-v1.0/rack-box.ovf
```

To import the RACK box into VirtualBox, perform the following steps:

1. Start VirtualBox.
2. Click "Import" to start importing the RACK box.
3. Tell the import wizard where to find the unpacked
   rack-box-virtualbox-v1.0 folder.  The wizard will open the ".ovf"
   file in the folder automatically.
4. Keep clicking through the wizard, close the wizard, and import the
   RACK box.

</details>

<details><summary>Hyper-V</summary>

If you want a Hyper-V RACK box, you will need to download [two
files](https://github.com/ge-high-assurance/RACK/releases/): both
rack-box-hyperv-v1.0.z01 and rack-box-hyperv-v1.0.zip.  You will need
to run zip first to put the split zip files back together into an
unsplit zip file, then run unzip to unpack the unsplit zip file:

```shell
$ zip rack-box-hyperv-v1.0.zip -s 0 --out rack-box-hyperv-v1.0-unsplit.zip
 copying: rack-box-hyperv-v1.0/
 copying: rack-box-hyperv-v1.0/Virtual Hard Disks/
 copying: rack-box-hyperv-v1.0/Virtual Hard Disks/rack-box.vhdx
 copying: rack-box-hyperv-v1.0/Virtual Machines/
 copying: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.vmcx
 copying: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.vmgs
 copying: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.VMRS
 copying: rack-box-hyperv-v1.0/Virtual Machines/box.xml
$ unzip rack-box-hyperv-v1.0-unsplit.zip
Archive:  rack-box-hyperv-v1.0-unsplit.zip
   creating: rack-box-hyperv-v1.0/
   creating: rack-box-hyperv-v1.0/Virtual Hard Disks/
  inflating: rack-box-hyperv-v1.0/Virtual Hard Disks/rack-box.vhdx
   creating: rack-box-hyperv-v1.0/Virtual Machines/
  inflating: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.vmcx
  inflating: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.vmgs
  inflating: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.VMRS
  inflating: rack-box-hyperv-v1.0/Virtual Machines/box.xml
```

If you unzip the split zip file by mistake (don't do this) and see
some "bad zipfile offset" messages, throw away the unpacked files and
start over since the unpacked files won't be complete:

```shell
$ unzip rack-box-hyperv-v1.0.zip
Archive:  rack-box-hyperv-v1.0.zip
warning [rack-box-hyperv-v1.0.zip]:  zipfile claims to be last disk of a multi-part archive;
  attempting to process anyway, assuming all parts have been concatenated
  together in order.  Expect "errors" and warnings...true multi-part support
  doesn't exist yet (coming soon).
file #1:  bad zipfile offset (local header sig):  4
file #2:  bad zipfile offset (local header sig):  78
file #3:  bad zipfile offset (local header sig):  171
   creating: rack-box-hyperv-v1.0/Virtual Machines/
  inflating: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.vmcx
  inflating: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.vmgs
  inflating: rack-box-hyperv-v1.0/Virtual Machines/360C03DA-24EE-43C2-95DF-CD6D83FBAB2B.VMRS
  inflating: rack-box-hyperv-v1.0/Virtual Machines/box.xml
```

To import the RACK box into Hyper-V Manager, perform the following
steps:

1. Start Hyper-V Manager.
2. In the Actions pane, select "Import Virtual Machine" to open the
   Import Virtual Machine wizard.
3. In the Before You Begin section, read what this wizard can do and
   click Next.
4. In the Locate Folder section, select the unpacked
   rack-box-hyperv-v1.0 folder which contains the RACK Box's Virtual
   Hard Drives, etc.
5. In the Select Virtual Machine section, you should see the name of
   the VM to import; click the Next button.
6. In the Choose Import Type section, based on your particular needs,
   you must make the choice between the three import types: Register
   the virtual machine in-place, Restore the virtual machine, and Copy
   the virtual machine.  The quickest import type is Register the
   virtual machine in-place (you won't have to select a new
   destination and wait for files to be copied again), so select it.
7. In the Summary section, you can look through the selections you’ve
   made in this wizard. Click Finish to close the wizard and import
   the RACK box.

</details>

## Step 3: Change your RACK box's network adapter

<details><summary>VirtualBox</summary>

Once the import is complete, you will find the imported VM with the
name "rack-box" in VirtualBox's list of virtual machines.  Click on
the VM's name to select it and then click on "Settings" to change the
VM's network adapter's setting from NAT to Bridged.  If you keep using
the NAT adapter, you will not be able to view the RACK box's welcome
page in your browser.

Change the first network adapter from NAT to Bridged and bind
whichever one of your existing network adapters you are currently
using to the bridged network adapter.  Close
the Settings window to save the change.

1. Open the VM's Settings.
2. Click on Network.
3. Change the first network adapter from NAT to Bridged.
4. Bind one of your existing network adapters to the bridged network
   adapter.
5. Save and close Settings.

</details>

<details><summary>Hyper-V</summary>

Once the import is complete, you will find the imported VM with the
name "rack-box" in Hyper-V Manager's Virtual Machines pane.  Click on
the VM's name to select it and then click on "Settings" to check the
VM's network adapter's setting.

If the VM's network adapter is connected to the Default Switch and you
do not see an External Switch as an alternative choice, dismiss the
Settings window and click "Virtual Switch Manager" in the Manager's
upper right pane.  Create a new external switch with the name
"External Switch", connect it to whichever one of your computer's
existing network adapters you are currently using, and save your
change.  Re-open the VM's Settings and connect its network adapter to
the External Switch.  Close the Settings window to save the change.

1. Open the VM's Settings.
2. If the VM is connected to the Default Switch, do steps 3
   and 4.
3. Create an External Switch.
4. Connect the Hyper-V VM to the External Switch.
5. Save and close Settings.

</details>

## Step 4. Start your RACK box

<details><summary>VirtualBox</summary>

In the VirtualBox window, click on "Start" to start the VM running.
"Start" will pop up a new window and show you the virtual machine's
console output while it is running (you will see all the boot and log
messages in real time).

</details>

<details><summary>Hyper-V</summary>

In the Hyper-V Manager window, click on "Connect..." or "Start" to
start the VM running.  You can choose between "Connect..." or "Start"
depending on whether you want to see a new window appear or not.
"Start" will start the VM running without a new window appearing.
"Connect..."  will pop up a new window and show you the virtual
machine's console output while it is running (you will see all the
boot and log messages in real time).

</details>

## Step 5. Visit your RACK box's welcome page

You will need to know which IP address the VM is using after it starts
up.  If you can't find the IP address any other way, you can use the
VM window to log into the VM and print the IP address:

1. Click in the VM's window.
2. Type "ubuntu" at the username prompt.
3. Type "ubuntu" at the password prompt.
4. Type "ip a" at the shell prompt.
5. Look for the IP address in the second adapter.

<details><summary>Hyper-V</summary>

The Hyper-V Manager will display information about the running
virtual machine in the bottom of its window.  Find the Networking tab
under the VM's summary information and click it to show what IP
address was assigned to the VM's network adapter.

</details>

Type that IP address in your web browser's address bar, hit Enter, and
you should see your RACK box's welcome page appear in your browser.
The welcome page will tell you some things you can do with your RACK
box.
