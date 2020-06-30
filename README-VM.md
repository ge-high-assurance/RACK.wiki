# Installation Instructions for RiB VMs
These instructions enable a user to install RiB using a VM image approach on either Linux, Windows, or MacOS platforms.

## Step 1: Installing or Starting VM Support 

<details>
	<summary>Installing VirtualBox</summary>

If VirtualBox is not installed on your system, go to VirtualBox's [downloads
page](https://www.virtualbox.org/wiki/Downloads), download the latest
version (6.1.10 or later), and run the VirtualBox installer.

</details>

<details>
	<summary>Starting HyperV on Windows</summary>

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

</details>

<details>
  <summary>:rage3: Caveat for Windows Users of VirtualBox</summary>
  
If you are following these instructions on a Window 10 system, there
is a chance your system may be running under Microsoft's Hyper-V
hypervisor.  Installing Docker Desktop on Windows 10, for example,
will enable the Hyper-V hypervisor automatically.  If Hyper-V is
running already, you will be able to install Oracle VirtualBox, start
VirtualBox, and import the RACK box but you will get an error message
when you try to run the RACK box:

```
Failed to open a session for the virtual machine rack-box.
VMMR0_DO_NEM_INIT_VM failed: VERR_NEM_MISSING_KERNEL_API (VERR_NEM_MISSING_KERNEL_API).
VT-x is not available (VERR_VMX_NO_VMX).
```

I'll give you a Windows PowerShell command to run as Administrator
that will turn off the Hyper-V hypevisor at the next reboot.  You'll
reboot your system after running the command and be able to run the
RACK box without getting the VT-x error.  I'll also give you another
Windows Powershell command to run as Administrator when you want to
use Docker again.  After another reboot, Docker will work again
although VirtualBox will have a VT-x error again.

1. Open the Start Menu, expand the Windows PowerShell menu, right
   click on the Windows Powershell command, and select Run as
   Administrator.
2. If you aren't sure whether the Hyper-V hypervisor is enabled, type
   `bcdedit` in the PowerShell window and look at the last line of its
   output which will say `hypervisorlaunchtype Auto` or
   `hypervisorlaunchtype off` or display some CPU virtualization
   technology information if Hyper-V isn't even installed.
3. If you see `hypervisorlaunchtype Auto` in the output, type the
   following command to disable the Hyper-V hypervisor so it won't
   launch at the next reboot: `bcdedit /set hypervisorlaunchtype off`.
4. VirtualBox will start working after you reboot your system.
5. When you want to switch back, type this to re-enable the hypervisor
   so it will launch at the next reboot: `bcdedit /set
   hypervisorlaunchtype auto`.
6. Docker will start working after you reboot your system.  You can
   toggle the `hypervisorlaunchtype` and reboot your system without
   harming either Docker or VirtualBox; one will stop working and the
   other will start working.
</details>


## Step 2: Installing zip and unzip
You may need to add the zip and unzip commands to Mac, Linux, and
Windows computers since they usually aren't installed by default.  You
also may find some computers do have the zip and unzip commands but
lack the necessary -s 0 and --out options due to their software's
ancient age (looking at you, Git Bash).

<details>
  <summary>MacOS</summary>

On Mac computers, you can use [Homebew](https://brew.sh/) to install
the commands.  Type `homebrew install zip` and `homebrew install
unzip`.

</details>

<details>
	<summary>Linux</summary>

On Linux computers, you may need to add the commands if the
distribution didn't include them by default.  On Ubuntu, type `sudo
apt install zip unzip`.  On other Linux distributions, the commands
you type will be slightly different but nearly always one-liners.

</details>

<details>
	<summary>Windows</summary>

On Windows computers, you need to install either Cygwin or Windows
Subsystem for Linux (WSL).  I recommend installing WSL because it is
supported by Microsoft and you can find easy to follow instructions
for installing WSL on Windows 10
[here](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

Follow the instructions for installing WSL 1. (Only the
newest version of Windows 10,
supports WSL 2.) Type the PowerShell command given in
the instructions, restart your computer, skip the “Update to WSL 2”
instructions, and jump to “Install your Linux distribution of choice”.
Choose the “Ubuntu 18.04 LTS” link and click the Get button on the
Microsoft Store page to install Ubuntu.  Don’t try to install Ubuntu
20.04 because you need special expertise to fix a problem that will
occur during the installation.  Read the “Set up a new distribution”
instructions and follow the link there to read more detailed
instructions how to create a user account and password and install
additional packages.  You can enter your Windows username and password
if you prefer to use the same username and password as Windows or you
can pick a Unix-specific username; it’s up to you.

When the install is done, you’ll have Ubuntu 18.04 in your Start Menu
and clicking it will open a new window with a shell prompt.  Your C
drive will be mounted in /mnt/c so that’s where you will cd to find
your downloaded split zip files.  If you type "zip" right after
installing Ubuntu, you will be advised to type "sudo apt install zip"
since WSL Ubuntu doesn't include zip and unzip by default.  Type these
commands and then you'll be ready to run the zip and unzip commands:

```
sudo apt update
sudo apt install zip unzip
```

You will need Zip 3.0 (July 5th 2008) and UnZip 6.00 of 20 April 2009
by Info-ZIP to unpack the split VM files.  They are the standard "zip"
and "unzip" commands available for many Unix-like systems. 

</details> 

## Step 3: Downloading the RiB VMs

<details>
	<summary>VirtualBox Instructions</summary>

If you want RiB for VirtualBox, you need to [download](https://github.com/ge-high-assurance/RACK/releases/) two files: rack-box-virtualbox.z01 and rack-box-virtualbox.zip. After download, you will need to run zip first to put the split zip files back together into an
unsplit zip file, then run unzip to unpack the unsplit zip file as shown here. If you unzip the split zip file by
mistake (don't do this) and see some "bad zipfile offset" messages, throw away the unpacked files and start over since the
unpacked files won't be complete.

```
$ zip rack-box-virtualbox.zip -s 0 --out rack-box-virtualbox-unsplit.zip
 copying: rack-box-virtualbox/
 copying: rack-box-virtualbox/rack-box-disk001.vmdk
 copying: rack-box-virtualbox/rack-box.ovf
$ unzip rack-box-virtualbox-unsplit.zip
Archive:  rack-box-virtualbox-unsplit.zip
   creating: rack-box-virtualbox/
  inflating: rack-box-virtualbox/rack-box-disk001.vmdk
  inflating: rack-box-virtualbox/rack-box.ovf
```  

</details>

<details>
	<summary>Hyper-V Instructions</summary>

If you want RiB for Hyper-V VM, you need to [download](https://github.com/ge-high-assurance/RACK/releases/) both rack-box-hyperv.z01 and rack-box-hyperv.zip. After download, you will need to run zip first to put the split zip files back together into an
unsplit zip file, then run unzip to unpack the unsplit zip file as shown here. If you unzip the split zip file by
mistake (don't do this) and see some "bad zipfile offset" messages, throw away the unpacked files and start over since the
unpacked files won't be complete.

```
$ zip rack-box-hyperv.zip -s 0 --out rack-box-hyperv-unsplit.zip
 copying: rack-box-hyperv/
 copying: rack-box-hyperv/rack-box-disk001.vmdk
 copying: rack-box-hyperv/rack-box.ovf
$ unzip rack-box-hyperv-unsplit.zip
Archive:  rack-box-hyperv-unsplit.zip
   creating: rack-box-hyperv/
  inflating: rack-box-hyperv/rack-box-disk001.vmdk
  inflating: rack-box-hyperv/rack-box.ovf

```

</details>

## Step 5: Running the RiB VMs

<details>
	<summary>VirtualBox Instructions</summary>

1. Start VirtualBox.
2. Import the VirtualBox VM.
3. Open the VM's Settings.
4. Click on Network.
5. Change the first network adapter from NAT to Bridged.
6. Bind one of your existing network adapters to the bridged network
   adapter.
7. Start the VM.

</details>

<details>
	<summary>Hyper-V Instructions</summary>

1. Start Hyper-V Manager.
2. Import the Hyper-V VM.
3. If the Hyper-V VM is connected to the Default Switch, do steps 4
   and 5.
4. Create an External Switch.
5. Connect the Hyper-V VM to the External Switch.
6. Start the VM.

</details>

## Step 6. Viewing the RiB welcome page on your VM

You will need to know which IP address the VM is using after it starts
up.  If you can't find the IP address any other way, you can use the
VM window to log into the VM and print the IP address:

1. Click in the VM's window.
2. Type "ubuntu" at the username prompt.
3. Type "ubuntu" at the password prompt.
4. Type "ip a" at the shell prompt.
5. Look for the IP address in the second adapter.

Type that IP address in your web browser's address bar, hit Enter, and
you should see the RACK box's welcome page appear in your browser.

### View the RACK box's SPARQLGraph page in Release 0.0

The RACK box's welcome page should have had a clickable link to the
RACK box's SPARQLGraph page, but we made Release 0.0 before we
realized that. You will have to click in your web browser's address bar,
put the cursor at the end of the IP address, concatenate this string
manually, /sparqlGraph/, and hit Enter.
