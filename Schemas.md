[DB Project](Home) / [Using Schemas in DB2](Schemas)
# Using Schemas in DB2

In DB2, every object you create (table, function, etc.) belongs to a schema, which can be compared to a namespace. If you don't specify an absolute name for an object (like ``MYTABLE`` instead of ``MYSCHEMA.MYTABLE``), then DB2 assumes you are working in your "default" or "current" schema. If not changed explicitly, your current schema will be your username. ``CREATE TABLE MYTABLE ...`` will hence create a table named ``USERXY.MYTABLE``. Same rules apply for all sort of SQL statements (like ``SELECT`` queries). By default, ``SELECT * FROM MYTABLE`` selects all tuples from the table ``USERXY.MYTABLE``.

So why should you care? Since you and your partner work on the same database, you will have different default schemas by default (i.e., your usernames). For instance, your partner may run a query ``SELECT * FROM MYTABLE`` and get the expected result, but in your case, DB2 will not find the table ``MYTABLE``. This is because it only exists in your partner's schema, and not in yours.

There are a couple of strategies to deal with this problem:

1. Don't use any schema identifiers when creating tables, selecting tuples, etc. As a result, you will always work in your "username schema" and therefore separated from your partner's data.

2. Always use **absolute schema identifiers**! Whenever you ``CREATE`` or ``SELECT ... FROM`` a table, write ``SCHEMANAME.TABLENAME`` instead of only ``TABLENAME``. However, the submission system PRISE expects your solution to be either "schema-less", or to use a specific schema name for each worksheet (e.g. ``EMAIL`` for [worksheet 1](WS1)). Read the wiki page for the corresponding worksheet to find out which schema name is required for which worksheet if you decide to use absolute schema identifiers in your solution.

3. (For people using DBeaver) Once you connected to your database, you can simply select your default schema by right-clicking a schema in the "Database Navigator" and select "Set Active". If your target schema does not exist yet, right-clicking "Schemas" and choosing "Create New Schema" does the trick.

    However, you will still notice difficulties invoking functions which are located in a custom schema. The reason is that function names (and user defined types as well) are resolved differently than objects like tables or views. There is a workaround for this issue in DBeaver though. Right-click your database connection in the "Database Navigator" and select "Edit Connection". Under "Driver Properties", right-click "User Properties" and add a new property with the name **currentFunctionPath**. Afterwards, set the value to ``SYSTEM PATH,MYSCHEMA1,MYSCHEMA2`` and so on. ```SYSTEM PATH`` makes sure that the default DB2 functions are found without any schema prefix, while ``MYSCHEMA1`` and ``MYSCHEMA2`` are examples for custom schemas where you have placed some functions. For the first worksheet, for instance, you might use the function path ``SYSTEM PATH,EMAIL``.

4. Programmatically define the current schema and the function path for each SQL script you submit.

``````
SET SCHEMA = CUSTOM_SCHEMA_NAME;
SET PATH = SYSTEM PATH, CUSTOM_SCHEMA_NAME;
``````

Note the semicolon to separate different statements. By running these two commands prior to the actual query you are designing, DB2 knows how to resolve unqualified table (and function) names. Evidently, the disadvantage of this approach is the overhead of including these two statements in every SQL script you create.

**Check the [worksheet](WS1) [specific](WS2) [wiki](WS3) [pages](WS4) to find out which option is preferred for which worksheet!**
