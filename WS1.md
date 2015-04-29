# Concepts #

## Object-relational SQL ##

* An excelent reference is the book *Advanced SQL:1999* by *Jim Melton*. you can find it in the CS library under the signature INF 530/387
* [Tutorial on IBM DeveloperWorks](http://www.ibm.com/developerworks/data/library/techarticle/zeidenstein/0108zeidenstein.html)
* [Part 2 of the tutorial above](http://www.ibm.com/developerworks/data/library/techarticle/zeidenstein/0109zeidenstein.html )
* Slides of the lecture [Recent Developments for Data Models](http://wwwlgis.informatik.uni-kl.de/cms/courses/archive/datenmodelle/ss2010/ )

## Other SQL concepts ##

* Recursion in DB2 with common table expressions in a [select statement](http://pic.dhe.ibm.com/infocenter/db2luw/v9r7/topic/com.ibm.db2.luw.sql.ref.doc/doc/r0000879.html )
* [Another DB2 guide with some examples](http://publib.boulder.ibm.com/infocenter/dzichelp/v2r2/topic/com.ibm.db2z10.doc.apsg/src/tpc/db2z_createcte.htm )
* IBM book about [Stored Procedures, Triggers, and UDFs](http://www.redbooks.ibm.com/redbooks/pdfs/sg246503.pdf ) (for WS1, only UDF part is relevant)
* DB2 for z/OS guide on [User-Defined Functions](http://publib.boulder.ibm.com/infocenter/dzichelp/v2r2/topic/com.ibm.db2z10.doc.apsg/src/tpc/db2z_udf.htm )
* Reference of the [CREATE FUNCTION statement](http://pic.dhe.ibm.com/infocenter/db2luw/v9r7/topic/com.ibm.db2.luw.sql.ref.doc/doc/r0003493.html )

# Scripts for loading the database #

The scripts to create the email schema and populate it with sample data are available in the directory `ws/email` of the repository.
If you haven't cloned the repository, please check [Working with the git repostory](Repository).

If you are connected to Lara via SSH, you can use the following commands to create and populate the email database:

```
db2 connect to DBGRPxx
db2 -tvf ~/dbprak/ws/email/schema.sql
db2 -tvf ~/dbprak/ws/email/data.sql
```

This assumed you cloned the repository in your home folder (i.e., `~`). Make sure you replace DBGRPxx with your actual database identifier.

# Additional Files for Exercise 3 #

In order to solve Exercise 3, the following Java libraries are required (make sure to include them in the classpath when developing/testing your solution).

The search program is available in the repository under `ws/email`:

* dbprak.search.jar

The [JDBC](JDBC) drivers are also in the repository under `libs`:

* db2jcc.jar
* db2jcc_license_cu.jar

# Troubleshooting #

Before you proceed on looking for a solution for your problem, please check the Wiki pages on [DB2](DB2) and [JDBC](JDBC)

## OLAP functions ##

In the Top-10 tasks, you are not allowed to use OLAP functions. To see what these are, check the [documentation](https://publib.boulder.ibm.com/infocenter/db2luw/v9/topic/com.ibm.db2.udb.admin.doc/doc/r0023461.htm ).

In particular, `RANK()` and `DENSE_RANK()` are not allowed.

## Regarding schemas ##

Every object in the database belongs to a schema, which works like a namespace. If you share your database with your group partner, this can lead to problems. See the guide on [Using Schemas in DB2](Schemas).

For the email worksheet, the most reasonable option is to **not use any schema references**! Using any **explicit** schema declaration or prefix other than EMAIL (which is what we use internally in PRISE) will cause your solution to throw an exception. Therefore, we recommend each member of your group to load the data independently and write queries without any schema prefix.

## Error with page size #

If your query for the most common letter gives out the following error:

```
DB2 SQL error: SQLCODE: -1585, SQLSTATE: 54048 (SCI94737) 
```

This is usually caused by the `LEFT()` scalar function. Just replace it with the more general `SUBSTR()` and it should work.

## Exercise 1.8: Clarification on the FROM column ##

Contrary to what is indicated in PRISE, the `FROM` column in the result table is not supposed to retrieve the sender's nickname (not to mention there could be more than one nickname per email address), but it has to return the username of the sender's email address. Therefore, once you determined which emails belong to the corresponding thread, there is no need to perform further join operations with the `USER` table!

## Problems with non-terminating queries ##

Recursive queries, like the ones you need in exercises 2.3 and 3, sometimes (i.e., when done incorrectly) cause an infinite loop which will keep the little submission window open indefinitely. In this case, opening another submission in a different browser tab will not do anything for you, because your process is still running on Lara. All you can do in this case is ask us to manually stop your transactions.

Therefore, please keep in mind what we mentioned in the kick-off meeting: Always develop your solutions locally and use PRISE for submission only! If you get into an infinite loop in your own instance, you can simply log into Lara using SSH and type the command:

```
db2 force application all
```

This will abort all running transactions.

**Update:** Submitting non-terminating queries should not lead to problems anymore. The little submission dialog will stay open for about one minute, and will eventually close with a timeout error message. So be patient und don't close the browser tab or reload the page while in this state. Nevertheless, this doesn't affect the above-mentioned statement to always test your solutions locally before submitting them in PRISE.

## "user" keyword ##

Some queries produce an error like this: 

```
SQL20033N  An expression including "user" does not include a valid scoped reference.  SQLSTATE=428DT
```

Since the *user* is an internal keyword you have to prefix it with the enclosing table name or alias:

* `SELECT u.user FROM use u`
* `SELECT use.user FROM use`

## Name resolution ##

```
SQL0204N <XY_T> is an undefined name name ...
```

or

```
SQL0401N  The data types of the operands for the operation "=" are not compatible.  SQLSTATE=42818
```

DB2 searches the current schema and path to resolve type definitions, tables, etc. These errors likely happen when you are using a schema name different than the default one. You can set the default with:

```
set current schema <schema_name>
set path system path, <schema_name>
```

