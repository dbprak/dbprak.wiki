# Loading Your Database
The scripts to create the email schema and populate it with sample data are available in the following directory on Lara:

```
/dbprak/share/ws2
```
So, when your are connected to Lara via SSH, you can use the following commands to create and populate the email database:

```
db2 connect to DBGRPxx
db2 -tvf /dbprak/share/ws2/schema.sql
db2 -tvf /dbprak/share/ws2/data.sql
```
The SQL script `data.sql` contains the stocks and orders used for evaluation.

**Hint:** Read through the script to understand which stock corresponds to which rule, and how the prices are calculated.

Make sure you replace DBGRPxx with your actual database identifier.

And by running above commands, the database objects (e.g. tables, views, etc.) you are working on are all under the schema with the same name as your username in lara. Therefore, everyone is working on separate database objects from your group member’s.

# Documentation
- [RedBook on Stored Procedures, Triggers, and Functions](http://www.redbooks.ibm.com/abstracts/sg246503.html?Open)
- [Tutorial on DB2 Triggers](http://www.ibm.com/developerworks/data/library/techarticle/0308bhogal/0308bhogal.html)
- [Tutorial on `INSTEAD OF` triggers](https://www.ibm.com/developerworks/data/library/techarticle/0210rielau/0210rielau.html)
- [`CREATE TRIGGER` reference](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s2e90.pdf#page=468)
- [`CREATE VIEW` reference](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s2e90.pdf#page=511)
- [`CREATE PROCEDURE` reference](http://public.dhe.ibm.com/ps/products/db2/info/vr9/pdf/letter/en_US/db2s2e90.pdf#page=339)

# Working With SQL Scripts
In this worksheet, you will be developing **SQL scripts** instead of individual queries.

You will write procedural code in SQL, as opposed to the declarative nature of queries you used in the course so far.

Important concepts to understand and get accustomed to are:

- Variable assignment and reference
- Conditional statements: `IF` and `CASE`
- Loop statements: `FOR`, `WHILE`, `LOOP`, and `REPEAT`
- Working with cursors
- Types of parameters and return values in procedures
- Types of triggers
- Granularity of triggers

# Statement Terminator
An important practical issue is the definition of a satement terminator. Creating a procedure or trigger is done with the corresponding `CREATE` statements. The procedural code inside it, however, will also contain individual statements. These can be thought of as “inner” or “lower level” statements. In order to distinguish syntactically between the two levels of statements, they must use different terminator characters.

Our convention is to use the `@` symbol for outer statements, in this case the `CREATE` statement, and the traditional semicolon (`;`) in the inner statements of the procedural code. Depending on the tool you are using, there are different workarounds to make the semicolon work inside SQL procedural code.

- **DBeaver**: Select the `CREATE PROCEDURE`/`TRIGGER` statement (without the outer statement terminator `@`) in the text editor, right-click and choose “Execute SQL Statement”. As a result, the selected text will be executed as one SQL statement (even if it contains semicolons).
- **Eclipse**: It seems Eclipse’s integrated Data Source Explorer is unable to run SQL scripts which contain semicolons because it will always recognize it as “outer” statement terminators. For this reason, we provide a handy utility to run your fancy `CREATE PROCEDURE` or `CREATE TRIGGER` statements: [db2script](db2script)
- **Netbeans**: When you use Netbeans, you can use the `DELIMITER` Statement to define the delimiter:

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

# Invalid Inserts Performed on Exercise 2
Below is the list of invalid queries that are executed on PRISE to test if your trigger captures all rules. It is a list of strings which are appended to

```
INSERT INTO Account_V(trader, stock, call_amount, call_limit, put_amount, put_limit)
     VALUES 
```
to build the final query string. The queries correspond to test cases 3 to 14, in order.

3. Trader 10 tries to sell 151 shares (1 more than what he has) of Facebook for $23:
   ```
   (10, 'Facebook', 0, 0, 151, 23)
   ```
4. Trader 10 tries to sell shares Microsoft, which he do not have:
   ```
   (10, 'Microsoft', 0, 0, 10, 34)
   ```
5. Trader 11 tries to buy 29412 shares (just 1 more than what his $1000000 balance allows) of Microsoft at $34:
   ```
   (11, 'Microsoft', 29412, 34, 0, 0)
   ```
6. Trader 8 tries to buy 112581 shares (just 1 more than what his *final* balance of $3827720 allows) of Microsoft at $34:
   ```
   (8, 'Microsoft', 112581, 34, 0, 0)
   ```
7. Trader 8 tries to buy Oracle, for which he already has a call order:
   ```
   (8, 'Microsoft', 112581, 34, 0, 0)
   ```
8. Empty order:
   ```
   (8, 'Oracle', 10, 34, 0, 0)
   ```
9. Negative amount:
   ```
   (11, 'Microsoft', -10, 34, 0, 0)
   ```
10. Negative limit:
   ```
   (11, 'Microsoft', 10, -34, 0, 0)
   ```
11. Both put and call amounts set:
   ```
   (11, 'Microsoft', 10, 34, 5, 34)
   ```
12. Limit 0 but amount > 0:
   ```
   (11, 'Microsoft', 10, 0, 0, 0)
   ```
13. Amount 0 but limit > 0:
   ```
   (10, 'Facebook', 0, 0, 0, 34)
   ```
14. Insert invalid column `amount`:
   ```
   (1, 'Microsoft', 150, 10000, 34, 0, 0)
   ```

# Expected Result for `calculate_prices` Procedure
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

# Expected Result for `trade` Procedure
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

# Common problems
## Syntax Error on `DECLARE CURSOR`
If you are using declared cursors and get the following error:

```
SQL0104N  An unexpected token "<cursor declaration>" was found following "".
Expected tokens may include:  "<SQL statement>".  LINE NUMBER=11.
SQLSTATE=42601
```
It is usually caused by having variable assignments (`SET`) before declaring a cursor. Apparently, all `DECLARE CURSOR` statements must come before any `SET` statement. This means that your cursor can only refer to variables which are known to be constant (variables declared with a `DEFAULT` clause or procedure arguments), even if you `SET` a variable not used by the cursor.

This is probably done to avoid weird behavior. For example, what happens if you change a variable on which the cursor depends while iterating over that same cursor? To avoid such problems, I guess DB2 just forbids it syntactically.

To fix that, you probably need to use more general `WHILE` loops, or, if you are trying to use nested loops, re-evaluate the need for an inner loop. Looping over a cursor sometimes can be replaced by a single `SELECT` statement. For example, to calculate an average of values in a table, it is much better to do this:

```
SET average = SELECT AVG(value) FROM table;
```

… than iterating over the table and adding the value to compute the average at the end. The example may seem extreme, but it shows how some complex loops can be replaced by elegant queries sometimes.
