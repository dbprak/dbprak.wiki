[DB Project](Home) / [JDBC](JDBC)
# JDBC

This course requires that you are familiar with JDBC, which is taught in many lectures in our department. Check out [this tutorial](http://docs.oracle.com/javase/tutorial/jdbc) for an excellent introduction.

<a name="TOC"></a>
## Table of Contents

- [DB2 Driver](#db2driver)
- [Application Server Configuration](#applicationserver)

<a name="db2driver"></a>
## DB2 Driver [⤴](#TOC)

IBM provides various [JDBC driver](http://www-01.ibm.com/support/docview.wss?uid=swg21363866) versions for DB2. The best choice for our practical course is the so-called [IBM DB2 Driver for JDBC and SQLJ](http://publib.boulder.ibm.com/infocenter/db2luw/v9/index.jsp?topic=%2Fcom.ibm.db2.udb.apdv.java.doc%2Fdoc%2Fcjvsjbas.htm), with the classes:

```
com.ibm.db2.jcc.DB2Driver
com.ibm.db2.jcc.DB2SimpleDataSource</code>
```

Note, however, that you should never use these classes directly, relying instead on the standard JDBC interfaces.

This driver uses URLs of the form `jdbc:db2://server:port/database` and establishes a TCP connection to the database server. If you are connecting from your own machine, make sure to setup the [SSH tunnel](SSH) correctly and use `localhost` as the server address.

To use this driver, you need the following libraries in the [Classpath](http://java.sun.com/j2se/1.5.0/docs/tooldocs/#general) of your program: (IBM DB2 Driver for JDBC and SQLJ)

- [``db2jcc.jar``](../raw/master/libs/db2jcc.jar)
- [``db2jcc_license_cu.jar``](../raw/master/libs/db2jcc_license_cu.jar)

These are available in the repository in the [``libs``](../tree/master/libs/) folder.

<a name="applicationserver"></a>
## Application Server Configuration [⤴](#TOC)

The recommended way of letting an application server instance access the JDBC driver, is copying (or symbolic linking) the two JARs into the directory ``<DOMAIN>/lib/`` in your domain directory ``<DOMAIN>`` of the application server. (You chose for yourself where this is located during the creation of the domain.) Note, that you may have to restart your application server. For your production servers, we have already installed the JDBC driver in this way. 

The JDBC connection for the application server is provided via JNDI. Therefore you have to create a new pool as follows:

On the admin interface via : "Application Server" -> "Resources" -> "JDBC" -> "Connection Pools"
  
create a new pool:

```
  Required Field Name: <poolname>
  Resource Type: javax.sql.ConnectionPoolDataSource
  Database Vendor: DB2
```

confirm with "NEXT".
Now you have to adjust the entry of the datasource classname:

```
  Datasource Classname: com.ibm.db2.jcc.DB2ConnectionPoolDataSource
```

Furthermore there are more properties to be adjusted beneath of that:

```
  user: <username>
  password: <password>
  databaseName: <DBNAME> (e.g. DBGRPXX)
  serverName: localhost
```

and new:

```
  driverType: 4
  portNumber: <SVCENAME> of your instance
  currentSchema: <yourschema>
```

After this you have to create a new JDBC resource:
Choose your JNDI name for your resource, e.g., `jdbc/<poolname>`
and select this pool from the select box.

The SVCNAME parameter can be retrieved by having a look at your dbm configuration, therefore use the command:

```
   db2 get dbm config | grep SVCENAME
```

More information concerning the DB2 driver is available [here](http://publib.boulder.ibm.com/infocenter/db2luw/v9/index.jsp?topic=/com.ibm.db2.udb.apdv.java.doc/doc/rjvdsprp.htm).

