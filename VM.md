# DB Project Virtual Machine  Image #

In order to make your start into the practical course as easy as possible, we prepared a Virtual Machine Image with some useful software and connection scripts that allows you to start working with DB2 within a few minutes of preparation.

# Download and prepare VirtualBox #

All you need to run the image, is Oracle's VirtualBox which is an open-source virtualization software. You can find their download page here:

https://www.virtualbox.org/wiki/Downloads

It is available for all major platforms (Windows, Linux, Mac). The second download on this page (VirtualBox 4.3.10 Oracle VM VirtualBox Extension Pack) is not needed to run our image.

Installation instructions strongly depend on the platform you are using. For Windows, the downloaded installer will guide you through the setup procedure. Leave the default settings untouched unless you know what you are doing.

## Download the VirtualBox image ##

You can find our VM image at the following URL:

http://lara.informatik.uni-kl.de/dbprak.ova

## Import the image ##

Once you started VirtualBox, select "File" in the menu bar and click on "Import Appliance...". The opening dialog provides a button "Open appliance..." that lets you choose the VM image on your filesystem. Afterwards, click "Next". The following form shows the hardware settings we chose for our virtual image. If you can spare more resources than one CPU core and 1024 MB RAM, you can increase these values here. Otherwise, continue by clicking "Import".

The procedure for importing the virtual disk image takes a while, just be patient.

## Start the VM ##

After having imported the VM image, you should have an entry for it on the left side of the window. Select this VM and click on the large green arrow labeled "Start". A new window (representing the screen of your virtual computer) opens and the VM will be booted. The VM is configured in a way that it will not ask for a username and password during the startup procedure. For the case you need root privileges on your VM (e.g. to install new software or modify global files), the user credentials for the VM user are:

* Username: <b>student</b>
* Password: <b>password</b>

# First steps in the VM #

The following chapter is meant to guide you through your first steps towards connecting to your DB2 database in DBeaver, an Eclipse-based SQL editing tool. In general, your are free to use any database administration tool which is able to deal with DB2 connections (after all, most of these DB tools connect to the DB via JDBC/ODBC and are therefore comparable in terms of features). However, DBeaver provides decent SQL editing functionality (syntax highlighting and autocompletion to some extent, a wizard for SELECT statements, etc.) and is therefore adequate to solve the upcoming SQL tasks.

Another database tool that was used by some students in past semesters was "RazorSQL", which is, however, not free to use and therefore not shipped by our VM.

## Adjust the keyboard layout to your needs ##

If you intend to work inside the virtual machine, you might want to change the default keyboard layout. Initially, the VM starts out with US layout (you could say for "compatibility"), but you can click on the "US" icon to switch to german-style keyboard. For any other layout, go to the settings by rightclicking the icon and selecting the corresponding entry from the popup menu. From there you can easily add or delete keyboard layouts to your liking.

## Creating an SSH tunnel to Lara ##

But let's get down to business... well, not quite yet. When working with the VM (or with your own computer), you will not have direct access to your database on Lara, since only a few ports (like HTTP, SSH...) are open to the outside world. To circumvent this limitation, you will have to establish an SSH connection to the practical course server, including a so-called SSH tunnel to forward the local TCP port 55010 to the same port on Lara.

Therefore, open the terminal (launcher is provided in the bottom panel), and type

```
 ssh USERNAME@lara
```

while substituting USERNAME with your actual account name. Accept the server fingerprint if asked, and enter your (initial) password. You should now be connected to Lara via SSH.

Change your Lara password by running "passwd" in your SSH terminal. Confirm with your old password and enter your new password twice. For your own safety, don't assign a password that you already use for other services (E-Mail, Online Shops, etc.). Note that your Lara password is not related to your PRISE password. However, it might be a good idea to keep these two passwords in sync.

Close your SSH connection by hitting CTRL-D, and verify that your password has changed by running the above SSH command again. It should now accept your new password. If you don't want to enter your username all the time (although Bash stores your command history conveniently), you can open the following file:

```
 /home/student/.ssh/config
```

and replace USERNAME with your actual name. Subsequently, connecting to Lara is as simple as typing:

```
 ssh lara
```

Keep the SSH connection open the whole time while you are working on the database, since it ensures that your database is available on localhost:55010.

## Connect to your database in DBeaver ##

Start DBeaver (e.g. from the desktop launcher). It will greet you with a wizard to setup your first database connection. Choose <b>DB2 LUW</b> from the list of available drivers and proceed. Fill out the next form properly. Make sure to use <b>localhost</b> as host and <b>55010</b> as port. Your database is called <b>DBGRPxx</b> while xx must be replaced by your group number (e.g. DBGRP05, DBGRP11). Enter your user credentials accordingly (same as for the SSH connection).

Make certain everything works by clicking on "Test Connection ...". If the ping succeeds, simply skip over the remaing wizard by clicking on "Next" a few times until you can select "Finish".

Get acquainted with this application and with DB2, browse through your database, create tables, write queries etc.
But keep in mind that you share this database with your group partner.

## DB2 schemas and their pitfalls ##

See [Using Schemas in DB2](Schemas)

Good luck with the assignments, and have fun!

# General Tips about VirtualBox #

The VM image comes with the VirtualBox "Guest Additions" preinstalled which make working with the VM a little bit more convenient (like automatically adjust the guest resolution to match the window size). Some other of these features require a bit of fiddling though.

## Shared Clipboard ##

The clipboard (a.k.a. copy & paste text) can be shared between your host and the virtual machine. To enable this, click on the "Devices" menu from your VirtualBox window, and select "Shared Clipboard" -> "Bidirectional". Unfortunately, afaik, you will not be able to transfer files this way. Which brings us to the "Shared Folder" feature.

## Shared Folders ##

Folders can also be shared between host and guest which allows for easy file transfers among both systems. First, go to "Devices" in the VirtualBox menu, select "Shared Folders Settings...", and click on the "add folder" icon on the right. Now you have to decide which folder from your host system should be accessible from the virtual machine. One option is to share your whole (host) user directory (e.g. `C:\Users\MYUSER`) or to create a dedicated folder for file transfers (e.g. `C:\Users\MYUSER\share`).

Accordingly, configure the "Folder Path" to refer to your shared (host) folder. The "Folder Name" can be chosen arbitrarily but over the course of this tutorial we simply call the shared folder "share". Check both the "Auto-mount" and "Make Permanent" option, and confirm.

Open the terminal (in the VM) and run

```
 sudo adduser student vboxsf
```

and enter the pseudo-password "password" when asked for it. This command grants the VM user the privilege to fully access the shared folder later on.

After you rebooted the VM, you should be able to see and access the shared folder under `/media/sf_share`. Evidently, here is where the name of the shared folder comes into play. In order to create a convenient link to this shared folder on your desktop, start up the terminal again and type

```
 ln -s /media/sf_share ~/Desktop/share
```

Hope that makes file transfers a whole lot easier for you in the long run.

