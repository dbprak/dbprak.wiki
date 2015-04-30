# Getting Started #

This guide provides a series of steps to get you started on developing solutions for the worksheets.

# Step 1: Username and Password #

## Username ##

Your username for both Lara and PRISE consists of the **first letter** of your first given name followed by your last surname **up to seven letters**.

<b>Examples</b>

* Max Mustermann -> mmusterm
* Bruce Lee -> blee
* John Fitzgerald Kennedy -> jkennedy

Standard substitutions apply for non-ASCII symbols:

* Erwin Schrödinger -> eschroed
* Érico Veríssimo -> everissi

## Password ##

The password is generated randomly by our systems and sent to you via email together with your 8-letter username. Since it is kept in plain text in the generated files, we strongly recommend that you change your password on both Lara and PRISE. Once you change your password, only its cryptographic hash is stored in all our servers.

## Changing your password ##

1. <b>Lara password</b>

Log into Lara via SSH (see below) and type:

```
passwd
```

You will be asked your current password and then to type your new password twice.

2. <b>PRISE password</b>

Log into PRISE, hover the mouse over "Settings" in the toolbar and click on "My account"

<b>Note</b>: Your Lara password has no relation to the PRISE password, which means they can be different. But remember, when connecting to DB2, you must use your Lara password!

# Step 2: Connect to the database #

Before you connect to the database for the first time, make sure you know your group name (DBGRPxx), which is also the name of the database you will be using. For more information, see [DB2](DB2).

Our DB2 instance is hosted on our project server, called **Lara**. It is where you will find the PRISE submission system and also where you connect to your group database. There are three ways in which you can access Lara:

* [VM Image](VM): We provide a virtual machine that has everything already set up for development in the course. All you have to do is set some parameters in a configuration file. This is the recommended way.

* [External Access](External_Access): If you are a Linux user and would like to have more control over your environment, we recommend direct SSH access. Or, you may also setup a GUI database manager and SSH on a Windows machine. This method is recommended for advanced users.

* [Terminal Room](Terminal_Room): For those who prefer to work on Lara directly, we provide six terminals in room 36-324. Unfortunately, we cannot support too many users running their development environment concurrently, as it consumes too much memory. Therefore, we kidly as you to use the two methods above if you have that option.

The pages above clarify how to connect to the database depending on your preferred access method.

# Step 3: Log into PRISE and submit your solutions #

Our PRISE system is available as a Web interface on the following URL:

http://lara.informatik.uni-kl.de:8080/prise
