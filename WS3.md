[DB Project](Home) / [Worksheet 3 - *"JDBC, Schema metadata, XML Schema"*](WS3)
# Worksheet 3 - *"JDBC, Schema metadata, XML Schema"*

<a name="TOC"></a>
## Table of Contents

- [Setting up your local development](#setup)
- [Scripts for Loading the Database](#scrips)
- [Differences to Worksheet 1](#ws1)
- [Evaluation on PRISE](#evaluation)
- [Tips for Solving Exercises](#tips)
    * [Examples for Mapping Rules](#mapping)
    * [Tips for Exercise 1](#tips1)
    * [Tips for Exercise 2](#tips2)
- [Troubleshooting](#troubleshooting)
    * [Exception on Reading the DB2 Catalog](#exception38553)
    * [Online XSD Validation](#xsdvalidation)

<a name="setup"></a>
## Setting up your local development [⤴](#TOC)

The JAR file [``ws3lib.jar``](../raw/master/ws/schema/ws3lib.jar) contains the interfaces to be implemented, bean classes for schema representation, and a ``Main`` class to test the code. We recommend that you simply unpack this JAR (it is a ZIP file) and import the code as an Eclipse project.

The ``Main`` class we provided is suitable for the dynamic loading of a class given its name. We know this may not be the best option for you (it’s in our TODO :-), so you may want to adapt it to load your implementations directly or to simply write your own ``Main`` class.

<a name="scrips"></a>
## Scripts for Loading the Sample Schemas [⤴](#TOC)

The scripts for creating the ``sample`` schema ([``sample.sql``](../raw/master/ws/schema/sample/sample.sql)), the ``company`` schema ([``company.sql``](../raw/master/ws/schema/company/company.sql)) and the ``company2`` schema ([``company2.sql``](../raw/master/ws/schema/company2/company2.sql)) are available in the directories [``ws/schema/sample``](../tree/master/ws/schema/sample/), [``ws/schema/company``](../tree/master/ws/schema/company/) and [``ws/schema/company2``](../tree/master/ws/schema/company2/) of the repository.

You can use the sample schemas to check the output of your solutions.

If you have not yet cloned the repository, please check [Working with the git repository](Repository).

If you are connected to Lara via SSH, you can use the following commands to create the ``sample``, ``company`` and ``company2`` schemas:

```
db2 CONNECT TO DBGRPxx
db2 -tvf ~/dbprak/ws/schema/sample/sample.sql
db2 -tvf ~/dbprak/ws/schema/company/company.sql
db2 -tvf ~/dbprak/ws/schema/company2/company2.sql
```

This requires that you have cloned the repository into your home folder (e. g. `~`). Make sure that you replace ``DBGRPxx`` with your actual database identifier.

And by executing the above commands, the database objects (e. g. tables, views, etc.) you are working on are all located under a schema with the same name as your user name in Lara. Therefore, you are working on separate database objects from those of your group member.

<a name="ws1"></a>
## Differences to [Worksheet 1](WS1) [⤴](#TOC)

Please note that worksheet 3 does **NOT** deal with object-relational schemas, such as the ``email`` database of worksheet 1. Instead, it only deals with traditional tables with scalar-valued columns and foreign keys. Therefore, your program is not expected to work with the schema of worksheet 1.

<a name="evaluation"></a>
## Evaluation on PRISE [⤴](#TOC)

Your progam will be tested using the following schemas and sample files (available in the directory [``ws/schema``](../tree/master/ws/schema/) of the repository):

- Sample
    * [SQL Schema](../raw/master/ws/schema/sample/sample.sql)
    * [XML Schema](../raw/master/ws/schema/sample/sample.xsd)
    * [Sample document 1](../raw/master/ws/schema/sample/sample1.xml)
    * [Sample document 2](../raw/master/ws/schema/sample/sample2.xml)
- Company
    * [SQL Schema](../raw/master/ws/schema/company/company.sql)
    * [Sample document 1](../raw/master/ws/schema/company/sample1.xml)
    * [Sample document 2](../raw/master/ws/schema/company/sample2.xml)
    * [Sample document 3](../raw/master/ws/schema/company/sample3.xml)
    * [Sample document 4](../raw/master/ws/schema/company/sample4.xml)
    * [Sample document 5](../raw/master/ws/schema/company/sample5.xml)
    * [Sample document 6](../raw/master/ws/schema/company/sample6.xml)
    * [Sample document 7](../raw/master/ws/schema/company/sample7.xml)
- Company 2 (additional ``ADDRESS`` table) 
    * [SQL Schema](../raw/master/ws/schema/company2/company2.sql)
    * [Sample document 1](../raw/master/ws/schema/company2/sample1.xml)
    * [Sample document 2](../raw/master/ws/schema/company2/sample2.xml)
    * [Sample document 3](../raw/master/ws/schema/company2/sample3.xml)
    * [Sample document 4](../raw/master/ws/schema/company2/sample4.xml)
    * [Sample document 5](../raw/master/ws/schema/company2/sample5.xml)
    * [Sample document 6](../raw/master/ws/schema/company2/sample6.xml)
    * [Sample document 7](../raw/master/ws/schema/company2/sample7.xml)

<a name="tips"></a>
## Tips for Solving Exercises [⤴](#TOC)

<a name="mapping"></a>
### Examples for Mapping Rules [⤴](#TOC)

The schemas and sample files above help you understand the mapping rules listed on the worksheet.

First, the rules for mapping data from the ``sample`` schema ([``sample.sql``](../raw/master/ws/schema/sample/sample.sql)). The data in the sample document [``sample1.xml``](../raw/master/ws/schema/sample/sample1.xml) of this schema shows XML instances for the following relational tuples:

- **``ACADEMIC``**

  ``ID``|``FIRST NAME``|``LAST NAME``|``DEGREE``    |``SALARY``
  ------|--------------|-------------|--------------|----------
  4711  |Theo          |Härder       |``NULL``      |``NULL``
  4712  |Stefan        |Deßloch      |Prof. Dr.-Ing.|``NULL``
  4713  |Andreas       |Reuter       |``NULL``      |``NULL``
- **``COURSE``**

  ``CODE``|``TITLE``                                   |``SEMESTER``|``LECTURER``
  --------|--------------------------------------------|------------|------------
  INFOSYS |Informationssysteme                         |20081       |4711      
  DIGIBIB |Digitale Bibliotheken und Content Management|20081       |4712
- **``STUDENT``**

  ``STUDENTNUMBER``|``FIRSTNAME``|``LASTNAME``|``SUPERVISOR``    |``ASSISTANT``
  -----------------|-------------|------------|------------------|----------
  4455             |Frank        |Meyer       |4712              |DIGIBIB
  4456             |Julia        |Hoffmann    |4711              |``NULL``
- **``ATTENDS``**

  ``STUDENT``|``COURSE``|``APPLICATION``
  -----------|----------|------------
  4455       |INFOSYS   |``2008-04-01T08:15:00.000``
  4456       |DIGIBIB   |``2008-04-02T09:03:00.000``

For an example of an XML schema, see the given xsd schema in [``sample.xsd ``](../raw/master/ws/schema/sample/sample.xsd) for the ``sample`` schema. In this example, note how the existence-dependent table ``COURSE`` is placed as a child node of ``ACADEMIC`` and how other foreign key references become the **``ref``** attribute in XML.

<a name="tips1"></a>
### Tips for Exercise 1 [⤴](#TOC)

- The ``length`` attribute of a ``Column`` object is only relevant for columns of type ``CHAR`` and ``VARCHAR``. For all other types, you should simply refrain from calling the method ``setLength (...)``.
- For ``PRIMARY KEY`` columns, you can decide whether you want to mark them as ``UNIQUE`` (since primary keys are always unique). But be sure to distinguish ``PRIMARY KEY`` columns from non-primary-key ``UNIQUE`` columns in exercise 2.
- Don't forget to call ``finalize()`` on the created schema object before returning it. This resolves foreign key references (which are, up to this point, only managed as two ``String`` values for the referenced table and column names). You can then retrieve the referenced column (as an object) by calling ``getReference()`` on the foreign key column.

<a name="tips2"></a>
### Tips for Exercise 2 [⤴](#TOC)

- The method ``getXMLSchema()`` must return a DOM document object. For an example of how to use the DOM library to generate XML documents, see [this tutorial](http://www.mkyong.com/java/how-to-create-xml-file-in-java-dom/).
- The Java documentation for the ``org.w3c.dom`` package can be found [here](https://docs.oracle.com/javase/6/docs/api/org/w3c/dom/package-summary.html).

<a name="troubleshooting"></a>
## Troubleshooting [⤴](#TOC)

Before you proceed on looking for a solution for your problem, please check the wiki pages on [DB2](DB2) and [JDBC](JDBC).

<a name="exception38553"></a>
### Exception on Reading the DB2 Catalog [⤴](#TOC)

If you get an exception (``SQLCODE -443 SQLSTATE 38553``) when reading the DB2 catalog (for example, by calling the ``getTables(...)`` function in JDBC), try the following commands:

```
db2 CONNECT TO DBGRPxx
db2 BIND /home/db2inst1/sqllib/bnd/@db2ubind.lst blocking all grant public
db2 BIND /home/db2inst1/sqllib/bnd/@db2cli.lst blocking all grant public
db2 BIND /home/db2inst1/sqllib/bnd/@db2schema.bnd blocking all grant public
```

This requires that you have cloned the repository into your home folder (e. g. `~`). Make sure that you replace ``DBGRPxx`` with your actual database identifier.

<a name="xsdvalidation"></a>
### Online XSD Validation [⤴](#TOC)

If some of the test cases for Exercise 2 fail and you have no idea how to find and fix the error (since PRISE is not currently showing any helpful details), you should try one of the following online validation tools for XML:

- [http://www.utilities-online.info/xsdvalidation/](http://www.utilities-online.info/xsdvalidation/)
- [http://www.freeformatter.com/xml-validator-xsd.html](http://www.freeformatter.com/xml-validator-xsd.html)

On both pages you can specify an XSD file and an associated XML instance, and it tells you whether the specified XML instance is valid or not. But more importantly, it tells you exactly what constraints are violated in the case of an invalid XML files. The first tool has the additional feature of validating your XSD file, which is useful if you are not sure that your generated XSD file is syntactically correct.

Here is how to use the first tool (the second one behaves very similarly though):

- If not already done, create the ``company2`` schema on your DB2 from the above SQL script.
- Run the main program from the supplied [JAR library](../raw/master/ws/schema/ws3lib.jar) on the ``company2`` schema to print your XSD on the console.
- Copy & paste the generated XSD into the right text box of the web page and click on "Check XSD validity".
- If your XSD has passed the validity test, copy (the contents of) one of the seven sample documents from above into the left text box on the validator page.
- Click "Validate XML against XSD" and compare your results with the expected output given below.

Note that your XSD must find all errors in an XML file! Therefore, pay attention to the exact number of error messages you receive. If these are the exact same errors that your generated XSD produces and PRISE still denies it, please send us an email.

- Expected result for [sample1.xml](../raw/master/ws/schema/company2/sample1.xml)

  ```
  The XML is Well Formed and Valid.
  ```
- Expected result for [sample2.xml](../raw/master/ws/schema/company2/sample2.xml)

  ```
  Not valid.
  Error - Line 9, 14: org.xml.sax.SAXParseException; lineNumber: 9; columnNumber: 14; cvc-complex-type.2.4.a: Invalid content was found starting with element 'lastname'. One of '{firstname}' is expected.
  Error - Line 12, 13: org.xml.sax.SAXParseException; lineNumber: 12; columnNumber: 13; cvc-complex-type.4: Attribute 'id' must appear on element 'employee'.
  Error - Line 15, 14: org.xml.sax.SAXParseException; lineNumber: 15; columnNumber: 14; Identity Constraint error (cvc-identity-constraint.4.2.1):  element "company2" has a key with no value.

  ```
- Expected result for [sample3.xml](../raw/master/ws/schema/company2/sample3.xml)

  ```
  Not valid.
  Error - Line 11, 14: org.xml.sax.SAXParseException; lineNumber: 11; columnNumber: 14; cvc-complex-type.2.4.a: Invalid content was found starting with element 'nickname'. One of '{mainproject, address}' is expected.
  Error - Line 14, 30: org.xml.sax.SAXParseException; lineNumber: 14; columnNumber: 30; cvc-complex-type.3.2.2: Attribute 'age' is not allowed to appear in element 'employee'.
  Error - Line 22, 9: org.xml.sax.SAXParseException; lineNumber: 22; columnNumber: 9; cvc-complex-type.2.4.a: Invalid content was found starting with element 'name'. One of '{locationcode}' is expected.
  ```
- Expected result for [sample4.xml](../raw/master/ws/schema/company2/sample4.xml)

  ```
  Not valid.
  Error - Line 57, 12: org.xml.sax.SAXParseException; lineNumber: 57; columnNumber: 12; Key 'workinProjectRef' with value '9999' not found for identity constraint of element 'company2'.
  Error - Line 57, 12: org.xml.sax.SAXParseException; lineNumber: 57; columnNumber: 12; Key 'workinMemberRef' with value '9999' not found for identity constraint of element 'company2'.
  Error - Line 57, 12: org.xml.sax.SAXParseException; lineNumber: 57; columnNumber: 12; Key 'projectLocationRef' with value '9999' not found for identity constraint of element 'company2'.
  Error - Line 57, 12: org.xml.sax.SAXParseException; lineNumber: 57; columnNumber: 12; Key 'employeeMainprojectRef' with value '9999' not found for identity constraint of element 'company2'.
  ```
- Expected result for [sample5.xml](../raw/master/ws/schema/company2/sample5.xml)

  ```
  Not valid.
  Error - Line 11, 35: org.xml.sax.SAXParseException; lineNumber: 11; columnNumber: 35; Duplicate unique value [CSI] declared for identity constraint of element "company2".
  ```
- Expected result for [sample6.xml](../raw/master/ws/schema/company2/sample6.xml)

  ```
  Not valid.
  Error - Line 27, 21: org.xml.sax.SAXParseException; lineNumber: 27; columnNumber: 21; Duplicate key value [11] declared for identity constraint of element "company2".
  Error - Line 31, 22: org.xml.sax.SAXParseException; lineNumber: 31; columnNumber: 22; Duplicate key value [201] declared for identity constraint of element "company2".
  Error - Line 43, 21: org.xml.sax.SAXParseException; lineNumber: 43; columnNumber: 21; Duplicate key value [10] declared for identity constraint of element "company2".
  Error - Line 47, 22: org.xml.sax.SAXParseException; lineNumber: 47; columnNumber: 22; Duplicate key value [200] declared for identity constraint of element "company2".
  Error - Line 61, 21: org.xml.sax.SAXParseException; lineNumber: 61; columnNumber: 21; Duplicate key value [3434] declared for identity constraint of element "company2".

  ```
- Expected result for [sample7.xml](../raw/master/ws/schema/company2/sample7.xml)

  ```
  Not valid.
  Error - Line 13, 29: org.xml.sax.SAXParseException; lineNumber: 13; columnNumber: 29; cvc-datatype-valid.1.2.1: 'notANumber' is not a valid value for 'integer'.
  Error - Line 13, 29: org.xml.sax.SAXParseException; lineNumber: 13; columnNumber: 29; cvc-attribute.3: The value 'notANumber' of attribute 'id' on element 'employee' is not valid with respect to its type, 'employeeIdType'.
  Error - Line 26, 39: org.xml.sax.SAXParseException; lineNumber: 26; columnNumber: 39; cvc-maxLength-valid: Value 'TOOLONG' with length = '7' is not facet-valid with respect to maxLength '3' for type 'departmentLocationcodeType'.
  Error - Line 26, 39: org.xml.sax.SAXParseException; lineNumber: 26; columnNumber: 39; cvc-type.3.1.3: The value 'TOOLONG' of element 'locationcode' is not valid.
  Error - Line 40, 41: org.xml.sax.SAXParseException; lineNumber: 40; columnNumber: 41; cvc-datatype-valid.1.2.1: '30. November 2008' is not a valid value for 'date'.
  Error - Line 40, 41: org.xml.sax.SAXParseException; lineNumber: 40; columnNumber: 41; cvc-type.3.1.3: The value '30. November 2008' of element 'deadline' is not valid.
  Error - Line 44, 130: org.xml.sax.SAXParseException; lineNumber: 44; columnNumber: 130; cvc-maxLength-valid: Value 'The name of this project is too long; Our schema allows only projects with a maximum name length of 90 characters.' with length = '114' is not facet-valid with respect to maxLength '90' for type 'projectNameType'.
  Error - Line 44, 130: org.xml.sax.SAXParseException; lineNumber: 44; columnNumber: 130; cvc-type.3.1.3: The value 'The name of this project is too long; Our schema allows only projects with a maximum name length of 90 characters.' of element 'name' is not valid.

  ```
