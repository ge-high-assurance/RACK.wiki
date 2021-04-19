# Install a Virtual RACK Box
After you follow these instructions, you will be able to run a RACK
box in a virtual machine (VM) on a Linux, MacOS, or Windows computer.

## Step 1: Install a hypervisor to run virtual machines

You must install a hypervisor before your computer will be able to run
a virtual machine.  We use Oracle VirtualBox to run our virtual
machine so you'll need to install it on your system.

If Oracle VirtualBox is not installed on your system, go to
VirtualBox's [downloads
page](https://www.virtualbox.org/wiki/Downloads), download the latest
version (6.1.18 or later), and run the VirtualBox installer.  If you
have VirtualBox installed but it is not up to date, you should
consider updating it to the most recent version.

<details><summary>Caveat for Windows Users of VirtualBox</summary>

If you have a Window 10 computer, there is a chance your computer may
be running under Microsoft's Hyper-V hypervisor.  Installing Docker
Desktop on Windows 10, for example, will enable the Hyper-V hypervisor
automatically.  If Hyper-V is running already and you are using a
version of VirtualBox older than 6.1.16, you will get an error message
when you try to start your RACK box:

```text
Failed to open a session for the virtual machine rack-box-v5.1.
VMMR0_DO_NEM_INIT_VM failed: VERR_NEM_MISSING_KERNEL_API (VERR_NEM_MISSING_KERNEL_API).
VT-x is not available (VERR_VMX_NO_VMX).
```

If you can't or don't want to use the latest version of VirtualBox,
you can run a Windows PowerShell command with Administrator privilege
that will turn off the Hyper-V hypervisor at the next reboot.  Once
you run that command and reboot your computer, you'll be able to start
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

## Step 2: Install cat and unzip if necessary

You will need `cat` and `unzip` programs to concatenate the split zip
files and unpack the VM image after you download the split zip files.
All Unix-like systems already have `cat` since it is a standard Unix
programs and Windows computers can use the `type` command in place of
`cat` in command.com, cmd.exe, and PowerShell terminals.  Nearly all
computers have GUI file explorer programs which can unpack zip files
too.  However, here are instructions to add `cat` or `unzip` programs
to Mac, Linux, and Windows computers in case you need them.

<details><summary>Linux</summary>

On Linux computers, you may need to add the `unzip` program since some
distributions don't include them by default.  On Debian and Ubuntu
distributions, type `sudo apt install zip unzip`.  On other Linux
distributions, the commands you type may differ slightly but will
nearly always be one-liners.

</details>

<details><summary>MacOS</summary>

On Mac computers, you can add the `unzip` program using
[Homebew](https://brew.sh/).  Type `homebrew install zip` and
`homebrew install unzip`.

</details>

<details><summary>Windows</summary>

On Windows computers, you can install Cygwin, Git Bash for Windows, or
a Linux distribution in Windows Subsystem for Linux (WSL).  I like to
install WSL myself because Microsoft supports WSL well and provides
easy to follow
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

## Step 3: Download a VirtualBox rack-box image

To get a VirtualBox rack-box image, you will need to download [three
files](https://github.com/ge-high-assurance/RACK/releases/):
rack-box-virtualbox-v5.1.zip00, rack-box-virtualbox-v5.1.zip01, and
rack-box-virtualbox-v5.1.zip02.  You will need to concatenate the
split zip files back together into an unsplit zip file, then run unzip
to unpack the VirtualBox rack-box image:

```shell
$ cat rack-box-virtualbox-v5.1.zip?? > rack-box-virtualbox-v5.1.zip
$ unzip rack-box-virtualbox-v5.1.zip
Archive:  rack-box-virtualbox-v5.1.zip
   creating: rack-box-virtualbox-v5.1/
  inflating: rack-box-virtualbox-v5.1/rack-box-v5.1-disk001.vmdk
  inflating: rack-box-virtualbox-v5.1/rack-box-v5.1.ovf
```

To import the rack-box image into VirtualBox, perform the following
steps:

1. Start VirtualBox.
2. Click "Import" to start importing the RACK box.
3. Tell the import wizard where to find the unzipped
   rack-box-virtualbox-v5.1 folder and tell it to open the ".ovf" file
   in that folder.
4. Keep clicking through the wizard to the end and let VirtualBox
   import the rack-box image.

## Step 3: Change your RACK box's network adapter

Once the import is complete, you will find the imported VM with the
name "rack-box-v5.1" in VirtualBox's list of virtual machines.  Click on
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

# Install a Docker RACK Box
After you follow these instructions, you will be able to run a RACK
box in a Docker container on a Linux, MacOS, or Windows computer.

## Step 1. Set up Docker

If you have not set up Docker on your computer yet, follow Docker's
instructions to install Docker:

<https://docs.docker.com/get-docker/>

You may need to increase the resources given to Docker in order to run
a RACK box.  Click the right mouse button on Docker's whale icon in
the system tray and select "Settings".  When the Settings window
appears, click on Resources and see whether the following resource
settings appear.  If you don't see these resource settings, it means
you don't need to change anything; Docker can use all of your
computer's CPUs and 80% of your computer's RAM if it needs to.

If you do see these resource settings, make the following changes:

1. Increase the number of CPUs to 4 if you have enough CPUs (2 may be
   enough if you don't have many CPUs).
2. Increase the amount of Memory to 4.00 GB (or more if you have
   plenty of RAM).
3. Click the Apply & Restart button to restart Docker with the new
   resource settings.

## Step 2: Download a Docker rack-box image

If this is the very first time you are using Docker, you may want to
test a tiny "hello world" image to make sure Docker is working
properly first.  Open a command window and type the following
commands:

```shell
docker pull hello-world
docker run hello-world
```

When you know Docker is working, type the following command to
download a Docker rack-box image to your computer:

```shell
docker pull gehighassurance/rack-box:v5.1
```

## Step 3: Start your RACK box

Now you are ready to start your RACK box.  Type the following command
to run your new rack-box image on your computer:

```shell
docker run --detach -p 80:80 -p 12050-12092:12050-12092 gehighassurance/rack-box:v5.1
```

You can troubleshoot some problems by monitoring your RACK box's logs.
Click the right mouse button on Docker's whale icon in the system tray
and select "Dashboard".  When the Dashboard window appears, it will
display the currently running containers.  Click on your RACK box's
container and its logs will appear in the Dashboard window.

In addition, you can click a CLI icon in the Dashboard to open a shell
window inside the container.  You can type commands to inspect the
container's filesystem and processes using the CLI.  You also can
click the stop and trashcan icons in the Dashboard to stop and/or
delete the container when you don't want to run your RACK box any
more.

## Step 4: Visit your RACK box's welcome page

Visit <http://localhost> or type "localhost" in your web browser's
address bar, hit Enter, and you should see your RACK box's welcome
page appear in your browser.  The welcome page will tell you some
things you can do with your RACK box.

## Step 5 (optional): Allow other computers to access your RACK box

If you want to allow other computers to access your RACK box, you need
to know which IP address other computers can use to connect to your
computer.  Suppose your computer can be reached by using the IP
address `192.168.1.51`.  Stop your previously running container and
rerun your rack-box image using the additional argument `-e
WEB_HOST=192.168.1.151`:

```shell
docker run --detach -p 80:80 -p 12050-12092:12050-12092 -e WEB_HOST=192.168.1.151 gehighassurance/rack-box:v5.1
```

Now other computers should be able to visit your RACK box's welcome
page by typing <http://192.168.1.151> into their web browser's address
bar.  They also should be able to visit your RACK box's SPARQLgraph
user interface and call your RACK box's services.  If you don't set
WEB_HOST to an IP address that both your computer and other computers
can use, the other computers won't be able to use your SPARQLgraph
user interface and call your RACK services.

## Tutorial: How to save changes to your Docker RACK box

Please be aware that Docker containers are designed to be
shorter-lived than virtual machines.  A Docker image like
`gehighassurance/rack-box:v5.1` is immutable and read-only.  When you type
"docker run", you are starting up a new Docker container with a
brand-new filesystem copied from the rack-box image.  If you upload
some data to your RACK box which makes some changes to the container's
filesystem, those changes are lost when you remove the container.
Regardless of whether you remove your container, only stop your
container, or reboot your computer for some reason, simply typing
"docker run" a second time always will start up a brand-new container
with its own pristine filesystem so you won't see any changes you made
the last time.

You still will see your changes if you stop a running Docker container
and start it again, but Docker containers are typically intended to be
thrown away after one or two runs.  Once you have stopped a Docker
container, you will have to be careful not to let it be deleted.  A
"docker container prune" or "docker system prune" command will delete
all stopped containers automatically and your changes will be lost
again.  If you want to save changes to your RACK box over a long
period of time, virtual machines are better than Docker containers.

Nevertheless, there is a way to save your changes more permanently or
share them with others.  After making some changes to your RACK box,
you can save your changes to a new immutable rack-box image with a
"docker commit" command:

```shell
docker container commit CONTAINER my-name/rack-box:v5.1
```

Replace `CONTAINER` above with your container's name or id in the
Docker Dashboard and replace `my-name` with any name you want in order
to give your saved image a different name than
`gehighassurance/rack-box:v5.1`.

This command will create a new rack-box image containing all of your
changes to the original rack-box image.  Then you can run your new
image instead of the original image whenever you want or even share
your changes with others by pushing your rack-box image to a Docker
repository.

## :godmode: Replace the RACK database (god mode)

If you are working closely with the RACK ontology developers and want
to update the pre-seeded RACK database without waiting for a new
RACK-in-a-Box release, this procedure will give you administrative
access to the Fuseki server so you can do whatever you want with the
RACK database.

1. Start your container.
2. Open the Docker Dashboard by right clicking the Docker whale icon
   in the system tray and selecting Dashboard.
3. Select your running container and click the CLI (->) icon to pen a
   terminal window with a root shell inside the container.
4. Type these commands in the root shell which will forward port 12080
   to port 3030 in order to let you access the Fuseki server's
   administrative interface:

   ```shell
   apt update
   apt install -y socat
   socat tcp-listen:12080,fork,reuseaddr tcp:localhost:3030
   ```

5. Visit <http://localhost:12080> in your web browser.
6. Click on Manage Datasets.
7. Delete the RACK database if that's what you want to do.
8. Click on New to create a new database.  Call it RACK.
9. Click on Upload files.
10. Upload a new RACK.nq file to initialize the RACK database again.

However, the RACK CLI is now installed in the rack-box image so you
can connect a CLI terminal to your container and do anything you want
to do with the RACK CLI instead.  You can clear the RACK database,
import data into the RACK database, and so on with RACK CLI commands.
