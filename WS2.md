[DB Project](Home) / [Worksheet 2 - *"Views, Triggers, and Stored Procedures"*](WS2)
# Worksheet 2 - *"Views, Triggers, and Stored Procedures"*

<a name="TOC"></a>
## Table of Contents

- [Scripts for Loading the Database](#scrips)
- [Concepts and Documentation](#concepts)
    * [DB2 Documentation](#db2)
    * [Working with SQL Scripts](#sqlscripts)
    * [Statement Terminator](#terminator)
- [Evaluation on PRISE](#evaluation)
    * [Invalid Inserts Performed on Exercise 2](#inserts2)
    * [Expected Result for Exercise 3](#expected3)
    * [Expected Result for Exercise 4](#expected4)
- [Troubleshooting](#troubleshooting)
    * [Syntax Error on ``DECLARE CURSOR``](#declarecursor)

<a name="scrips"></a>
## Scripts for Loading the Database [⤴](#TOC)

The scripts for creating the ``kse`` schema ([``schema.sql``](../raw/master/ws/kse/schema.sql)) and populating it with sample data ([``data.sql``](../raw/master/ws/kse/data.sql)) are available in the directory [``ws/kse``](../tree/master/ws/kse/) of the repository. The script for deleting the schema ([``drop.sql``](../raw/master/ws/kse/drop.sql)) is also available there.

If you have not yet cloned the repository, please check [Working with the Git repository](Repository).

If you are connected to Lara via SSH, you can use the following commands to create and populate the ``kse`` database:

```
db2 CONNECT TO DBGRPxx
db2 -tvf ~/dbprak/ws/kse/schema.sql
db2 -tvf ~/dbprak/ws/kse/data.sql
```

This requires that you have cloned the repository into your home folder (e. g. `~`). Make sure that you replace ``DBGRPxx`` with your actual database identifier.

And by executing the above commands, the database objects (e. g. tables, views, etc.) you are working on are all located under a schema with the same name as your user name in Lara. Therefore, you are working on separate database objects from those of your group member.

**Hint:** Read through the script to understand which stock corresponds to which rule and how the prices are calculated.

<a name="concepts"></a>
## Concepts and Documentation [⤴](#TOC)

<a name="db2"></a>
### DB2 Documentation [⤴](#TOC)

- [RedBook on External Procedures, Triggers, and User-Defined Functions](https://www.redbooks.ibm.com/redbooks/pdfs/sg246503.pdf)
- [Creating Your First Trigger in DB2 Universal Database](http://www.ibm.com/developerworks/data/library/techarticle/0308bhogal/0308bhogal.html)
- [`INSTEAD OF` Triggers - All Views are Updatable!](https://www.ibm.com/developerworks/data/library/techarticle/0210rielau/0210rielau.html)
- [`CREATE TRIGGER` *reference* [page 454]](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s2e90.pdf#page=468)
- [`CREATE VIEW` *reference* [page 497]](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s2e90.pdf#page=511)
- [`CREATE PROCEDURE` *reference* [page 325]](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s2e90.pdf#page=339)

<a name="sqlscripts"></a>
### Working with SQL Scripts [⤴](#TOC)

For this worksheet, you develop **SQL scripts** instead of single queries.

You will write procedural code in SQL, as opposed to the declarative nature of queries you have used in the course so far.

Important concepts to understand and get accustomed to are:

- Variable assignment and reference
- Conditional statements: ``IF`` and ``CASE``
- Loop statements: ``FOR``, ``WHILE``, ``LOOP``, and ``REPEAT``
- Working with cursors
- Types of parameters and return values in procedures
- Types of triggers
- Granularity of triggers

<a name="terminator"></a>
### Statement Terminator [⤴](#TOC)

An important practical issue is the definition of a statement terminator. A procedure or trigger is created using the corresponding ``CREATE`` statements. However, the procedural code contained therein will also contain individual statements. These can be considered as "inner" or "lower level" statements. To be able to distinguish syntactically between the two levels of statements, you must use different terminator characters.

Our convention is to use the ``@`` symbol for outer statements, in this case the ``CREATE`` statement, and the traditional semicolon (``;``) in the inner statements of the procedural code. Depending on which tool you use, there are different workarounds to get the semicolon working inside SQL procedural code.

- **DBeaver**: Select the ``CREATE PROCEDURE``/``TRIGGER`` statement (without the outer statement terminator ``@``) in the text editor, right-click and select “Execute SQL Statement”. This executes the selected text as an SQL statement (even if it contains semicolons).
- **Eclipse**: It seems that Eclipse's built-in Data Source Explorer cannot execute SQL scripts that contain semicolons, since it always recognizes them as "outer" statement terminators. For this reason, we provide you with a handy utility that allows you to execute your fancy ``CREATE PROCEDURE`` or ``CREATE TRIGGER`` statements: [db2script](db2script. md)
- **Netbeans**: If you are using Netbeans, you can use the ``DELIMITER`` statement to define the delimiter:

```
DELIMITER @
CREATE FUNCTION ADD (a INTEGER, b INTEGER)
  RETURNS INTEGER LANGUAGE SQL
  BEGIN ATOMIC
    DECLARE result INTEGER;
    SET result = a + b;
    RETURN result;
  END
```

<a name="evaluation"></a>
## Evaluation on PRISE [⤴](#TOC)

<a name="inserts2"></a>
### Invalid Inserts Performed on Exercise 2 [⤴](#TOC)

Below is the list of invalid queries that are executed on PRISE to test whether your trigger captures all rules. The queries correspond to test cases 3 to 14, in order:

<!--- As of 2018-02-27, the Markdown engine used on bitbucket.org doesn't support ordered lists starting from numbers different from 1! -->
<ol start="3">
    <li>
        <p>Trader 10 tries to sell 151 shares (1 more than what he or she has) of Facebook for $23:</p>
        <pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (10, 'Facebook', 0, 0, 151, 23)</code></pre>
    </li>
    <li>
        <p>Trader 10 tries to sell shares of Microsoft, which he or she does not have:</p>
        <pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (10, 'Microsoft', 0, 0, 10, 34)</code></pre>
    </li>
    <li>
        <p>Trader 11 tries to buy 29412 shares (just 1 more than what his or her $1000000 balance allows) of Microsoft at $34:</p>
        <pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (11, 'Microsoft', 29412, 34, 0, 0)</code></pre>
    </li>
    <li>
        <p>Trader 8 tries to buy 112581 shares (just 1 more than what his or her <em>final</em> balance of $3827720 allows) of Microsoft at $34:</p>
        <pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (8, 'Microsoft', 112581, 34, 0, 0)</code></pre>
    </li>
    <li>
        <p>Trader 8 tries to buy shares of Oracle, for which he already has a call order:</p>
        <pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (8, 'Oracle', 10, 34, 0, 0)</code></pre>
    </li>
    <li>
        <p>Empty order:</p>
        <pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (11, 'Microsoft', 0, 0, 0, 0)</code></pre>
    </li>
    <li>
        <p>Negative amount:</p>
        <pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (11, 'Microsoft', -10, 34, 0, 0)</code></pre>
    </li>
    <li>
        <p>Negative limit:</p>
		<pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (11, 'Microsoft', 10, -34, 0, 0)</code></pre>
    </li>
    <li>
        <p>Both put and call amounts set:</p>
		<pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (11, 'Microsoft', 10, 34, 5, 34)</code></pre>
    </li>
    <li>
        <p>Limit 0 but amount &gt; 0:</p>
		<pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (11, 'Microsoft', 10, 0, 0, 0)</code></pre>
    </li>
    <li>
        <p>Amount 0 but limit &gt; 0:</p>
		<pre><code>INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
       VALUES (10, 'Facebook', 0, 0, 0, 34)</code></pre>
    </li>
    <li>
        <p>Insert invalid column <code>amount</code>:</p>
		<pre><code>INSERT INTO Account_V(trader, stock, amount, call_amount, call_limit, put_amount, put_limit)
       VALUES (1, 'Microsoft', 150, 10000, 34, 0, 0)</code></pre>
    </li>
</ol>

<a name="expected3"></a>
### Expected Result for Exercise 3 [⤴](#TOC)

M_STOCK             |M_PRICE    
--------------------|-----------
AMD                 |        171
Amazon              |        262
Apple               |        443
Cisco               |         25
Dell                |         35
Facebook            |         24
Google              |        872
HP                  |         15
IBM                 |        629
Intel               |         23
Microsoft           |         34
NVIDIA              |         14
Oracle              |         36
SAP                 |         53
Yahoo!              |         25

<a name="expected4"></a>
### Expected Result for Exercise 4 [⤴](#TOC)

T_NAME                   |T_BALANCE  
-------------------------|-----------
TRADER0                  |     208920
TRADER1                  |     178680
TRADER2                  |     193820
TRADER3                  |     161180
TRADER4                  |       8600
TRADER5                  |     887800
TRADER6                  |    1821800
TRADER7                  |    2733680
TRADER8                  |    3827720
TRADER9                  |    4992800

<a name="troubleshooting"></a>
## Troubleshooting [⤴](#TOC)

Before you proceed on looking for a solution for your problem, please check the wiki page on [DB2](DB2).

<a name="declarecursor"></a>
### Syntax Error on ``DECLARE CURSOR`` [⤴](#TOC)

If you use declared cursors and get the following error message:

```
SQL0104N  An unexpected token "<cursor declaration>" was found following "".
Expected tokens may include:  "<SQL statement>".  LINE NUMBER=11.
SQLSTATE=42601
```

It is usually caused by making variable assignments (``SET``) before declaring a cursor. Apparently, all ``DECLARE CURSOR`` statements must precede each ``SET`` statement. This means that your cursor can only refer to variables that are known to be constant (variables declared with a ``DEFAULT`` clause or procedure arguments), even if you ``SET`` a variable not used by the cursor.

This is probably done to avoid strange behavior. For example, what happens if you change a variable on which the cursor depends while iterating over the same cursor? To avoid such problems, I guess DB2 just forbids it syntactically.

To fix this, you probably need to use more general ``WHILE`` loops or, if you are trying to use nested loops, re-evaluate the need for an inner loop. The looping over a cursor can sometimes be replaced by a single ``SELECT`` statement. For example, to calculate an average value of values in a table, it is much better to do this:

```
SET average = SELECT AVG(value) FROM table;
```

... than to iterate over the table and add the value to calculate the average at the end. The example may seem extreme, but it shows how some complex loops can sometimes be replaced by elegant queries.