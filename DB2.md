[DB Project](Home) / [DB2](DB2)
# DB2

<a name="TOC"></a>
## Table of Contents

- [General information](#general)
- [Troubleshooting](#troubleshooting)
    * [Looking for error codes](#errorcodes)
- [Documentation](#documentation)

<a name="general"></a>
## General information [⤴](#TOC)

* Each group is assigned a DB2 database **DBGRPxx** (according to your group number).
* You may freely create schemas in your own database, but please read our [guide on schemas](Schemas) first.
* To connect to the database from Java programs, see our guide on [JDBC](JDBC).

Some useful command line DB2 tools for getting started (works if you access Lara with SSH):

* ``db2``: The DB2 command line processor. 
* Use ``rlwrap`` for readline support (line editing, command history and completion), like this: `rlwrap db2`
* To import SQL commands from a file, use: ``db2 -tvf filename.sql``

You may also use a general database-management GUI, such as [DBeaver](http://dbeaver.jkiss.org/), but please be aware that we cannot offer support for such tools. Also, make sure you set up the [SSH tunnel](External_Access#ssh) correctly before connecting.

<a name="troubleshooting"></a>
## Troubleshooting [⤴](#TOC)

<a name="errorcodes"></a>
### Looking for error codes [⤴](#TOC)

Before looking for help elsewhere, it is always a good idea to search the Web when you encounter a DB2 or SQL error. Just type the error code on you favorit search engine (e.g., SQL20033N or SQLCODE: -1585). The Website [sqlerror.de](http://www.sqlerror.de/) is a great source for that.

<a name="documentation"></a>
## Documentation [⤴](#TOC)

* [DB2 Version 9.1 for Linux, UNIX and Windows Manuals](http://www-01.ibm.com/support/docview.wss?uid=swg27009552)
* [An overview of DB2 and Java Database Connectivity (JDBC)](https://www.ibm.com/developerworks/data/library/techarticle/0203zikopoulos/0203zikopoulos.html)


**Note**: If you run a web search for a specific topic or problem concerning DB2, make sure you read up on the right version! We are using DB2 LUW 9.1 (i.e. for Linux/Unix/Windows) on Lara. A good advice is to perform all web searches according to the following template: `db2 luw 9 <query/keywords>`.

This reduces the chance that you'll find solutions/documentation for a different DB2 version or even system. Although e.g. Google will regularly spit out pages from the DB2 10 Information Center with some of the information also valid for DB2 9, but don't rely on it. In particular, be very cautious when you find hints for DB2 for z/OS as these are often inapplicable for DB2 LUW!

