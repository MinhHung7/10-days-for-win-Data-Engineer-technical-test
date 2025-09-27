#### SQL Basic

1. Count Distinct

By using the DISTINCT keyword in a function called COUNT, we can return the number of different countries.

```sql
select count(distinct country) from customers
```

2. The SQL WHERE Clause

The WHERE clause is used to filter records.

It is used to extract only those records that fulfill a specified condition.

```sql
select * from customers
where country="Mexico"
```

3. Text Fields vs. Numeric Fields

SQL requires single quotes around text values (most database systems will also allow double quotes).

However, numeric fields should not be enclosed in quotes:

```sql
select * from customers
where customerid=1
```

4. Operators in The WHERE Clause

| Operator | Meaning                             |
| -------- | ----------------------------------- |
| =        | Equal                               |
| >        | Greater than                        |
| <        | Less than                           |
| >=       | Greater than or equal               |
| <=       | Less than or equal                  |
| <>       | Not equal (tùy phiên bản SQL)       |
| BETWEEN  | Between a certain range             |
| LIKE     | Search for a pattern                |
| IN       | To specify multiple possible values |

```sql
SELECT * FROM Products
WHERE Price BETWEEN 50 AND 60;
```

#### SQL ORDER BY Keyword

1. The SQL ORDER BY

The ORDER BY keyword is used to sort the result-set in ascending or descending order.

```sql
select * from customers
order by postalcode
```

2. Using Both ASC and DESC

The following SQL statement selects all customers from the "Customers" table, sorted ascending by the "Country" and descending by the "CustomerName" column:

```sql
SELECT * FROM Customers
ORDER BY Country ASC, CustomerName DESC;
```

#### SQL AND Operator

1. The SQL AND Operator

The WHERE clause can contain one or many AND operators.

The AND operator is used to filter records based on more than one condition, like if you want to return all customers from Spain that starts with the letter 'G':

```sql
select * from customers
where country="Mexico" and customername like "%Ana%"
```

#### SQL NOT Operator

1. The NOT Operator

The NOT operator is used in combination with other operators to give the opposite result, also called the negative result.

In the select statement below we want to return all customers that are NOT from Spain:

```sql
SELECT * FROM Customers
WHERE NOT Country = 'Mexico';
```

2. NOT LIKE

```sql
SELECT * FROM Customers
WHERE CustomerName NOT LIKE 'A%';
```

3. NOT BETWEEN

```sql
SELECT * FROM Customers
WHERE PostalCode NOT BETWEEN 1000 AND 2000;
```

4. NOT IN

```sql
SELECT * FROM Customers
WHERE Country NOT IN ('Mexico', 'Germany', 'France');
```

#### SQL INSERT INTO Statement

1. The SQL INSERT INTO Statement

The INSERT INTO statement is used to insert new records in a table.

Specify both the column names and the values to be inserted:

```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES
    ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway'),
    ('Centro', 'Francisco Chang', 'Rua do Moctezuma', 'São Paulo', '05401', 'Brazil')
```

#### NULL Values

1. IS NULL Syntax

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NULL;
```

2. IS NOT NULL Syntax

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NOT NULL;
```

#### SQL UPDATE Statement

1. The SQL UPDATE Statement

The UPDATE statement is used to modify the existing records in a table.

```sql
UPDATE Customers
SET ContactName = 'Alfred Schmidt', City= 'Frankfurt'
WHERE CustomerID = 1;
```

#### SQL DELETE Statement

1. The SQL DELETE Statement

The DELETE statement is used to delete existing records in a table.

```sql
DELETE FROM Customers
WHERE CustomerID = 1;
```

#### SQL TOP, LIMIT, FETCH FIRST or ROWNUM Clause

1. The SQL SELECT TOP Clause

The SELECT TOP clause is used to specify the number of records to return.

The SELECT TOP clause is useful on large tables with thousands of records. Returning a large number of records can impact performance.

```sql
select top 3 * from customers
```

```sql
select * from customers
limit 3
```

#### SQL Aggregate Functions

- MIN() - returns the smallest value within the selected column
- MAX() - returns the largest value within the selected column
- COUNT() - returns the number of rows in a set
- SUM() - returns the total sum of a numerical column
- AVG() - returns the average value of a numerical column

#### SQL Joins

A JOIN clause is used to combine rows from two or more tables, based on a related column between them.

```sql
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```
