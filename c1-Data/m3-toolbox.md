# Module 3

SQL is a tool that allows data analysts to search or 'query' a database.

## Syntax

```sql
SELECT -- chooses the columns
FROM -- chooses the tables
WHERE -- the filter
```

Datasest name is always follwed by a dot, and then the table name

```sql
SELECT
    ColumnA,
    ColumnB,
    ColumnC
FROM
    Table
WHERE
    Condition
```

Example:

```sql
SELECT
    customer_id,
    first_name,
    last_name
FROM
    customer_data.customer_name
WHERE
    first_name = 'Tony'
```

It is more efficient to select only the columns you need

Multiple conditions may be written like this

```sql
SELECT
ColumnA,
ColumnB,
ColumnC
FROM
    Table
WHERE
    Condition 1
    AND Condition 2
    AND Condition 3
```

SELECT command uses commas to separate the columns needed, whereas, the conditions use logic

### WHERE

```sql
WHERE field1 = condition;
```

The semi colon is used to terminate the statement

```sql
WHERE field1 LIKE 'a%'
```

Percentage sign/ wildcard is used to find find items beginning or ending with phrase a. Some databases use an \* as the wildcard

### SELECT

```sql
SELECT *
```

Used to select all, it should be used with caution as datasets get bigger

### Comments

```sql
SELECT /* this is a comment */
FROM -- this is also a comment
```

### Aliases

```sql
SELECT
    my_table_alias.actual_column_name AS my_column_alias
FROM
    actual_table_name AS my_table_alias
```

Can be used to make it easier to work with but are good for the duration of the query only, it does not actually change the names of the columns in the data

### Logic 1

```sql
WHERE
    condition <> 'yes' -- does not equal
```
