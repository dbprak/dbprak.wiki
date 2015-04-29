# General information #

* Each group is assigned a DB2 database **DBGRPxx** (according to your group number).
* You may freely create schemas in your own database, but please read our [guide](Schemas) first.
* To connect to the database from Java programs, see our guide on [JDBC](JDBC).

Some useful command-line DB2 tools for getting started (works if you access Lara with [SSH](SSH)):

* db2: The DB2 command line processor. 
* Use rlwrap for readline support (line editing, command history and  completion), like this: `rlwrap db2`
* To import SQL commands from a file, use: `db2 -tvf filename.sql`

You may also use a general database-management GUI, such as [DBeaver](http://dbeaver.jkiss.org/), but please be aware that we cannot offer support for such tools. Also, make sure you set up the [SSH tunnel](SSH) correctly before connecting.

# Troubleshooting #

## Looking for error codes ##

Before looking for help elsewhere, it is always a good idea to search the Web when you encounter a DB2 or SQL error. Just type the error code on you favorit search engine (e.g., SQL20033N or SQLCODE: -1585). The Website [sqlerror.de](http://www.sqlerror.de/) is a great source for that.

## Database is stuck ##

If your instance is somewhat irresponsive, because of a very long-running query, too many deadlocks, or something like that, you can use the command:

```
db2 force application all
```

# Documentation #

* [DB2 Information Center](https://publib.boulder.ibm.com/infocenter/db2luw/v9/topic/com.ibm.db2.udb.admin.doc/doc/r0023461.htm )
* [Overview of Java Development in DB2](http://www7b.boulder.ibm.com/dmdd/library/techarticle/0307zikopoulos/0307zikopoulos.html)


**Note**: If you run a web search for a specific topic or problem concerning DB2, make sure you read up on the right version! We are using DB2 LUW 9.1 (i.e. for Linux/Unix/Windows) on Lara. A good advice is to perform all web searches according to the following template: `db2 luw 9 <query/keywords>`.

This reduces the chance that you'll find solutions/documentation for a different DB2 version or even system. Although e.g. Google will regularly spit out pages from the DB2 8 Information Center with some of the information also valid for DB2 9, don't rely on it. In particular, be very cautious when you find hints for DB2 for z/OS as these are often inapplicable for DB2 LUW!

