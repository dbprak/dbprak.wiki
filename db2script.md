[//]: # (Page not updated but just copied from the old wiki!)

[Home](Home) / [db2script](db2script)
# db2script

**db2script** is a simple command line tool that allows you to run SQL scripts over a JDBC connection. Its “outstanding” feature is the ability to specify a custom SQL statement terminator. Read on for further elaboration.

<a name="TOC"></a>
## Table of Contents

- [Download](#download)
- [Introduction](#introduction)
- [Quick Start](#quickstart)
- [Configuration](#configuration)
- [Command Line Usage](#cmd)

<a name="download"></a>
## Download [⤴](#TOC)

Download the tool from [here](../raw/master/db2script.zip).

<a name="introduction"></a>
## Introduction [⤴](#TOC)

Why would you use a console tool instead of the integrated Eclipse Datasource Explorer? Well, to the best of our knowledge, Eclipse is unable to execute any SQL statements that include **semicolons** within the actual SQL code. For procedures and triggers (which are the main concern of worksheet 3) you will however need semicolons in your SQL to separate single SQL/PL commands from one another. In many (if not all database systems) this command terminator is **fixed** and can not be configured to something different than the default semicolon.

The reason why the semicolon from the procedural SQL code conflicts with Eclipse is simple, but annoying nonetheless: By default, Eclipse treats the semicolon as statement separator. So if you mean to run an SQL script containing more than one SQL statement, you have to put a semicolon between them, like in

```
INSERT INTO t VALUES (1, 'A');
INSERT INTO t VALUES (2, 'B')
```

But what happens when your SQL statement itself contains semicolons, like in:

```
CREATE FUNCTION ADD (a INTEGER, b INTEGER)
  RETURNS INTEGER LANGUAGE SQL
  BEGIN ATOMIC
    DECLARE result INTEGER;
    SET result = a + b;
    RETURN result;
END
```

In this case Eclipse recognizes **four** different SQL statements that are submitted to DB2 separately, resulting in syntax errors.

In more advanced database administration tools you usually find an option to specify the SQL statement terminator (i.e. the character which separates SQL statements in a composite SQL script). Apparently this feature is missing in Eclipse or is at least well concealed. Unfortunately, we were not aware of this stupid limitation when we started the course. Therefore, we apologize for the inconvenience of adding yet another program to your toolset. But it is certainly more comfortable than copying your SQL scripts to Lara, and then run the native db2 command (which of course provides a custom statement terminator as well).

<a name="quickstart"></a>
## Quick Start [⤴](#TOC)

* Once you downloaded the archive from above, extract its content in your home directory (in the VM this is ``/home/student/``).
* Open the ``db2script.properties`` file which should be located in your home directory. Configure the default values for **host**, **port**, **db** and **schema**. See below for more details on this.
* Make sure your SSH tunnel is up and running.
* Open another terminal window in the directory where you keep your SQL scripts (e.g. in some subdirectory of ``~/workspace`` if you’re using Eclipse).
* Execute one or more scripts by running:
  ```
  db2script script1.sql script2.sql
  ```

<a name="configuration"></a>
## Configuration [⤴](#TOC)

``db2script`` pursues a two-fold configuration.

1. Specify default values in the file ``~/db2script.properties``
2. If desired, overwrite the default values by passing additional options when you invoke ``db2script``.

#### Valid Properties:

* **host:** DB2 host (VM users should keep localhost here)
* **port:** DB2 port (if ``sshTunnel` is running in the background, this has to be 50000)
* **db:** Database name (this database must already exist, it will not be created by this tool!)
* **schema:** Default schema name (optional; if not specified, your username will be used as usual)
* **separator:** SQL statement separator (defaults to ``@`` and must **not be changed** for the worksheet 3 submissions to work)

#### Additional Properties for Non-VM Users:

* **user:** Your Lara username
* **password:** Your Lara password

VM users can pass on the last two properties since they already provided their credentials for the ``sshTunnel`` script.

<a name="cmd"></a>
## Command Line Usage [⤴](#TOC)

All properties from the ``db2script.properties`` file, except for user and password, can be overridden by passing them as option to the program. Two advanced options (``no-autocommit`` and ``proceed-on-fail``) have no correspondence in the config file and can therefore only be used on command invocation.

#### Complete Usage Description:

```
Usage: db2script [options] script1.sql script2.sql ...
  Options:
    -db, -database
       The database to connect to.
    -host
       DB2 host to connect to.
    -no-autocommit
       Execute scripts in a single transaction.
       Default: false
    -port
       DB2 port
    -proceed-on-fail
       If (autocommitted) statement fails, proceed with next statement.
       Default: false
    -schema
       Default schema
    -sep, -separator
       Statement separator
```