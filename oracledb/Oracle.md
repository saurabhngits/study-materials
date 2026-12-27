<br /> **Table of Contents** :
>
> *[1. Understanding Tablespace](#understanding_tablespace)* <br />
> *[2. Permanent Tablespace](#permanent_tablespace)* <br />
> *[3. Temporary Tablespace](#temporary_tablespace)* <br />
> *[4. Undo Tablespace](#undo_tablespace)* <br />
> *[5. ALTER Tablespace Statement](#alter_tablespace_statement)* <br />
> *[6. Schema](#schema)* <br />
> *[7. Joins](#joins)* <br />
> *[8. Union in Oracle](#union_in_oracle)* <br />
> *[9. UNION ALL](#union_all)* <br />
> *[10. GROUP BY Clause](#group_by_clause)* <br />
> *[11. Grouping Sets](#grouping_sets)* <br />
> *[12. ROUND](#round)* <br />
> *[13. CEIL](#ceil)* <br />
> *[14. Floor](#floor)* <br />
> *[15. LPAD](#lpad)* <br />
> *[16. RPAD](#rpad)* <br />
> *[17. Date Format](#date_format)* <br />
> *[18. Insert](#insert)* <br />
> *[19. Insert All](#insert_all)* <br />
> *[20. Update](#update)* <br />
> *[21. Delete](#delete)* <br />
> *[22. Truncate Table Statement](#truncate_table_statement)* <br />
> *[23. Drop](#drop)* <br />
> *[24. ALTER](#alter)* <br />
> *[25. Comments in Oracle](#comments_in_oracle)* <br />
> *[26. Update Comment](#update_comment)* <br />
> *[27. REGEXP_LIKE()](#regexp_like)* <br />
> *[28. Merge Statement](#merge_statement)* <br />
> <br />

# 1. Understanding Tablespace <a id="understanding_tablespace"></a>

DATE 07/10/2020

- Database, table spaces and datafiles are closely related but they have important differences.
- An Oracle database consists of one or more logical structured storage units called tablespaces which collectively store all of the database's data.
- An Each tablespace in an Oracle database consist of one or more files called datafiles which are physical structured storage units.

**Create Tablespace statements** :

- It is use to allocate space in database where schema object are stored.
- It is use to create 3 kinds of tablespace.

1. Permanent Tablespace
2. Temporary Tablespace
3. Undo Tablespace

<br />

# 2. Permanent Tablespace <a id="permanent_tablespace"></a>

**Simply Remember** : It contains persistent schema object that are store in datafiles.

Side note: (is there space event machine is shut can)

```sql
CREATE Tablespace tbs_perm_01
Data Datafile 'tbs_perm_01.dbf'
```

```sql
Create tablespace tbs_perm_01
Datafile 'tbs_perm_01.dbf'
Size 20M
online [unclear]
[unclear]
[unclear]
```

<br />

# 3. Temporary Tablespace <a id="temporary_tablespace"></a>

**Simply Remember** : A temporary tablespace contains session schema objects that are stored in temp files that exist during a session.

```sql
Create temporary tablespace tbs_temp_01
Tempfile 'tbs_temp_01.dbf'
size 5M [unclear]
Autoextend on;
```

<br />

# 4. Undo Tablespace <a id="undo_tablespace"></a>

**Simply Remember** : An undo tablespace is created to manage undo data if the Oracle database is being run in automatic undo management mode.

```sql
create undo tablespace tbs_undo_01
Datafile 'tbs_undo_01.f'
Size 5M
Autoextend on
RETENTION GUARANTEE;
```

<br />

# 5. ALTER Tablespace Statement <a id="alter_tablespace_statement"></a>

**Simply Remember** : The ALTER tablespace statement is used to modify a tablespace or one of its data files or temp files.

```sql
ALTER Tablespace tbs_perm_01
RENAME Datafile 'tbs_perm_01.dbf'
To 'tbs_perm_01_new.dbf';
```

<br />

# 6. Schema <a id="schema"></a>

- A schema is a collection of database objects.
- A schema is owned by a database user and has the same name as that user.
- To create a schema in Oracle, you need to do the following steps.

**Step - 1** : Create a new user in Oracle.

```sql
create user smith
identified by pwd4smith;
Default tablespace tbs_perm_01
Temporary Tablespace tbs_temp_01
QUOTA 20M on tbs_perm_01
[unclear]
```

**Step - 2** : Assign SYSTEM privileges to new user in Oracle.

```sql
GRANT create session To smith;
GRANT create session table To smith;
GRANT create view To smith;
-||- any trigger -||-
-||- any procedure -||-
-||- sequence -||-
-||- synonym -||-
```

**Step - 3** : Create objects in the schema.

- create schema authorization schema_name
  - [create table statement]
  - [create view statement]
  - [grant statement];

```sql
create schema authorization smith;
  create table products (
    product_id number(10) not null,
    product_name varchar2(50) not null,
  )
  create table sp_suppliers (
    product
    supplier_id number(10) not null
    supplier_name varchar2(50) not null
  )
```

<br />

# 7. Joins <a id="joins"></a>

There are 4 different types of Oracle Joins.

- Oracle INNER Join or simple Join
- LEFT OUTER Join or Left Join
- RIGHT OUTER Join or Right Join
- FULL OUTER Join or Full Join

**① Inner Join** : Oracle inner joins return all rows from multiple tables where the join conditions is met.

```sql
select columns from Table1
Table1 Inner Join table2 ON
Table1.column = table2.column
```

![Inner Join Diagram](./images/inner-join-diagram.png)

**old syntax**

```sql
select columns from Table1, Table2
where Table1.column = Table2.column
```

**② Left Outer Join** : This type of Join return all rows from the LEFT-hand table and only those rows from the other table where the joined fields are equal (join condition is met).

```sql
select columns from table1 left outer join
table2 on table1.column = table1.column;
```

![Left Outer Join Diagram](./images/left-outer-join-diagram.png)

**old syntax**

```sql
select columns from table1, table2
where table1.column = table2.column(+)
```

**③ Right Outer Join** : This type of Join return all rows from Right-hand table and only those rows from the other table where the joined fields are equal.

```sql
select columns from table1 Right Join
table2 on table1.column = table2.column
```

![Right Outer Join Diagram](./images/right-outer-join-diagram.png)

~~select outer table~~

```sql
select columns from table1, table2
where table1.column(+) = table2.column;
```

**Full Outer Join** : This type of Join return all rows from the left-hand table & Right-hand table with nulls in place where the Join condition is not met.

```sql
select columns from table1 full outer
Join table2 on table1.column = table2.column;
```

![Full Outer Join Diagram](./images/full-outer-join-diagram.png)

<br />

# 8. Union in Oracle <a id="union_in_oracle"></a>

**Simply Remember** : The union operator combines result sets of two or more select statements into a single result set.

**Syntax** :

```sql
select expression1, expression2, ... expression n
from tables
where conditions
union
select expression1, expression2, ... expression n
from tables
where conditions;
```

In this statement, expression list (column or calculation) must have the same number of columns, presented in the same order.

In addition, the data type of the corresponding column must be in the same data type group such as number or character.

![Union Diagram](./images/union-diagram.png)

![Inner Join Horizontal Diagram](./images/inner-join-horizontal-diagram.png)

<br />

# 9. UNION ALL <a id="union_all"></a>

**Simply Remember** : It is similar to UNION operator.

- It returns all rows from the query &
- it does not remove duplicate rows between the various select statement.

<br />

# 10. GROUP BY Clause <a id="group_by_clause"></a>

**Simply Remember** : The group by clause is used in a select statement to group rows into a set of summary rows by values of column or expressions. The group by clause return one row per group.

```sql
select customer, sum(sales_amount)
from customer_category_sales
group by customer;
```

<br />

# 11. Grouping Sets <a id="grouping_sets"></a>

**Simply Remember** : A grouping sets expression allows you to selectively define one or more grouping sets in a query.

**Syntax** :

```sql
GROUP BY
GROUPING SETS (grouping_sets_list);
```

<br />

# 12. ROUND <a id="round"></a>

**Simply Remember** : This function returns a number rounded to a certain number of decimal places.

**Example** :

```text
Round (125.315) => 125
Round (125.315, 0) => 125
Round (125.315, 2) => 125.32
Round (123.315, 2) => -125.32
Round (125.315, 3) => 125.315
```

<br />

# 13. CEIL <a id="ceil"></a>

**Simply Remember** : This function returns the smallest integer value that is greater than or equal to a number.

```text
CEIL (32.65) => 33
CEIL (32.1) => 33
CEIL (32) => 32
CEIL (-32.65) => -32
CEIL (-32) => -32
```

<br />

# 14. Floor <a id="floor"></a>

**Simply Remember** : This function returns the largest integer value that is equal to or less than a number.

```text
FLOOR (5.9) => 5
FLOOR (34.29) => 34
FLOOR (-5.9) => -6
```

<br />

# 15. LPAD <a id="lpad"></a>

**Simply Remember** : This function pads the left-side of a string with a specific set of characters (when string is not null). By default with space.

```text
LPAD ('tech', 7) => '   tech'
LPAD ('tech', 2) => 'te'
LPAD ('tech', 8, '0') => '0000tech'
```

<br />

# 16. RPAD <a id="rpad"></a>

**Simply Remember** : This function pads the right-side of a string with a specific set of characters.

```text
RPAD ('tech', 7) => 'tech   '
RPAD ('tech', 2) => 'te'
RPAD ('tech', 8, '0') => 'tech0000'
```

<br />

# 17. Date Format <a id="date_format"></a>

```sql
To_Date ('2003/07/09', 'yyyy/mm/dd')
```

**Oracle date Format** : The standard date format for input & output is DD-MON-YY e.g. 01-JAN-17 which is controlled by the value of the NLS_DATE_FORMAT parameter.

```sql
select value From v$nls_parameters
where parameter = 'NLS_DATE_FORMAT';
```

```sql
ALTER SESSION SET NLS_DATE_LANGUAGE = 'FRENCH'
```

Format date using To_char() function

```sql
select To_char (sysdate, 'FMMonth DD, YYYY')
FROM dual;
```

August 1, 2017

**convert string into date**

```sql
select
To_DATE ('August 01, 2017', 'MONTH DD, YYYY')
FROM
dual;
```

```text
o/p  01-AUG-17
```

```sql
Date 'YYYY-MM-DD'
or
Date '2017-08-07'
```

If you want to include time data in a date value, you must use the To_DATE() function.

```sql
To_char (sysdate, 'FMMonth DD, YYYY')
From dual.
```

<br />

# 18. Insert <a id="insert"></a>

```sql
insert into table
  (column1, column2, ... column n)
values
  (expression1, expression2, ... exp n);
```

```sql
insert into table
select exp1, exp2, ... exp n
From source_table
where condition
```

<br />

# 19. Insert All <a id="insert_all"></a>

**Simply Remember** : statement is used to add multiple rows with a big single INSERT statement.

```sql
Insert ALL
  into mytable (columns) values (expressions)
  into mytable (columns) values (expressions)
  into mytable (columns) values (expressions)
select * from dual;
```

<br />

# 20. Update <a id="update"></a>

```sql
Update table
  set column1 = expression1,
      column2 = expression2,
      ...
      column n = expression n
where condition;
```

**OR**

```sql
UPDATE table1
SET column1 = (select expression1
               from table2
               where condition)
where conditions;
```

<br />

# 21. Delete <a id="delete"></a>

```sql
Delete from table
[where conditions];
```

**ex.**

```sql
Delete from customers
where last_name = 'Anderson'
AND customer_id > 25;
```

<br />

# 22. Truncate Table Statement <a id="truncate_table_statement"></a>

**Simply Remember** : Truncate Table statement is used to remove all records from a table in Oracle.

```sql
Truncate table table_name
```

```sql
ex. Truncate table table_name cascade;
```

<br />

# 23. Drop <a id="drop"></a>

**Simply Remember** : Remove table from database.

<br />

# 24. ALTER <a id="alter"></a>

**① Alter table table_name**

```sql
ADD column_name varchar2(45);
```

**② Alter table customer**

```sql
Modify customer_name varchar2(100)
NOT NULL;
```

without data.

**③ Alter table** How to modify data type in Oracle with existing rows in table.

- You have to 1st deal with the existing rows before you modify the column data type.
- Following below steps:

1. Add new column with a new name
2. Update the new column from old column
3. Drop the old column
4. Rename the new column with the old column name.

<br />

# 25. Comments in Oracle <a id="comments_in_oracle"></a>

**Adding comments comments to tables & columns**

```sql
comment on table dep 'This table holds all
                       departments names';

comment on column dep.name 'holds the department name';
```

**How to get table comments via SQL in Oracle?**

```sql
select table_name, comments
from user_tab_comments
where lower(table_name) in ('footab',
                            'bartab');
```

<br />

# 26. Update Comment <a id="update_comment"></a>

- Then use the same command to define a new comment at the same column.

```sql
comment on column table.column_name
           is 'new comment'
```

eg.

**Remove Comment**

```sql
comment on column table.column_name
           is '';
```

<br />

# 27. REGEXP_LIKE() <a id="regexp_like"></a>

**Simply Remember** : It is an advanced version of the LIKE operator. This function returns rows that match a regular expression pattern.

```sql
Regexp_like (source_string, search_pattern,
             match_parameter);
```

**Example** :

a) Simple regexp_like() example

- The following statement returns first name that contain the letter 'c'.

```sql
select first_name from employees
where Regexp_like (first_name, 'c')
order By first_name;
```

b) Matching the beginning of the line.

```sql
REGEXP_like (lastname, '^a', 'i');
```

c) Matching the end of the line.

```sql
REGEXP_LIKE (firstname, 'y$', 'i');
```

d) Matching either a or b.

```sql
REGEXP_LIKE (first_name, '^(a|b)', 'i')
```

e) Match a preceding character exactly n times. use char{n} pattern

```sql
REGEXP_LIKE (first_name, 'l{2}', 'i')
```

**Regexp to returns rows with numeric values**

```sql
select x from myTable
where REGEXP_LIKE (x, '^[[:digit:]]+$');
```

**alphanumeric**

```sql
select * from table where
column REGEXP '[A-Za-z0-9]+';
or
REGEXP '[[:alnum:]]+$'
```

<br />

# 28. Merge Statement <a id="merge_statement"></a>

**Merge into**

**Simply Remember** : The oracle merge statement select data from one or more source tables and updates or inserts it into a target table. The merge statement allows you to specify a condition to determine whether to update data from or insert data into the target table.

```sql
merge into target_table
using source_table
on (search condition)
when matched then
    update set col1 = val1
```
