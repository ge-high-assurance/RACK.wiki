# Install a VirtualBox RACK Box

## Step 1: Disable Hyper-V and reboot if necessary

If you have a Window 10 computer, there is a chance your computer may
be running under Microsoft's Hyper-V hypervisor.  Installing Docker
Desktop on Windows 10, for example, will enable the Hyper-V hypervisor
automatically.  If Hyper-V is running already, you will be able to
install Oracle VirtualBox, start VirtualBox, and import a RACK box but
you will get an error message when you try to start your RACK box:

```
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

## Step 2: Install VirtualBox

If Oracle VirtualBox is not installed on your system, go to
VirtualBox's [downloads
page](https://www.virtualbox.org/wiki/Downloads), download the latest
version (6.1.10 or later), and run the VirtualBox installer.

## Step 3: Get a VirtualBox RACK box

To get a VirtualBox RACK box on your computer, perform the following
steps:

1. Download, zip back together, and unzip the
   rack-box-virtualbox-unsplit.zip archive somewhere on your computer.
2. Start VirtualBox.
3. Click "Import" to import the RACK box.
4. Tell the import wizard where to find the unpacked
   rack-box-virtualbox folder.  The wizard will open the ".ovf" file
   in the folder automatically.
5. Keep clicking through the wizard to close the wizard and import the
   RACK box.

## Step 4: Change your RACK box's network adapter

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

## Step 5: Start your RACK box

In the VirtualBox window, click on "Start" to start the VM running.
"Start" will pop up a new window and show you the virtual machine's
console output while it is running (you will see all the boot and log
messages in real time).

## Step 6: Visit your RACK box's welcome page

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
