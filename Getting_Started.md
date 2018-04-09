[DB Project](Home.md) / [Getting Started](Getting_Started.md)
# Getting Started

This guide provides a series of steps to help you get started in developing solutions for the worksheets.

<a name="TOC"></a>
## Table of Contents

- [Step 1: Username and Password](#usernamepassword)
    * [Username](#username)
    * [Password](#password)
- [Step 2: Connect to the database](#database)
- [Step 3: Log into PRISE and submit your solutions](#prise)

<a name="usernamepassword"></a>
## Step 1: Username and Password [⤴](#TOC)

<a name="username"></a>
### Username [⤴](#TOC)

Your username for both Lara and PRISE consists of the **first letter** of your first given name followed by your last surname **up to seven letters**.

<a name="usernameexamples"></a>
#### Examples

* Max Mustermann -> mmusterm
* Bruce Lee -> blee
* John Fitzgerald Kennedy -> jkennedy

Standard substitutions apply for non-ASCII symbols:

* Erwin Schrödinger -> eschroed
* Érico Veríssimo -> everissi

<a name="password"></a>
### Password [⤴](#TOC)

The password is generated randomly by our systems and sent to you via e-mail together with your 8-letter username. Since it is kept in plain text in the generated files, we strongly recommend that you change your password on both Lara and PRISE. Once you change your password, only its cryptographic hash is stored in all our servers.

#### Changing your password

1. **Lara password**

Log into Lara via SSH (see below) and type:

```
passwd
```

You will be prompted for your current password and then have to enter your new password twice.

2. **PRISE password**

Log in to PRISE, hover your mouse over "Settings" in the toolbar and click on "My Account".

**Note**: Your Lara password is not related to your PRISE password, which means they can be different. But remember, when connecting to DB2, you must use your Lara password!

<a name="database"></a>
## Step 2: Connect to the database [⤴](#TOC)

Before connecting to the database for the first time, make sure you know your group name (DBGRPxx), which is also the name of the database you will be using. For more information, see [DB2](DB2.md).

Our DB2 instance is hosted on our project server **Lara**. Here you will find the PRISE submission system and the connection to your group database. There are three ways in which you can access Lara:

* [DB Project Virtual Machine Image](VM.md): We provide a virtual machine that has everything already set up for development in the course. All you have to do is set some parameters in a configuration file. This is the recommended way.
* [External Access](External_Access.md): If you are a Linux user and want more control over your environment, we recommend direct SSH access. Or, you may also setup a GUI database manager and SSH on a Windows machine. This method is recommended for advanced users.
* [Terminal Room](Terminal_Rooms.md): For those who prefer to work on Lara directly, we provide six terminals in room 36-324. Unfortunately, we cannot support too many users running their development environment concurrently, as it consumes too much memory. Therefore, we would like you to use the two methods above if you have this option.

The pages above clarify how to connect to the database depending on your preferred access method.

<a name="prise"></a>
## Step 3: Log into PRISE and submit your solutions [⤴](#TOC)

Our PRISE system is available as a web interface at the following URL:

[http://lara.informatik.uni-kl.de:8080/prise](http://lara.informatik.uni-kl.de:8080/prise)
