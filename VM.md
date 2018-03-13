[DB Project](Home) / [DB Project Virtual Machine Image](VM)
# DB Project Virtual Machine Image

To make it as easy as possible for you to get started with the practical course, we have prepared a virtual machine image with useful software and connection scripts that allows you to start working with DB2 within minutes of preparation.

<a name="TOC"></a>
## Table of Contents

- [Download and prepare VirtualBox](#virtualbox)
    * [Download the VirtualBox image](#download)
    * [Import the image](#import)
    * [Start the VM](#start)
- [First steps in the VM](#firststeps)
    * [Adjust the keyboard layout to your needs](#keyboardlayout)
    * [Creating an SSH tunnel to Lara](#ssh)
    * [Connect to your database in DBeaver](#dbeaver)
    * [DB2 schemas and their pitfalls](#db2schemas)
- [General Tips about VirtualBox](#tips)
    * [Shared Clipboard](#sharedclipboard)
    * [Shared Folders](#sharedfolders)

<a name="virtualbox"></a>
## Download and prepare VirtualBox [⤴](#TOC)

All you need to run the image is Oracle's VirtualBox, an open source virtualization software. The download page can be found here:

[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

It is available for all major platforms (Windows, Mac, Linux and Solaris). The second download on this page (VirtualBox Oracle VM VirtualBox Extension Pack) is not required to run our image.

The installation instructions depend heavily on the platform you are using. Under Windows, the downloaded installer will guide you through the installation procedure. Leave the default settings untouched unless you know what you are doing.

<a name="download"></a>
### Download the VirtualBox image [⤴](#TOC)

You can find our VM image at the following URL:

[http://lara.informatik.uni-kl.de/dbprak.ova](http://lara.informatik.uni-kl.de/dbprak.ova)

<a name="import"></a>
### Import the image [⤴](#TOC)

After you have started VirtualBox, select "File" from the menu bar and click "Import Appliance...". The opening dialog provides a "Choose a virtual applicance file to import..." icon that allows you to select the VM image on your file system. Then click on "Next". The following form shows the hardware settings we have chosen for our virtual image. If you have more resources than a CPU core and 1024 MB of RAM available, you can increase these values here. Otherwise, continue by clicking "Import".

The procedure for importing the virtual disk image takes a while, just be patient.

<a name="start"></a>
### Start the VM [⤴](#TOC)

After you have imported the VM image, you should have an entry for it on the left side of the window. Select this VM and click on the large green arrow marked "Start". A new window (representing the screen of your virtual computer) opens and the VM is booted. The VM is configured so that it does not ask for username and password during the startup procedure. If you require root privileges on your VM (for example, to install new software or change global files), the user credentials for the VM user are:

* Username: **student**
* Password: **password**

<a name="firststeps"></a>
## First steps in the VM [⤴](#TOC)

The following chapter will guide you through the first steps of connecting to your DB2 database in DBeaver, an Eclipse-based SQL editing tool. Basically, you are free to use any database administration tool that is able to handle DB2 connections (after all, most of these DB tools connect to the DB via JDBC/ODBC and are therefore comparable in their features). However, DBeaver provides decent SQL editing functionality (syntax highlighting and autocompletion to some extent, a wizard for ``SELECT`` statements, etc.) and is therefore sufficient to solve the upcoming SQL tasks.

Another database tool used by some students in the past semesters was RazorSQL, but it is not freely available and therefore not shipped by our VM.

<a name="keyboardlayout"></a>
### Adjust the keyboard layout to your needs [⤴](#TOC)

If you intend to work within the virtual machine, you should change the default keyboard layout. Initially, the VM starts with US layout (you could say for "compatibility"), but you can click on the "US" icon in the lower right corner of the desktop to switch to the German keyboard. For any other layout, go to the settings by right-clicking on the icon and selecting the corresponding entry from the pop-up menu. From there you can easily add or delete keyboard layouts to your liking.

<a name="ssh"></a>
### Creating an SSH tunnel to Lara [⤴](#TOC)

But let's get down to business... well, not quite yet. When working with the VM (or your own computer), you do not have direct access to your database on Lara, since only a few ports (such as for HTTP, SSH...) are open to the outside world. To circumvent this restriction, you must establish an SSH connection to the practical course server, including a so-called SSH tunnel, to forward the local TCP port 55010 to the same port on Lara.

Therefore, open the terminal (the launcher (LXTerminal) is located in the lower right part of the desktop) and type...

```
 ssh USERNAME@lara
```

... while substituting USERNAME with your actual account name. Accept the server fingerprint when prompted and enter your (initial) password. You should now be connected to Lara via SSH.

Change your Lara password by executing "passwd" in your SSH terminal. Confirm with your old password and enter your new password twice. For your own security, do not assign a password that you already use for other services (email, online shops, etc.). Note that your Lara password is not related to your PRISE password. However, it may be useful to keep these two passwords in sync.

Close your SSH connection by pressing CTRL-D and verify that your password has changed by re-executing the above SSH command. It should now accept your new password. If you don't want to enter your user name all the time (although Bash saves your command history conveniently), you can open the following file...

```
 /home/student/.ssh/config
```

... and replace USERNAME with your actual name. Afterwards the connection to Lara is as easy as typing:

```
 ssh lara
```

Keep the SSH connection open all the time while you are working on the database, as it ensures that your database is available on localhost:55010.

<a name="dbeaver"></a>
### Connect to your database in DBeaver [⤴](#TOC)

Start DBeaver (e. g. from the desktop launcher). It will welcome you with a wizard to set up your first database connection. Choose **DB2 LUW** from the list of available drivers and continue. Fill in the next form properly. Make sure to use **localhost** as host and **55010** as port. Your database is called **DBGRPxx**, while xx must be replaced by your group number (e. g. DBGRP05, DBGRP11). Enter your user credentials accordingly (same as for the SSH connection).

Make sure that everything works by clicking on "Test connection...". If the ping is successful, simply skip the rest of the wizard by clicking "Next" several times until you can select "Finish".

Get acquainted with this application and DB2, browse through your database, create tables, write queries, etc. But keep in mind that you share this database with your group partner.

<a name="db2schemas"></a>
### DB2 schemas and their pitfalls [⤴](#TOC)

See [Using Schemas in DB2](Schemas)

Good luck with the assignments, and have fun!

<a name="tips"></a>
## General Tips about VirtualBox [⤴](#TOC)

The VirtualBox "Guest Additions" are pre-installed in the VM image, which makes working with the VM more comfortable (e. g. automatic adjustment of the guest resolution to the window size). Some other of these functions, however, require a bit of fiddling though.

<a name="sharedclipboard"></a>
### Shared Clipboard [⤴](#TOC)

The clipboard (also known as copy&paste text) can be shared between your host and the virtual machine. To enable this, click on the "Devices" menu from your VirtualBox window and select "Shared Clipboard" -> "Bidirectional". Unfortunately, afaik, you will not be able to transfer files in this way. This brings us to the "Shared Folder" feature.

<a name="sharedfolders"></a>
### Shared Folders [⤴](#TOC)

Folders can also be shared between host and guest, allowing easy file transfer between the two systems. First, go to "Devices" in the VirtualBox menu, select "Shared Folders Settings..." and click the "Add new shared folder." icon on the right. Now you have to decide which folder of your host system should be accessed from the virtual machine. One option is to share your entire (host) user directory (e. g. ``C: \Users\MYUSER``) or create a dedicated folder for file transfers (e. g. ``C: \Users\MYUSER\share`).

Accordingly , configure the "Folder Path" to refer to your shared (host) folder. The "Folder Name" can be chosen arbitrarily, but in the course of this tutorial we simply call the shared folder "share". Activate the two options "Auto-mount" and "Make Permanent" and confirm.

Open the terminal (in the VM) and type...

```
sudo adduser student vboxsf
```

..... and enter the pseudo password "password" when prompted. This command grants the VM user the privilege to fully access the shared folder later on.

After rebooting the VM, you should be able to see and access the shared folder under ``/media/sf_share``. Evidently, this is where the name of the shared folder comes into play. To create a convenient link to this shared folder on your desktop, start the terminal again and type the following:

```
ln -s /media/sf_share ~/Desktop/share
```

Hope that makes file transfers a whole lot easier for you in the long run.
