[DB Project](Home) / [Worksheet 4 - *"JSON API for Online Shopping"*](WS4)
# Worksheet 4 - *"JSON API for Online Shopping"*

<a name="TOC"></a>
## Table of Contents

- [Setting up your local development](#setup)
    * [Prepare Eclipse](#eclipse)
    * [Prepare JBoss](#jboss)
    * [Test the Project Stub](#teststub)
    * [Hints for Non-VM-Users](#nonvm)
- [Servlet Specifications](#servlets)
- [Evaluation on PRISE](#evaluation)
    * [Larazon Sample Data](#sampledata)
    * [Larazon Sample Workload for Exercise 4](#sampleworkload4)
- [Tips for Solving Exercises](#tips)
    * [Schema Recommendation](#schemarecommendation)
    * [Third-Party Libraries](#jackson)
    * [DB-Related Remarks](#dbremarks)
    * [Implementation and Submission Remarks](#implementationsubmission)

<a name="setup"></a>
## Setting up your local development [⤴](#TOC)

For the Larazon project we have prepared an Eclipse template ([larazon-template.zip](../raw/master/ws/larazon/larazon-template.zip)) that is available in the directory [ws/larazon](../tree/master/ws/larazon/) of the repository.

If you are using our VM image, it takes a few minutes to prepare everything (Eclipse, JBoss, etc.) for this worksheet and finally start coding servlets.

<a name="eclipse"></a>
### Prepare Eclipse [⤴](#TOC)

First, copy the folder ``larazon`` from the zip file into your Eclipse workspace (this is ``/home/student/workspace`` on the VM). Then start Eclipse and import the project we just copied into the workspace by clicking on "File → Import → Existing Projects into Workspace" and selecting the project ``larazon``. If you are working on the VM, you are done. The project should not bother you with unresolved classpath entries or similar.

Otherwise (if there are conflicts that Eclipse does not find the correct JVM or errors like this one), it might be easier to restart the project from scratch and simply copy the source files (and deployment descriptor) from the ZIP file [larazon-template.zip](../raw/master/ws/larazon/larazon-template.zip) to the project directory. In this case, create a new "Dynamic Web Project" (this is a project template included in the Eclipse JEE distribution) and name the new project ``larazon``. Select the "JBoss 7.1 Runtime" as the target runtime and leave everything else as it is. After Eclipse has created the project stub in the workspace, copy only the following folders from the ZIP file to your project folder:

- ``src``
- ``WebContent``
- ``lib-src`` (optional, only if you like source attachments for the Jackson libraries.)

Refresh the project in Eclipse's Project Explorer to correctly detect the copied source files and libraries.

<a name="jboss"></a>
### Prepare JBoss [⤴](#TOC)

The next step is to prepare the JBoss Application Server (which functions as a servlet container during this worksheet). Again, there's not much to do when you're working on the VM, since JBoss is already installed and integrated into Eclipse (so you can start, stop, debug, and stop the server from Eclipse instead of using the command line).

However, we still have to make some manual adjustments in the ``standalone.xml`` file (the central configuration file for JBoss). Therefore, open:

```~/jboss-as-7.1.1.Final/standalone/configuration/standalone.xml```

... with a text editor and search for the configuration ``<datasources>``. As you can see, we have already added a template for the LARAZON data source here. Make sure that you adjust the JDBC URL so that it points correctly to your database by replacing ``DBGRPxx`` with your actual database name (e. g. ``DBGRP03``). Also, replace the two placeholders ``USER`` and ``PASSWD`` in the ``<security>`` section with your ``lara`` credentials. JBoss must be able to establish connections to your database without constantly asking for your password.

**Please do not change the JNDI name of this data source (which is set to ``java:jboss/datasources/LARAZON``)** as this is the name PRISE expects in order to evaluate your solution.

<a name="teststub"></a>
### Test the Project Stub [⤴](#TOC)

After you have done all this, start your SSH tunnel and return to Eclipse. If you have not already done so, switch to the Java EE perspective by clicking the corresponding button in the upper right corner of Eclipse.

You should now be able to see the "Server" tab with a server entry for JBoss (called "JBoss 7.1 Runtime Server") in the bottom Eclipse window. Right-click and start the server. You should see how JBoss prints a lot of log messages in the console (hopefully only INFO messages and no ERRORS). After the server has started, right-click the server entry again and select "Add and Remove". Now you can add the ``larazon`` project to the server. Note how JBoss prints new messages in the console as it tries to deploy the project, and eventually exposing the message:

```Deployed "larazon.war"```

Open a web browser and go to: [http://localhost:8080/larazon/SearchBooks](http://localhost:8080/larazon/SearchBooks)

You should receive an HTTP error with the status code 501 (i. e. ``NOT IMPLEMENTED``). Don't worry about it! This error code only proves that JBoss has successfully deployed the project template (otherwise you will get HTTP error 404 or no response at all). Now it is up to you to provide the servlet implementation. In the end, your servlets will no longer respond with error code 501, but with some meaningful responses.

<a name="nonvm"></a>
### Hints for Non-VM-Users [⤴](#TOC)

(Skip this section if you work on the VM.)

To set up the same software environment on your local PC, you must install the following applications:

- [Eclipse for Java EE Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplersr2)
- [JBoss Application Server 7.1.1 Final](http://download.jboss.org/jbossas/7.1/jboss-as-7.1.1.Final/jboss-as-7.1.1.Final.zip)
- [JBoss Tools](http://tools.jboss.org/downloads/jbosstools/kepler/4.1.2.Final.html) (Eclipse Plugin)
    * Update site for Eclipse Kepler: [http://download.jboss.org/jbosstools/updates/stable/kepler/](http://download.jboss.org/jbosstools/updates/stable/kepler/)
    * Only one feature must be selected: "JBoss Web and Java EE Development → JBossAS Tools"

Eclipse can now be configured to deploy servlet applications on JBoss as the target runtime (in the "Servers" tab). In order to allow JBoss  to establish DB2 connections, the contents of the following ZIP file [``jboss-db2.zip``](../raw/master/ws/larazon/jboss-db2.zip) must be copied to your JBoss installation directory.

Finally, download the [``standalone.xml``](../raw/master/ws/larazon/standalone.xml) template and copy the file to:

```
{JBOSS_INSTALL_DIR}/standalone/configuration/standalone.xml
```

<a name="servlets"></a>
## Servlet Specifications [⤴](#TOC)

For the exact servlet specifications (i. e. what your servlet implementations need to deliver at the end), jump directly to: [Larazon Servlets](Servlets)

<a name="evaluation"></a>
## Evaluation on PRISE [⤴](#TOC)

<a name="sampledata"></a>
### Larazon Sample Data [⤴](#TOC)

For the final validation, it is very important that all your Larazon implementations work on the same set of sample books. However, since we do not know the SQL schema for which you ultimately decide, we cannot provide you with an insert script. Instead, we present the sample set in the same JSON format that your ``SearchBooks`` servlet is supposed to provide:

```
[
   {
      "id":1,
      "title":"Inferno",
      "author":"Dan Brown",
      "price":17.49,
      "isbn":"978-0385537858",
      "publisher":"Doubleday"
   },
   {
      "id":2,
      "title":"Cooked: A Natural History of Transformation",
      "author":"Michael Pollan",
      "price":16.25,
      "isbn":"978-1594204210",
      "publisher":"Penguin Press HC"
   },
   {
      "id":3,
      "title":"The Fault in Our Stars",
      "author":"John Green",
      "price":10.24,
      "isbn":"978-0525478812",
      "publisher":"Dutton Juvenile"
   },
   {
      "id":4,
      "title":"Joyland",
      "author":"Stephen King",
      "price":7.77,
      "isbn":"978-1781162644",
      "publisher":"Hard Case Crime"
   },
   {
      "id":5,
      "title":"The Juicing Bible",
      "author":"Pat Crocker",
      "price":14.1,
      "isbn":"978-0778801818",
      "publisher":"Robert Rose"
   },
   {
      "id":6,
      "title":"Silken Prey",
      "author":"John Sandford",
      "price":15.99,
      "isbn":"978-0399159312",
      "publisher":"Putnam Adult"
   },
   {
      "id":7,
      "title":"12th of Never",
      "author":"James Patterson",
      "price":15.98,
      "isbn":"978-0316210829",
      "publisher":"Little, Brown and Company"
   },
   {
      "id":8,
      "title":"The Hit",
      "author":"David Baldacci",
      "price":16.2,
      "isbn":"978-1455521210",
      "publisher":"Grand Central Publishing"
   },
   {
      "id":9,
      "title":"The 5th Wave",
      "author":"Rick Yancey",
      "price":11.5,
      "isbn":"978-0399162411",
      "publisher":"Putnam Juvenile"
   },
   {
      "id":10,
      "title":"Mom & Me & Mom",
      "author":"Maya Angelou",
      "price":13.56,
      "isbn":"978-1400066117",
      "publisher":"Random House"
   },
   {
      "id":11,
      "title":"Rumsfeld's Rules: Leadership Lessons in Business, Politics, War, and Life",
      "author":"Donald Rumsfeld",
      "price":18.35,
      "isbn":"978-0062272850",
      "publisher":"Broadside Books"
   },
   {
      "id":12,
      "title":"The C++ Programming Language",
      "author":"Bjarne Stroustrup",
      "price":53.68,
      "isbn":"978-0321563842",
      "publisher":"Addison-Wesley Professional"
   }
]
```

And the corresponding book covers:

- [Book 01](../raw/master/ws/larazon/covers/01.jpg)
- [Book 02](../raw/master/ws/larazon/covers/02.jpg)
- [Book 03](../raw/master/ws/larazon/covers/03.jpg)
- [Book 04](../raw/master/ws/larazon/covers/04.jpg)
- [Book 05](../raw/master/ws/larazon/covers/05.jpg)
- [Book 06](../raw/master/ws/larazon/covers/06.jpg)
- [Book 07](../raw/master/ws/larazon/covers/07.jpg)
- [Book 08](../raw/master/ws/larazon/covers/08.jpg)
- [Book 09](../raw/master/ws/larazon/covers/09.jpg)
- [Book 10](../raw/master/ws/larazon/covers/10.jpg)
- [Book 11](../raw/master/ws/larazon/covers/11.jpg)
- [Book 12](../raw/master/ws/larazon/covers/12.jpg)

Again, make sure you have these books in your webshop, because PRISE validates your solution directly on your own database.

Although PRISE will not ask specifically for this, it is a good idea to develop a simple import program in Java that takes the above mentioned JSON file and automatically populates your database with the sample books. It is an ideal application to introduce yourself to Jackson. It also saves you the tedious copy & paste work of manually getting the data into your database.

<a name="sampleworkload4"></a>
### Larazon Sample Workload for Exercise 4 [⤴](#TOC)

Since it would result in unreadable dialog boxes, PRISE does not display the workload of the last exercise if test cases fail. If you want to reconstruct the exact same system state that PRISE creates during validation, you can see what PRISE sends to your server here:

```
Client 0: /ClearStats
Client 0: /ClearOrders
Client 0: /SearchBooks?inferno&brown
Client 0: /SearchBooks?the
Client 0: /SearchBooks?of
Client 0: /AddToCart?id=1
Client 0: /AddToCart?id=8
Client 0: /AddToCart?id=8
Client 0: /EndSession
```

```
Client 1: /SearchBooks?inferno&brown
Client 1: /SearchBooks?the
Client 1: /SearchBooks?king
Client 1: /AddToCart?id=4
Client 1: /AddToCart?id=4
Client 1: /AddToCart?id=4
Client 1: /AddToCart?id=5
Client 1: /AddToCart?id=5
Client 1: /AddToCart?id=5
Client 1: /AddToCart?id=8
Client 1: /OrderCart?firstname=James&lastname=Rivera&email=james.rivera%40domain.com&street=155-4356+Nec+St.&zip=62787&city=Miami&bankCode=84482390&bankAccount=09041798
```

```
Client 2: /SearchBooks?inferno
Client 2: /SearchBooks?the
Client 2: /EndSession
```

```
Client 3: /SearchBooks?inferno&brown
Client 3: /AddToCart?id=1
Client 3: /AddToCart?id=1
Client 3: /AddToCart?id=1
Client 3: /AddToCart?id=4
Client 3: /AddToCart?id=4
Client 3: /AddToCart?id=5
Client 3: /AddToCart?id=12
Client 3: /OrderCart?firstname=Helen&lastname=Foster&email=helen.foster%40domain.com&street=Ap+%23426-3576+Commodo+Av.&zip=72977&city=Philadelphia&bankCode=84029677&bankAccount=57304647
```

```
Client 4: /SearchBooks?inferno&brown
Client 4: /SearchBooks?the
Client 4: /SearchBooks?king
Client 4: /EndSession
```

```
Client 0: /CalcStats
Client 0: /ShowTrackingData
```

```
Client 5: /SearchBooks?inferno&brown
Client 5: /SearchBooks?the
Client 5: /SearchBooks?of
Client 5: /AddToCart?id=1
Client 5: /AddToCart?id=1
Client 5: /AddToCart?id=1
Client 5: /AddToCart?id=1
Client 5: /AddToCart?id=4
Client 5: /OrderCart?firstname=Keane&lastname=Ramos&email=keane.ramos%40domain.com&street=208-4805+Justo+Avenue&zip=25487&city=Anchorage&bankCode=15563178&bankAccount=73916764
```

```
Client 6: /SearchBooks?inferno
Client 6: /SearchBooks?the
Client 6: /AddToCart?id=1
Client 6: /AddToCart?id=5
Client 6: /EndSession
```

```
Client 3: /SearchBooks?inferno&brown
Client 3: /SearchBooks?the
Client 3: /SearchBooks?of
Client 3: /AddToCart?id=4
Client 3: /AddToCart?id=4
Client 3: /AddToCart?id=9
Client 3: /OrderCart?firstname=Helen&lastname=Foster&email=helen.foster%40domain.com&street=Ap+%23426-3576+Commodo+Av.&zip=72977&city=Philadelphia&bankCode=84029677&bankAccount=57304647
```

```
Client 1: /SearchBooks?inferno&brown
Client 1: /SearchBooks?king
Client 1: /AddToCart?id=1
Client 1: /AddToCart?id=1
Client 1: /AddToCart?id=1
Client 1: /AddToCart?id=5
Client 1: /AddToCart?id=12
Client 1: /AddToCart?id=12
Client 1: /OrderCart?firstname=James&lastname=Rivera&email=james.rivera%40domain.com&street=155-4356+Nec+St.&zip=62787&city=Miami&bankCode=84482390&bankAccount=09041798
```

```
Client 7: /SearchBooks?inferno
Client 7: /SearchBooks?the
Client 7: /SearchBooks?king
Client 7: /AddToCart?id=1
Client 7: /AddToCart?id=1
Client 7: /AddToCart?id=4
Client 7: /EndSession
```

```
Client 0: /CalcStats
Client 0: /ShowStats
```

The different client IDs represent different HTTP clients (such as different "browsers") that access your web application.

<a name="tips"></a>
## Tips for Solving Exercises [⤴](#TOC)

<a name="schemarecommendation"></a>
### Schema Recommendation [⤴](#TOC)

Contrary to the other worksheets, where we have recommended that you do not use schema identifiers in your solutions and work on separate schemas altogether, you now **need to work** with your fellow group member **on the same schema** in this worksheet. As you may have noticed when adjusting the [``standalone.xml``](../raw/master/ws/larazon/standalone.xml) file, JBoss provides DB2 connections using ``LARAZON`` as the default schema. We therefore strongly recommend that you put each table (and all views, functions, and so on) in the "LARAZON" schema, e. g. ...

```
CREATE TABLE LARAZON.BOOK ...
```

In your servlet/JDBC code, you can then access this table with ...

```
SELECT * FROM LARAZON.BOOK 
```

... or just ...

```
SELECT * FROM BOOK
```

However, if you decide to create your objects in a schema other than ``LARAZON``, you must use absolute schema identifiers in your JDBC statements.

<a name="jackson"></a>
### Third-Party Libraries [⤴](#TOC)

We strongly recommend that you use the **Jackson** library, which is a very sophisticated library for JSON processing. It simplifies manual JSON creation (look at the ``JsonGenerator`` class to see what it has to offer), but it can also automatically map Java Objects to JSON and vice versa (see ``ObjectMapper`` class for an insight into these high-level features).

Jackson is already included in the [project template](../raw/master/ws/larazon/larazon-template.zip) and can be easily imported and used by your servlets.

Tutorials and documentation can be found here:

- [Jackson Data Processor in N minutes](https://github.com/FasterXML/jackson-databind/#overview)
- [Core part of Jackson Data Processor](https://github.com/FasterXML/jackson-core#overview)
- [Annotations for Jackson Data Processor](https://github.com/FasterXML/jackson-annotations#overview)

Don't underestimate the time this library saves you in the end, although it takes some effort to go through the above tutorials and examples at first. Doing all this manually in a ``StringBuilder`` will drive you crazy! JSON syntax errors, forgotten brackets and many other problems are pre-programmed!

<a name="dbremarks"></a>
### DB-Related Remarks [⤴](#TOC)

- Although you learned how to handle types and typed tables in the previous worksheet, a traditional database schema (with "untyped" tables) is completely sufficient for this worksheet.
- The proper handling of **currency** values (such as book or cart prices) tend to be common pitfall for people! Let me just say at this point: There are discrete/exact data types for numeric values (in DB2: **``INT``**, **``BIGINT``**, **``DECIMAL``**) and there are "unprecise" data types (such as **``REAL``**, **``DOUBLE``**). With discrete data types, you can perform add, subtract and multiply operations without loss of precision, while data types such as ``REAL`` or ``DOUBLE`` are only as accurate as there are bits available. Take a wild guess which class of numerical data types are preferred in "financial" applications such as a bookstore.

<a name="implementationsubmission"></a>
### Implementation and Submission Remarks [⤴](#TOC)

- If JBoss does not properly redeploy the **code changes** you made in Eclipse, open the "Server" tab at the bottom of the Eclipse window, expand the "JBoss 7.1 Runtime Server" entry, right-click your "larazon" deployment and select **"Full Publish"**. This will trigger Eclipse to copy (at least) all changed files to JBoss again before the project is eventually redeployed.
- Always **close your JDBC connections** properly! An application server can only manage a limited number of connections in its connection pool. If the connection is still open after HTTP request processing has been completed, the application server cannot reuse this connection for later requests, but still wastes a slot in the limited connection pool. We therefore recommend that you adhere to the following pattern:

  ```
  con = ds.getConnection();
  try {
      ...
  } finally {
      con.close();
  }
  ```
  
- If you need **additional classes** to solve this worksheet (and you'd certainly want to have some auxiliary bean classes or something like that), put them as ``public static class XY {...}`` in ``larazon.Util``. PRISE does not allow you to upload an unlimited number of Java files, which makes this trick necessary.
- You do not need to upload the same Java file again **if you have not changed the source code since the last upload** of this class. Even if each task provides a text area for the ``larazon.Util`` class, you can leave this field empty. The same applies to ``larazon.statistics.ClearStats``, which can be uploaded for both Exercise 3 (Tracking) and Exercise 4 (Statistics), as this servlet deletes both tracking data and statistical data.
- On the other hand, if you feel the need to modify your solution for Exercise 1 or 2 to make Exercises 3 and 4 work, simply resubmit the former exercises with modified source code. Everything you submit simply overwrites your previous submissions.
- Please do not play around with your servlets or your ``LARAZON`` database **while PRISE validates your submission**, as this will cause the test cases to fail.
- As usual, **be patient during submission**. This worksheet requires quite a lot of steps to validate your solution (file copies, compilation, deployment on our application server, sending a series of HTTP messages back and forth, etc.). The longer this procedure takes, the more likely it is that your submission will actually work, since finding compilation errors (invalid imports, etc.) is only a matter of seconds. However, if nothing seems to happen for longer than, let's say, 2 minutes, I would rather suspect a server error than an ongoing validation.
- The best way to **handle exceptions** in your servlet code is to **throw a ``ServletException``** in the **``catch`` block**. Printing to ``System.out`` or ``System.err`` only makes sense if you have access to the server logs while the approach suggested here also works for your PRISE submissions:
  
  ```
  try {
      ...
  } catch (SQLException e) {
      throw new ServletException(e);
  }
  ```
