After you follow these instructions, you will be able to run a RACK
box in a virtual machine (VM) on a Linux, MacOS, or Windows computer.

## Step 1: Install a hypervisor to run virtual machines

You must install a hypervisor before your computer will be able to run
a virtual machine.  We use Oracle VirtualBox to run our virtual
machine so you'll need to install it on your system.

If Oracle VirtualBox is not installed on your system, go to
VirtualBox's [downloads
page](https://www.virtualbox.org/wiki/Downloads), download the latest
version (6.1.16 or later), and run the VirtualBox installer.  If you
have VirtualBox installed but it is not up to date, you should
consider updating it to the most recent version.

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

Follow the instructions for installing WSL.  Type the PowerShell
command given in the instructions, restart your computer, follow or
skip the “Update to WSL 2” instructions (note only recent versions of
Windows 10 support WSL 2), and jump to “Install your Linux
distribution of choice”.  Click the “Ubuntu 20.04 LTS” link, visit the
Microsoft Store page, and click the Get button to install Ubuntu
20.04.  Read the “Set up a new distribution” instructions and follow
its link to read more detailed instructions how to create a user
account and password and install additional packages.  You can enter
your Windows username and password if you prefer to use the same
username and password as Windows or you can pick a Unix-specific
username; it’s up to you.

When the install is done, you’ll have Ubuntu 20.04 in your Start Menu
and clicking it will open a new window with a shell prompt.  If you
type "zip" right after installing Ubuntu, you will be advised to type
"sudo apt install zip" since WSL's Ubuntu doesn't include zip and
unzip by default.  Type `sudo apt update` and `sudo apt install zip
unzip` to add these programs.  By the way, your C drive will be
mounted in /mnt/c so that’s where you will cd to find your downloaded
split zip files.

</details>

## Step 3: Get a RACK box

To get a VirtualBox RACK box, you will need to download [two
files](https://github.com/ge-high-assurance/RACK/releases/):
rack-box-virtualbox-v3.0.z01 and rack-box-virtualbox-v3.0.zip.  You
will need to run zip first to put the split zip files back together
into an unsplit zip file, then run unzip to unpack the unsplit zip
file:

```shell
$ zip rack-box-virtualbox-v3.0.zip -s 0 --out rack-box-virtualbox-v3.0-unsplit.zip
 copying: rack-box-virtualbox-v3.0/
 copying: rack-box-virtualbox-v3.0/rack-box-disk001.vmdk
 copying: rack-box-virtualbox-v3.0/rack-box.ovf
$ unzip rack-box-virtualbox-v3.0-unsplit.zip
Archive:  rack-box-virtualbox-v3.0-unsplit.zip
   creating: rack-box-virtualbox-v3.0/
  inflating: rack-box-virtualbox-v3.0/rack-box-disk001.vmdk
  inflating: rack-box-virtualbox-v3.0/rack-box.ovf
```

If you unzip the split zip file by mistake (don't do this) and see
some "bad zipfile offset" messages, throw away the unpacked files and
start over since the unpacked files won't be complete:

```shell
$ unzip rack-box-virtualbox-v3.0.zip
 Archive:  rack-box-virtualbox-v3.0.zip
 warning [rack-box-virtualbox-v3.0.zip]:  zipfile claims to be last disk of a multi-part archive;
   attempting to process anyway, assuming all parts have been concatenated
   together in order.  Expect "errors" and warnings...true multi-part support
   doesn't exist yet (coming soon).
 file #1:  bad zipfile offset (local header sig):  4
 file #2:  bad zipfile offset (local header sig):  82
   inflating: rack-box-virtualbox-v3.0/rack-box.ovf
```

To import the RACK box into VirtualBox, perform the following steps:

1. Start VirtualBox.
2. Click "Import" to start importing the RACK box.
3. Tell the import wizard where to find the unpacked
   rack-box-virtualbox-v3.0 folder.  The wizard will open the ".ovf"
   file in the folder automatically.
4. Keep clicking through the wizard, close the wizard, and import the
   RACK box.

## Step 3: Change your RACK box's network adapter

Once the import is complete, you will find the imported VM with the
name "rack-box-v3.0" in VirtualBox's list of virtual machines.  Click on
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

## Step 4. Start your RACK box

In the VirtualBox window, click on "Start" to start the VM running.
"Start" will pop up a new window and show you the virtual machine's
console output while it is running (you will see all the boot and log
messages in real time).

## Step 5. Visit your RACK box's welcome page

You will need to know which IP address the VM is using after it starts
up.  If you can't find the IP address any other way, you can use the
VM window to log into the VM and print the IP address:

1. Click in the VM's window.
2. Type "ubuntu" at the username prompt.
3. Type "ubuntu" at the password prompt.
4. Type "ip a" at the shell prompt.
5. Look for the IP address in the second adapter.

Type that IP address in your web browser's address bar, hit Enter, and
you should see your RACK box's welcome page appear in your browser.
The welcome page will tell you some things you can do with your RACK
box.
