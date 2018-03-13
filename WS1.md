[DB Project](Home.md) / [Worksheet 1 - *"SQL Programming and Object-Relational Schemas"*](WS1.md)
# Worksheet 1 - *"SQL Programming and Object-Relational Schemas"*

<a name="TOC"></a>
## Table of Contents

- [Scripts for Loading the Database](#scrips)
- [Additional Files for Exercise 3](#files3)
- [Concepts and Documentation](#concepts)
    * [Object-Relational SQL](#orsql)
    * [Other SQL concepts](#othersql)
- [Troubleshooting](#troubleshooting)
    * [Regarding Schemas](#schemas)
    * [``user`` Keyword](#user)
    * [Name Resolution](#nameresolution)
    * [Exercise 1.3: Error with Page Size](#1.3)
    * [Exercises 1.6 and 1.7: OLAP Functions](#1.6/1.7)
    * [Exercise 1.8: Clarification on the ``FROM`` Column](#1.8)
    * [Exercises 1.8, 2.3 and 3: Problems with Non-Terminating Queries](#1.8/2.3/3)

<a name="scrips"></a>
## Scripts for Loading the Database [⤴](#TOC)

The scripts for creating the ``email`` schema ([``schema.sql``](https://bitbucket.org/dbprak/dbprak/raw/master/ws/email/schema.sql)) and populating it with sample data ([``data.sql``](https://bitbucket.org/dbprak/dbprak/raw/master/ws/email/data.sql)) are available in the directory [``ws/email``](https://bitbucket.org/dbprak/dbprak/raw/master/ws/email/) of the repository. The script for deleting the schema ([``drop.sql``](https://bitbucket.org/dbprak/dbprak/raw/master/ws/email/drop.sql)) is also available there.

If you have not yet cloned the repository, please check [Working with the git repository](Repository.md).

If you are connected to Lara via SSH, you can use the following commands to create and populate the ``email`` database:

```
db2 CONNECT TO DBGRPxx
db2 -tvf ~/dbprak/ws/email/schema.sql
db2 -tvf ~/dbprak/ws/email/data.sql
```

This requires that you have cloned the repository into your home folder (e. g. `~`). Make sure that you replace ``DBGRPxx`` with your actual database identifier.

And by executing the above commands, the database objects (e. g. tables, views, etc.) you are working on are all located under a schema with the same name as your user name in Lara. Therefore, you are working on separate database objects from those of your group member.

<a name="files3"></a>
## Additional Files for Exercise 3 [⤴](#TOC)

To solve exercise 3, you will need the following Java libraries (make sure you include them in the classpath when you develop/test your solution).

The search program is available in the repository under [``ws/email``](https://bitbucket.org/dbprak/dbprak/raw/master/ws/email/):

- [`dbprak.search.jar`](https://bitbucket.org/dbprak/dbprak/raw/master/ws/email/dbprak.search.jar)

The [JDBC](JDBC.md) drivers are also in the repository under [``libs``](https://bitbucket.org/dbprak/dbprak/raw/master/libs/):

- [`db2jcc.jar`](https://bitbucket.org/dbprak/dbprak/raw/master/libs/db2jcc.jar)
- [`db2jcc_license_cu.jar`](https://bitbucket.org/dbprak/dbprak/raw/master/libs/db2jcc_license_cu.jar)

<a name="concepts"></a>
## Concepts and Documentation [⤴](#TOC)

<a name="orsql"></a>
### Object-Relational SQL [⤴](#TOC)

- An excellent reference is the book [*Advanced SQL:1999 - Understanding Object-Relational and Other Advanced Features*](https://www.elsevier.com/books/advanced-sql-1999/melton/978-1-55860-677-7) by *Jim Melton*. You can find it in the CS library under the signature [INF 530/387](https://kplus.ub.uni-kl.de/Record/KLU01-000722832)
- [DB2's object-relational highlights, User-defined structured types and object views in DB2](http://www.ibm.com/developerworks/data/library/techarticle/zeidenstein/0108zeidenstein.html)
- [DB2's object-relational highlights, Store and invoke structured type objects](http://www.ibm.com/developerworks/data/library/techarticle/zeidenstein/0109zeidenstein.html )
- Slides of the lecture [Recent Developments for Data Models](http://wwwlgis.informatik.uni-kl.de/cms/courses/datenmodelle/)

<a name="othersql"></a>
### Other SQL concepts [⤴](#TOC)

* [Common table expressions in `SELECT` statements *reference* [page 548]](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s1e90.pdf#page=570) (required for recursion)
* [Creating a common table expression](https://www.ibm.com/support/knowledgecenter/en/SSEPEK_12.0.0/apsg/src/tpc/db2z_createcte.html) (additional examples)
* [RedBook on External Procedures, Triggers, and User-Defined Functions [page 313]](https://www.redbooks.ibm.com/redbooks/pdfs/sg246503.pdf#page=335) (for Worksheet 1, only the part on user-defined functions is relevant)
* [Functions [page 157]](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s1e90.pdf#page=179)
* [`CREATE FUNCTION` (SQL Scalar, Table, or Row) *reference* [page 272]](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s2e90.pdf#page=286)

<a name="troubleshooting"></a>
## Troubleshooting [⤴](#TOC)

Before you proceed on looking for a solution for your problem, please check the wiki pages on [DB2](DB2.md) and [JDBC](JDBC.md).

<a name="schemas"></a>
### Regarding Schemas [⤴](#TOC)

Each object in the database belongs to a schema that works like a namespace. Sharing your database with your group partner can lead to problems. For more information, see the guide to using schemas in DB2.

Each object in the database belongs to a schema that works like a namespace. Sharing your database with your group partner can lead to problems. For more information, see the guide on [Using Schemas in DB2](Schemas.md).

It is best **not to use schema references** for this worksheet! If you use an **explicit** schema declaration or another prefix as ``email`` (which we use internally in PRISE), your solution will raise an exception. Therefore, we recommend that each member of your group load the data independently and write queries without a schema prefix.

<a name="user"></a>
### ``user`` Keyword [⤴](#TOC)

Some queries return the following error: 

```
SQL20033N  An expression including "user" does not include a valid scoped reference.  SQLSTATE=428DT
```

Since the ``user`` is an internal keyword, you must prefix it with the enclosing table name or alias:

- ``SELECT u.user FROM use u``
- ``SELECT use.user FROM use``

<a name="nameresolution"></a>
### Name Resolution [⤴](#TOC)

DB2 searches the current schema and path to resolve type definitions, tables, and so on. The errors:

```
SQL0204N  <XY_T> is an undefined name. SQLSTATE=42704
SQL0401N  The data types of the operands for the operation "=" are not compatible. SQLSTATE=42818
```

are likely to happen when you are using a schema name other than the default one. You can set the default one with:

```
SET CURRENT SCHEMA <schema_name>
SET PATH SYSTEM PATH, <schema_name>
```

<a name="1.3"></a>
### Exercise 1.3: Error with Page Size [⤴](#TOC)

If your query for exercise 1.3 returns with the following error:

```
DB2 SQL error: SQLCODE: -1585, SQLSTATE: 54048 (SCI94737) 
```

This is usually caused by the scalar function ``LEFT ()``. Just replace it with the more general ``SUBSTR ()`` and it should work.

<a name="1.6/1.7"></a>
### Exercises 1.6 and 1.7: OLAP Functions [⤴](#TOC)

In exercises 1.6 and 1.7 you may not use the OLAP functions. To see what these are, check the [OLAP functions *reference*](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s1e90.pdf#page=216).

In particular, you may not use ``RANK()`` and ``DENSE_RANK()``.

<a name="1.8"></a>
### Exercise 1.8: Clarification on the ``FROM`` Column [⤴](#TOC)

Contrary to what is indicated in PRISE, the ``FROM`` column in the result table is not supposed to retrieve the sender's nickname (not to mention that there may be more than one nickname per email address), but it has to return the username of the sender's email address. Therefore, once you determined which emails belong to the corresponding thread, there is no need to perform further join operations with the ``user`` table!

<a name="1.8/2.3/3"></a>
### Exercises 1.8, 2.3 and 3: Problems with Non-Terminating Queries [⤴](#TOC)

Recursive queries, such as those you need in Exercises 1.8, 2.3 and 3, sometimes (i. e. if they are done incorrectly) result in an infinite loop that keeps the small input window open indefinitely. In this case, opening another submission in a different browser tab won't do anything for you, because your process is still running on Lara. All you can do in this case is to ask us to stop your transactions manually.

So please remember what we mentioned at the kick-off meeting: Always develop your solutions locally and use PRISE only for submission! If you run into an infinite loop in your own instance, you can simply log in to Lara using SSH and enter the following command:

```
db2 FORCE APPLICATION ALL
```

This will abort all running transactions.

**Update:** Submitting non-terminating queries should no longer cause problems. The small submission dialog now remains open for about one minute and will eventually close with a timeout error message. So be patient and do neither close the browser tab nor reload the page while you are in this state. Nevertheless , the above statement of always testing your solutions locally before submitting them to PRISE remains unaffected.
