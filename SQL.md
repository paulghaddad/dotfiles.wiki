* [Data Model Design](#data-model-design)
* [Relational Algebra](#relational-algebra)
* [SELECT](#select)
* [Joins](#joins)
* [Subqueries](#subqueries)
* [Common Table Expressions (CTEs)](#common-table-expressions)
* [Set Clauses](#set-clauses)
* [Filtering](#filtering)
* [Modifying Data](#modifying-data)
* [Aggregation](#aggregation)
* [Functions](#functions)
* [Metadata](#metadata)
* [Cartesian Products](#cartesian-products)
* [Tally Tables](#tally-tables)
* [Modeling Hierarchical Data](#modeling-hierarchical-data)

***

## Data Model Design

A good reference is [Database Design for Mere Mortals](https://www.amazon.com/Database-Design-Mere-Mortals-Hands/dp/0321884493/ref=sr_1_1?ie=UTF8&qid=1534418554&sr=8-1&keywords=database+design+for+mere+mortals)

### Ensure all tables have a primary key

To distinguish every row in a table, it must have a primary key that is unique and not `NULL`. A primary key should have the following characteristics:

* Unique
* Not Null
* Should be stable and never need updating
* Should be as simple as possible, preferring an integer data type over floating point or character data types, and single column over multiple columns.

Primary keys go a long way toward achieving referential integrity. Enforced referential integrity means there must be a matching record in a parent table for every record in a child table with a non-null foreign key.

Compound primary keys should be avoid for the following reasons:

1. When you define a primary key, most databases enforce the definition with a unique index. A unique index on more than one column requires the database to do more work.
2. Performing a join on a PK is quite common, but doing so on multiple columns in a PK is more complex and slower.

One exception to this is a join table with two FKs that point to the PKs in the related tables. A third column with a generated ID is not necessary because the combination of the two FKs is unique and will be the keys you join against.

Summary:

* All tables should have a column (or set of columns) designated as a primary key.
* If you are concerned about duplicate values in a non-key column, you can define a unique index on the column to ensure integrity.
* Use as simple a key as possible, with values that do not need to be updated.

### Eliminate redundant storage of data items

Databases should be normalized.

* A goal of database normalization is the elimination of redundant data and minimizing resource use when processing data.
* By eliminating redundant data, you eliminate insert, update and delete anomalies.
* By eliminating redundant data, you minimize the occurrence of inconsistent data.

### Get rid of repeating groups

If you see table attributes such as address1, address2, etc, this is a repeating group.

* A goal of database normalization is the elimination of repeating groups of data and minimizing the schema change.
* By eliminating repeating groups of data, you can use indexing to prevent accidental duplication of data, and you great simplify any queries needed.
* Removing repeating groups of data makes the design more flexible because adding a new group simply requires adding another row of data, not changing the table design to add more columns.

#### Store only one property per column

It is not a good idea to store more than one property value in a single column (ie storing street, city, state and zip in one column) because that makes it difficult to isolate that property value when performing searches or aggregating values. Fundamentally, you should consider putting important individual properties in their own columns.

* Correct table design assigns each individual property to its own column, because when a column contains multiple properties, searching and grouping become difficult if not impossible.
* For some applications, the need to filter the parts in columns such as address or phone number may dictate the level of granularity.
* When you need to reassemble properties for a report or a printed listing, use concatenation.

#### Storing calculated data is usually a bad idea

Calculated data may result from the same table (order total  = order quantity * order price), or require a lookup on another table.

* Many systems let you define calculated columns when you define your table, but you need to be aware of the performance implications, particularly when using non-deterministic expressions or functions.
* YOu can also define calculated columns as regular columns and then maintain them with triggers, but the code to do so may be complex.
* Calculated columns cause additional overhead in your database system, so use them only when the benefits outweigh the costs.
* Most of the time, you will want to create an index on the calculated columns to reap some benefits in exchange for increased storage and slower updates.
* Using views to define calculations is often a desirable alternative to actually storing calculations on a table for cases where indexing does not apply.

#### Define foreign keys to protect referential integrity

The database system knows how to enforce data integrity when inserting or changing a table on the "many" side of a relationship or changing or deleting a table on the "one" side of a relationship. You need to ensure that or child rows can be created that contain an invalid or missing parent_id. It it is possible to change the parent record's id in the parent table, you want to be sure that the value propagates (`ON UPDATE CASCADE`) to all related child rows. And if a user attempts to delete a parent row that has related rows in the child table, you want to ensure that either the deletion of the parent row is disallowed, or that all related rows in the child table are also deleted (`ON DELETE CASCADE`).

* Making foreign keys explicit helps ensure data integrity between related tables by ensuring that no child row exists without a matching parent row.
* Attempting to add a `FOREIGN KEY` constraint in tables that contain data will fail if data exists that violates the constraint.
* Create an index to cover the `FOREIGN KEY` constraint.

### Make sure table relationships make sense

It is the business that dictates whether a data model is correct, and you need to factor in the application's design. This is often a challenge because people are more likely to allow the application to drive the data model design when it should actually be the other way around. In reality, choose one data model over another usually entails significant changes in how one should design the applications that will use the database. These changes can influence the costs and time to market for the application.

* Carefully examine whether it really makes sense to combine tables that appear to contain similar columns in order to simplify relationships.
* You can create a join between columns in two tables as long as the data types match (or can be implicitly casted), but a relationship is valid only if the columns are in the same domain. However, it is optimal to have the same data types on both sides of the join.
* Check whether you are in fact dealing with structured data before including it in your data model. If the data is semi-structured, make the necessary provisions (JSON documents).
* It is usually helpful to clearly identify the goals of a data model to help you assess whether a given design justifies the added complexity or anomalies due to simplifications and the design of the applications using the data model.

## Relational Algebra

There are eight main operations you can perform in SQL:

**Select:** Selection and filtering of rows to obtain a subset. You use a combination of the `FROM` clause with the `WHERE` or `HAVING` clause.

![Select Operation](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/select.jpg)

**Project:** The selection of columns or expressions to return. Use the `SELECT` clause, including aggregate functions, and the `GROUP BY` clause to define what is returned.

![Project Operation](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/project.jpg)

**Join:** Linking of related tables or sets on key values. 

![Join Operation](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/join.jpg)

**Intersect:** Must be performed on two sets with identical columns. The result is the set of rows from the two sets where all the values match in the respective columns. [Postgres Documentation](https://www.postgresql.org/docs/10/static/queries-union.html)

**Cartesian Product:** The result of combining all rows in one set with all rows in a second set. It results in s1 x s2 number of rows. [Postgres Documentation](https://www.postgresql.org/docs/10/static/queries-table-expressions.html)

**Union:** Merges two sets with identical columns. `UNION ALL` keeps duplicates that appear in both sets. [Postgres Documentation](https://www.postgresql.org/docs/10/static/queries-union.html)

**Divide:** Returns all rows in the dividend set that contian all the members of the divisor set.

**Difference:** Subtracts one set from another that have identical columns. This is achieved in PG using `EXCEPT` and `EXCEPT ALL`. [Postgres Documentation](https://www.postgresql.org/docs/10/static/queries-union.html)

## SELECT

A useful keyword is `INTO`, which allows you to define a new table from the result of a query.

```
SELECT *
INTO films_recent
FROM films
WHERE date_prod >= '2002-01-01';

-- To use this new table, you can then SELECT from it
SELECT * FROM films_recent
```

[Documentation](https://www.postgresql.org/docs/10/static/sql-selectinto.html)

## Joins

### The USING keyword

When doing a join with two tables on columns with the same name, you can use the `USING` keyword to simplify it:

```
SELECT * FROM table_1
INNER JOIN table_2
ON table_1.code = table_2.code

-- with USING
SELECT * FROM table_1
INNER JOIN table_2
USING (code)
```

### Self Joins

Joining a table with itself. This allows you to create a result set matching different rows in the same column

There are two ways to create self-joins:

```
--- Using two tables in the FROM clause
SELECT W1.city, W1.temp_lo AS low, W1.temp_hi AS high,
    W2.city, W2.temp_lo AS low, W2.temp_hi AS high
    FROM weather W1, weather W2
    WHERE W1.temp_lo < W2.temp_lo
    AND W1.temp_hi > W2.temp_hi;

     city      | low | high |     city      | low | high
---------------+-----+------+---------------+-----+------
 San Francisco |  43 |   57 | San Francisco |  46 |   50
 Hayward       |  37 |   54 | San Francisco |  46 |   50
(2 rows)
```

```
--- Using an INNER JOIN
SELECT W1.city, W1.temp_lo AS low, W1.temp_hi AS high,
    W2.city, W2.temp_lo AS low, W2.temp_hi AS high
    FROM weather W1
    INNER JOIN weather W2
    ON W1.city = W2.city
    WHERE W1.temp_lo < W2.temp_lo
    AND W1.temp_hi > W2.temp_hi;

     city      | low | high |     city      | low | high
---------------+-----+------+---------------+-----+------
 San Francisco |  43 |   57 | San Francisco |  46 |   50
 Hayward       |  37 |   54 | San Francisco |  46 |   50
(2 rows)
```

[Documentation](https://www.postgresql.org/docs/10/static/tutorial-join.html)

### Outer Joins

There are three types of outer joins:
* Left joins

![Left Join](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/left_join.png)

Outer joins can match multiple rows.

![Left Join with duplicates](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/left_join_2.png)

* Right joins

![Right Join](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/right_join.png)

* Full joins

![Full Join](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/full_join.png)


### Cross Joins

Create all possible combinations of two tables.

![Cross Join](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/cross_join.png)

### Semi-joins and Anti-joins

Whereas the six joins above are additive, in that they add columns to the original left table. Semi-joins and Anti-joins use the right table to determine which records to keep in the left table, so they act like `WHERE` clauses.

* Semi-join: Returns records in the first table where a condition **is met** in the second table.

![Semi-Join](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/semi-join.png)

To determine the presidents of countries that gained independence before 1800 we can use a semi-join.

```
SELECT president, country, continent
FROM presidents
WHERE country IN (
  SELECT name
  FROM states
  WHERE indep_year < 1800
)
```
* Anti-join: Returns records in the first table where a condition **is not met** in the second table.

![Anti-Join](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/anti-join.png)

To determine the presidents of countries in the Americas that gained independence after 1800 we can use a anti-join.

```
SELECT president, country, continent
FROM presidents
WHERE country
LIKE '%America'
AND country NOT IN (
  SELECT name
  FROM states
  WHERE indep_year < 1800
)
```

## Subqueries

A subquery is a table expression created by embedding a `SELECT` statement inside parentheses and giving it a name. You can use a subquery anywhere you can use a table name. You can also use a subquery that returns a single column whenever you use a list of values, for example, in an `IN` clause.

### The different types of subqueries

There are three types of subqueries:

1. Table subquery: can be used anywhere you use a table or view.
2. A table subquery with a single column: can be used where you can use a table subquery or as the list of values to be compared in an `IN` clause.
3. Scalar subquery: can be used anywhere you would use a column name or expression on column names.

Using a subquery in a `WHERE` clause in a Semi-Join or Anti-Join is the most common use case.

* Table subquery: Subquery inside a `FROM` clause. The subquery is a temporary table.

```
SELECT DISTINCT monarchs.continent, subquery.max_perc
FROM monarches,
  (SELECT continent, MAX(women_parli_perc) AS max_perc
   FROM states
   GROUP BY continents) AS subquery
WHERE monarches.continent = subquery.continent
ORDER BY continent
```

```
--Find recipes using both beef and garlic. We will
--build two separate table subqueries, each filtering
--one of the ingredients and then join both table subqueries
--to find recipes containing each

SELECT beef_recipes.recipetitle
FROM (
    SELECT r1.recipeid, r1.recipetitle
    FROM recipessample.recipes r1
    INNER JOIN recipessample.recipe_ingredients ri
    ON r1.recipeid = ri.recipeid
    INNER JOIN recipessample.ingredients i
    ON i.ingredientid = ri.ingredientid
    WHERE i.ingredientname = 'Beef') AS beef_recipes
INNER JOIN (
    -- This query only needs two tables because the overall
    -- join only needs the recipeid
    SELECT ri_2.recipeid
    FROM recipessample.recipe_ingredients ri_2
    INNER JOIN recipessample.ingredients i_2
    ON i_2.ingredientid = ri_2.ingredientid
    WHERE i_2.ingredientname = 'Garlic') AS garlic_recipes
ON beef_recipes.recipeid = garlic_recipes.recipeid
```

* Table subquery with a single column:

Single-column table subquery inside a `WHERE` clause:

```
SELECT name, fert_rate
FROM states
WHERE continent = 'Asia'
  AND fert_rate < 
    (SELECT AVG(fert_rate)
     FROM states) 
```

```
-- Find products not ordered in December 2015
SELECT p.productname
FROM salesorderssample.products p
WHERE p.productnumber NOT IN (
    SELECT od.productnumber
    FROM salesorderssample.orders o
    INNER JOIN salesorderssample.order_details od
    ON o.ordernumber = od.ordernumber
    WHERE o.orderdate BETWEEN '2015-12-01' AND '2015-12-31'
)
```

Single-column table subquery inside a `SELECT` clause:

```
-- Using a single-column table subquery in a CASE STATEMENT
-- Perform a join to get records of customers and employees in the
-- same state. Then use the subquery to specify whether an order
-- was placed by that customer

SELECT e.empfirstname, e.emplastname,
c.custfirstname, c.custlastname,
c.custareacode, c.custphonenumber,
CASE WHEN c.customerid IN (
    SELECT c.customerid
    FROM salesorderssample.orders o
    WHERE o.employeeid = e.employeeid
) THEN 'Ordered from you.'
ELSE ''
END AS custstatus
FROM salesorderssample.employees e
INNER JOIN salesorderssample.customers c
ON e.empstate = c.custstate
```

* Scalar subquery: Subquery inside a `SELECT` clause:

Note: when using a subquery inside a `SELECT` clause as shown below, the alias is mandatory.

```
SELECT DISTINCT continent,
  (SELECT COUNT(*)
   FROM states
   WHERE prime_ministers.continent = states.continent) AS countries_num
FROM prime_ministers
```

```
-- Using a scalar subquery as a column in a SELECT clause
SELECT p.productnumber, p.productname, (
    SELECT MAX(o.orderdate)
    FROM salesorderssample.orders o
    INNER JOIN salesorderssample.order_details od
    ON o.ordernumber = od.ordernumber
    WHERE od.productnumber = p.productnumber
    ) AS last_order
FROM salesorderssample.products p
```

```
--- Using a scalar subquery in a comparison predicate

SELECt v.vendname, AVG(pv.daystodeliver) AS avg_delivery
FROM salesorderssample.vendors v
INNER JOIN salesorderssample.product_vendors pv
ON v.vendorid = pv.vendorid
GROUP BY v.vendname
HAVING AVG(pv.daystodeliver) > (
    SELECT AVG(pv.daystodeliver)
    FROM salesorderssample.product_vendors pv
)
```

Summary: 
* You can use table subqueries anywhere you could otherwise use a table or view name or name of a function or procedure that returns a table.
* You can use a table subquery that returns a single column anywhere you can use a table subquery and where you need to generate a list for an `IN` or `NOT IN` predicate.
* Scalar subqueries can be used anywhere you can use a column name--in a `SELECT` list, in an expression in a `SELECT` list, or as part of a comparison predicate.

### Correlated and Non-correlated subqueries

* Correlated subquery: when some condition within the subquery (in a `WHERE` or `HAVING` clause) depends on a value in the current row being processed in the outer query.
* Non-correlated subquery: not dependent on an external value--it could be run as a separate query when not embedded in another query.

**Non-correlated subqueries:** Normally there are two cases:
* As a filtered set of data in a `FROM` clause.
* As a single-column set of data for an `IN` predicate in a `WHERE` clause or a single value (scalar subquery) for a comparison predicate in a `WHERE` or `HAVING` clause.

```
-- Example 1: Non-correlated subquery in a FROM clause
--The first subquery returns the recipe and title of all
-- recipes containing beef; the second subquery returns
-- the id of recipes containing garlic.  The filter in each
-- subquery's WHERE clause doesn't depend on the outer join
-- clause and can be run independently

SELECT beef_recipes.recipetitle
FROM (
    SELECT r1.recipeid, r1.recipetitle
    FROM recipessample.recipes r1
    INNER JOIN recipessample.recipe_ingredients ri
    ON r1.recipeid = ri.recipeid
    INNER JOIN recipessample.ingredients i
    ON i.ingredientid = ri.ingredientid
    WHERE i.ingredientname = 'Beef') AS beef_recipes
INNER JOIN (
    -- This query only needs two tables because the overall
    -- join only needs the recipeid
    SELECT ri_2.recipeid
    FROM recipessample.recipe_ingredients ri_2
    INNER JOIN recipessample.ingredients i_2
    ON i_2.ingredientid = ri_2.ingredientid
    WHERE i_2.ingredientname = 'Garlic') AS garlic_recipes
ON beef_recipes.recipeid = garlic_recipes.recipeid
```

```
-- Example 2: Non-correlated subquery in a WHERE clause
-- The subquery does not depend on any value returned
-- outside the subquery and can be run independently

SELECT r.recipetitle
FROM recipessample.recipes r
WHERE r.recipeclassid IN (
    SELECT r.recipeclassid
    FROM recipessample.recipe_classes rc
    WHERE rc.recipeclassdescription IN
    ('Salad', 'Soup', 'Main course')
)
```

```
-- Example 3: Non-correlated scalar subquery in a WHERE clause
-- The subquery can be run independently

 SELECT r.recipetitle
 FROM recipessample.recipes r
 INNER JOIN recipessample.recipe_ingredients ri
 ON r.recipeid = ri.recipeid
 INNER JOIN recipessample.ingredients i
 ON ri.ingredientid = i.ingredientid
 WHERE i.ingredientname = 'Garlic'
 AND ri.amount = (
   SELECT MAX(amount)
   FROM recipessample.recipe_ingredients ri
   Inner JOIN recipessample.ingredients i
   ON ri.ingredientid = i.ingredientid
   WHERE ingredientname = 'Garlic'
 )
```

**Correlated subqueries:** 
* Use one or more filters in either a `WHERE` or `HAVING` clause that depend on a value provided by the outer query.
* Because of this dependence on the outer query, the database must run the subquery once for every row returned by the outer query.

```
-- Example 1: The subquery is correlated because it must be filtered on 
-- a value fro the recipe_classes table in the outer query. It will be run
-- once for every row in the recipe_classes table.

SELECT rc.recipeclassdescription, (
    SELECT COUNT(*)
    FROM recipessample.recipes r
    WHERE r.recipeclassid = rc.recipeclassid
) AS recipecount
FROM recipessample.recipe_classes rc
```

Summary:
* A correlated subquery uses a reference in a `WHERE` or `HAVING` clause that depends on a value from the query in which the subquery is embedded.
* A non-correlated subquery has no dependence on the outer query and could be run by itself.
* You typically use a non-correlated subquery as either a filtered set of data in a `FROM` clause, as a single-column set of data for an `IN` predicate in a `WHERE` clause, or to return a scalar value (scalar subquery) for a comparison predicate in a `WHERE` or `HAVING` clause.
* You use a correlated subquery to return a scalar value in a `SELECT` clause, to provide a single value to test in a comparison predicate in a `WHERE` or `HAVING` clause, or to provide a set for existence testing in an `EXISTS` clause.
* A correlated subquery is not necessarily slower than some other method, and it may be the only way to return the correct answer.

### Joins may be more efficient than subqueries

Suppose we want to select beer styles from Belgium. We could use a subquery:

```
SELECT stylenm
FROM beerstylesexample.styles styles
WHERE styles.countryfk IN (
    SELECT countryid
    FROM beerstylesexample.countries
    WHERE countrynm = 'Belgium'
)
```

This would first run the subquery to determine the countryid matching Belgium. However, the entire subquery must be processed before the overall query can evaluate the `IN` clause. Unless the subquery is very small, it is usually more efficient to use a join because the database engine can usually optimize it better:

```
SELECT stylenm
FROM beerstylesexample.styles s
INNER JOIN beerstylesexample.countries c
ON s.countryfk = c.countryid
WHERE c.countrynm = 'Belgium'
```

However, be aware that joins can return duplicated data (ie if there are multiple countries named Belgium). One way around this is to use `EXISTS`:

```
SELECT stylenm
FROM beerstylesexample.styles s
WHERE EXISTS (
    SELECT NULL
    FROM beerstylesexample.countries c
    WHERE c.countrynm = 'Belgium'
    AND c.countryid = s.countryfk
)
```

In the `EXISTS` solution, the database simply needs to check the relationship specified to return true or false as opposed to evaluating the entire subquery. The query planner may also transform the `EXISTS` query into a semi-join.

Two other reasons to use a join over a subquery:

1. More flexibility on the columns to select from the second table.
2. If there is a possibility that the foreign key might not have a value, you can use a left join to still retrieve those rows that match the criterion or do not have a value.

Summary:
1. Do not always assume that breaking the problem down sequentially is the preferred way. SQL works best with a set, not row by row.
2. Test the specifics of how the optimizer handles the various approaches to decide on the preferred solution.
3. Make sure to have the appropriate indexes for any joins.

## Common Table Expressions

CTEs allow you to define reusable, named queries that you can compose into other CTEs. 

[Postgres Documentation](https://www.postgresql.org/docs/10/static/queries-with.html)

Example of composing CTEs into a broader query:

```
-- Define general CTE to find the products all customers have ordered
With cust_prod AS (
    SELECT o.customerid, p.productname
    FROM salesorderssample.orders o
    INNER JOIN salesorderssample.order_details od
    ON o.ordernumber = od.ordernumber
    INNER JOIN salesorderssample.products p
    ON p.productnumber = od.productnumber
),
-- Define a new CTE that filters the general CTE for Skateboards
skateboard_orders AS (
    SELECT DISTINCT customerid
    FROM cust_prod
    WHERE productname LIKE '%Skateboard%'
),
-- Define a new CTE that filters the general CTE for Helmets
helmet_orders AS (
    SELECT DISTINCT customerid
    FROM cust_prod
    WHERE productname LIKE '%Helmet%'
),
-- Define a new CTE that filters the general CTE for Knee Pads
kneepad_orders AS (
    SELECT DISTINCT customerid
    FROM cust_prod
    WHERE productname LIKE '%Knee Pads%'
),
-- Define a new CTE that filters the general CTE for Gloves
glove_orders AS (
    SELECT DISTINCT customerid
    FROM cust_prod
    WHERE productname LIKE '%Gloves%'
)

-- Use all the CTEs to build a query finding all customers
-- who ordered all four products
SELECT c.customerid, c.custfirstname, c.custlastname
FROM salesorderssample.customers c
INNER JOIN skateboard_orders OSk
ON c.customerid = OSk.customerid
INNER JOIN helmet_orders OHel
ON c.customerid = OHel.customerid
INNER JOIN kneepad_orders OKn
ON c.customerid = OKn.customerid
INNER JOIN glove_orders OGl
ON c.customerid = OGl.customerid
```

CTEs have a number of advantages over subqueries:

* They are read from top to bottom instead of inside-out.
* They are reusable.
* They are easier to maintain than views.

### Recursive CTEs

A CTE can call itself to generate additional rows. Basic form:

```
WITH RECURSIVE NAME(columns) as (
	<initial statement>
	UNION ALL 
	<recursive statement>
)
```

The initial statement populates the initial data, and then the recursive statement runs repeatedly to produce more. Each step of the recursion can access the CTE, but it sees within it only the data produced by the previous iteration. It repeats until an iteration produces no additional data.

Here's a simple example:

```
-- Generate a table from 1 to 100
WITH RECURSIVE seqnumtable AS (
    SELECT 1 AS seq_num
    UNION ALL
    SELECT seq_num + 1
    FROM seqnumtable
    WHERE seq_num < 100
)

You can use a recursive CTE to traverse a hierarchy in a self-referencing table.

SELECT seq_num
FROM seqnumtable
```

A recursive CTE allows you to join against results already produced to produce even more.

## Set Clauses

![Set Theory Venn Diagrams](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/set_theory_venn_diagrams.png)

* `UNION ALL` returns duplicates while `UNION` all returns distinct values.
* `UNION` and `UNION ALL` differ from joins in that they combine results from two different tables, instead of binding them on a match.

![UNION](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/union.png)

![UNION ALL](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/union_all.png)

* `INTERSECT` looks for _records_ that are in common, not `key` fields as joins do.

![INTERSECT](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/intersect.png)

* `EXCEPT` includes records in one table but not the other.

![EXCEPT](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/except.png)

## Filtering

* The following operators can be used in making comparisons: `= <> (not equal) > < >= <=`.
* Use parentheses to build complex comparisons: `SELECT * FROM people WHERE (age > 10 AND age < 20) AND (country = 'US' OR country = 'Canada')`.
* `BETWEEN`: Used to filter records in a range, such as: `SELECT title FROM films WHERE release_year BETWEEN 1994 AND 2000;`
* `IN`: Used to succinctly filter multiple values. `WHERE id IN (1, 2, 3)`
* `LIKE` and `NOT LIKE`: Allow you to filter on patterns. There are two wildcard characters:
  * `%`: matches 0, 1, or more values in a text.
  * `_`: matches exactly one value in a text.

### Find non-matches or missing records:

Several approaches:

1. Using `WHERE NOT EXISTS` will stop comparing the current product against the subquery once one match has been found. [EXISTS documentation](https://www.postgresql.org/docs/10/static/functions-subquery.html)


```
SELECT p.productnumber, p.productname
FROM salesorderssample.products p
WHERE NOT EXISTS
    (
        SELECT * FROM salesorderssample.order_details od
        WHERE od.productnumber = p.productnumber
     )
```

2. This is much more efficient than using a subquery with `NOT IN`, which will compare every product against every item in the subquery:

```
SELECT p.productnumber, p.productname
FROM salesorderssample.products p
WHERE productnumber
    NOT IN (SELECT productnumber FROM salesorderssample.order_details)
```

3. You can also use a "frustrated join" (a left join combined with a `NULL` check) to return records in table 1 that aren't in table 2. This is also more efficient than using `NOT IN`.

```
SELECT *
FROM salesorderssample.products p
LEFT JOIN salesorderssample.order_details od ON p.productnumber = od.productnumber
WHERE od.productnumber IS NULL
```

### Pattern Matching

Postgres supports three types of pattern matching:
* `LIKE`
* `SIMILAR TO`: Returns a Boolean value; otherwise similar to `LIKE`
* Regular Expressions

[Documentation](https://www.postgresql.org/docs/10/static/functions-matching.html)

### Case

Use `CASE` when you need to test some value or expression to determine the correct output. It can be used in a value expression: as a column returned from a `SELECT` statement or in a `WHERE` clause to filter.

Examples of a simple CASE expression:

```
CASE students.gender
  WHEN 'M'
    THEN 'Male'
    ELSE 'FEMALE' END

CASE gender
  WHEN 'M' THEN 'MALE'
  WHEN 'F' THEN 'FEMALE'
  ELSE 'UNKNOWN' END
```
Examples of a searched CASE expression:

```
-- Rate sales based by product on quantity sold
SELECT salesorderssample.products.productnumber, salesorderssample.products.productname,
CASE WHEN
  (SELECT SUM(salesorderssample.order_details.quantityordered)
  FROM salesorderssample.order_details
  WHERE salesorderssample.order_details.productnumber = salesorderssample.products.productnumber) <= 200
  THEN 'Poor'
  WHEN
  (SELECT SUM(salesorderssample.order_details.quantityordered)
  FROM salesorderssample.order_details
  WHERE salesorderssample.order_details.productnumber = salesorderssample.products.productnumber) <= 500
  THEN 'Average'
  WHEN
  (SELECT SUM(salesorderssample.order_details.quantityordered)
  FROM salesorderssample.order_details
  WHERE salesorderssample.order_details.productnumber = salesorderssample.products.productnumber) <= 1000
  THEN 'Good'
  ELSE 'Excellent' END
FROM salesorderssample.products

--Calculate raises based on position
CASE staff.title
  WHEN 'Instructor'
  THEN 'ROUND(salary * 1.05, 0)
  WHEN 'Associate Professor'
  THEN 'ROUND(salary * 1.04, 0)
  WHEN 'Professor'
  THEN 'ROUND(salary * 1.035, 0)
  ELSE salary END
```

[Documentation](https://www.postgresql.org/docs/10/static/functions-conditional.html#FUNCTIONS-CASE)

### Solving problems with multiple-criteria

Solving problems involving multiple criteria is straightforward: `AND`, `OR`, etc. When it involves multiple tables, it can get tricky. Techniques to solve these types of problems include:

* `INNER JOIN` or `OUTER JOIN` with an `IS NULL` test.
* `IN` or `NOT IN` using subqueries.
* `EXISTS` or `NOT EXISTS` using subqueries.

For example, let's find all customers who ordered a skateboard, a helmet, knee pads AND gloves.

```
-- Wrong way because it includes skateboards, OR a helmet OR knee pads OR gloves.
SELECT c.customerid, c.custfirstname, c.custlastname
FROM salesorderssample.customers c
WHERE c.customerid IN
    (SELECT o.customerid
     FROM salesorderssample.orders o
     INNER JOIN salesorderssample.order_details od
     ON o.ordernumber = od.ordernumber
     INNER JOIN salesorderssample.products p
     ON p.productnumber = od.productnumber
     WHERE p.productname LIKE
        ('Skateboard', 'Helmet', 'Knee Pads', 'Gloves')
    
    )


-- One correct approach-finds distinct customers who match on all 4 subqueries
SELECT c.customerid, c.custfirstname, c.custlastname
FROM salesorderssample.customers c
INNER JOIN
    (SELECT DISTINCT o.customerid
     FROM salesorderssample.orders o
     INNER JOIN salesorderssample.order_details od
     ON o.ordernumber = od.ordernumber
     INNER JOIN salesorderssample.products p
     ON p.productnumber = od.productnumber
     WHERE p.productname LIKE '%Skateboard%') as OSk
     ON c.customerid = OSk.customerid
INNER JOIN
    (SELECT DISTINCT o.customerid
     FROM salesorderssample.orders o
     INNER JOIN salesorderssample.order_details od
     ON o.ordernumber = od.ordernumber
     INNER JOIN salesorderssample.products p
     ON p.productnumber = od.productnumber
     WHERE p.productname LIKE '%Helmet%') as OHel
     ON c.customerid = OHel.customerid
INNER JOIN
    (SELECT DISTINCT o.customerid
     FROM salesorderssample.orders o
     INNER JOIN salesorderssample.order_details od
     ON o.ordernumber = od.ordernumber
     INNER JOIN salesorderssample.products p
     ON p.productnumber = od.productnumber
     WHERE p.productname LIKE '%Knee Pads%') as OKe
     ON c.customerid = OKe.customerid
INNER JOIN
    (SELECT DISTINCT o.customerid
     FROM salesorderssample.orders o
     INNER JOIN salesorderssample.order_details od
     ON o.ordernumber = od.ordernumber
     INNER JOIN salesorderssample.products p
     ON p.productnumber = od.productnumber
     WHERE p.productname LIKE '%Gloves%') as OGl
     ON c.customerid = OGl.customerid

-- The query above can be simplified using four subqueries with a `IN` predicate in a `WHERE` clause.

CREATE FUNCTION custprod(text) RETURNS TABLE(f1 int, f2 int)
AS
$$ 
  (SELECT o.cutsomerid custid
    FROM salesorderssample.orders o
     INNER JOIN salesorderssample.order_details od
     ON o.ordernumber = od.ordernumber
     INNER JOIN salesorderssample.products p
     ON p.productnumber = od.productnumber
     WHERE p.productname = $1
  ) $$
  LANGUAGE SQL;

SELECT c.customerid, c.custfirstname, c.custlastname
FROM salesorderssample.customers c
WHERE c.customerid IN
    (SELECT custid FROM custprod('Skateboard'))
AND c.customerid IN
    (SELECT custid FROM custprod('Helmet'))
AND c.customerid IN
    (SELECT custid FROM custprod('Knee Pads'))
AND c.customerid IN
    (SELECT custid FROM custprod('Gloves'))

-- Finally, you can use `IN` and subqueries with `EXISTS`
SELECT c.customerid, c.custfirstname, c.custlastname
FROM salesorderssample.customers c
WHERE EXISTS
    (SELECT o.customerid
    FROM salesorderssample.orders o
    INNER JOIN salesorderssample.order_details od
    ON o.ordernumber = od.ordernumber
    INNER JOIN salesorderssample.products p
    ON p.productnumber = od.productnumber
    WHERE p.productname LIKE '%Skateboard'
    )
AND EXISTS...
```
### Division

Division can help solve problems when you need a perfect match. You "divide" one large set (the dividend) by a smaller set (the divisor) to obtain the quotient--all the members of the dividend set that completely match the divisor set. Example problems:

* Find all job candidates who meet all the requirements for a given job.
* Display all customers who ordered a certain set of products.

![Visualizing Divisions](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/sql_division.jpg)

Division can be performed two ways:
1. Using `IN` with subqueries and `NOT EXISTS`
2. Using `GROUP BY`/`HAVING` to compare counts

```
CREATE VIEW salesorderssample.customer_products AS
SELECT DISTINCT c.customerid, c.custfirstname, c.custlastname, p.productname
FROM salesorderssample.customers c
INNER JOIN salesorderssample.orders o
    ON c.customerid = o.customerid
INNER JOIN salesorderssample.order_details od
    ON o.ordernumber = od.ordernumber
INNER JOIN salesorderssample.products p
    ON p.productnumber = od.productnumber

-- Dividend set: all customers and their products
SELECT * FROM salesorderssample.customer_products

-- Divisor set: set of all products of interest.
Create View salesorderssample.prods_of_interest AS
SELECT p.productname
FROM salesorderssample.products p
WHERE p.productname IN
  ('Skateboard', 'Helmet', 'Knee Pads', 'Gloves')
  
SELECT * FROM salesorderssample.prods_of_interest

-- Technique 1 for Divide: get all customer product rows
-- where there is not a product where there is not a row
-- in customer products that matches the product and
-- customer id. Will return all customer product rows
-- if there is not a match

SELECT DISTINCT cp1.customerid, cp1, custfirstname, cp1.custlastname
FROM salesorderssample.customer_products cp1
WHERE NOT EXISTS
    (SELECT pofi.productname
     FROM salesorderssample.prods_of_interest pofi
     WHERE NOT EXISTS
       (SELECT cp2.customerid
        FROM salesorderssample.customer_products cp2
        WHERE cp2.customerid = cp1.customerid
        AND cp2.productname = pofi.productname
        ))
        
-- Technique 2: Find all customers' product rows that match any
-- row in the products of interest, but only keep those rows
-- where we get a match on all of the rows in products of interest
-- by comparing the count

SELECT cp.customerid, cp.custfirstname, cp.custlastname
FROM salesorderssample.customer_products cp
    CROSS JOIN salesorderssample.prods_of_interest pofi
WHERE cp.productname = pofi.productname
GROUP BY cp.customerid, cp.custfirstname, cp.custlastname
HAVING COUNT(cp.productname) = (SELECT COUNT(productname) FROM salesorderssample.prods_of_interest)
```

### Filtering Dates containing both date and time

In Postgres, the `TIMESTAMP` data type stores both date and time information.

When filtering by datetime data types, do not use implicit conversions, such as:

```
SELECT * FROM customers
WHERE customer.created_at > '6/1/2018'
```

The particular database settings can affect how this is interpreted, such as June 1 or January 6. Instead, use explicit date conversion functions.

```
SELECT * FROM customers
WHERE customer.created_at > to_timestamp('6/1/2018', 'DD Mon YYYY')
```

When working with timestamps, you'll have to probably use `BETWEEN` or `>= AND <` to filter by a range of timestamps, otherwise it will only match exactly. It's preferable to use `>= AND <` instead of `BETWEEN` to avoid rounding errors. Also consider using a date increment or add to increase the end timestamp by 1 day.

[Data Type Formatting Functions](https://www.postgresql.org/docs/current/static/functions-formatting.html)

## Write Sargable Queries

To take advantage of an index, the predicate of the query (`WHERE`, `ORDER BY`, `GROUP BY`, `HAVING` needs to be sargable (Search Argument Table).

The following operators are usually sargable: =, >, <, >=, <=, `BETWEEN`, `LIKE` (without leading wildcards), `IS [NOT] NULL`.

The following operators _may_ be sargable, but their use rarely improves performance: <>, `IN`, `OR`, `NOT IN`, `NOT EXISTS`, `NOT LIKE`.

The following all result in non-sargable queries:
* Using a function that operates on one or more fields in the `WHERE` clause conditions (the function has to be evaluated against each row).  

* Performing arithmetic calculations on a field in a `WHERE` clause.
* Using a wildcard search query such as `LIKE %something%`. When using the `LIKE` operator, only use a wildcard at the end of the string.

An example of a non-sargable query is the use of the `YEAR` function:

`SELECT * FROM Employees WHERE YEAR(emp_dob) > 1950`

This query can be made sargable, however:

```
SELECT *
FROM employees
WHERE emp_dob >= CAST('1950-01-01 AS Date)
AND emp_dob < CAST('1951-01-01 AS Date)
```

This query uses an `OR`, so it may prevent an index of `last_name` from being used:

```
SELECT *
FROM employees
WHERE last_name = 'Smith'
OR last_name IS NULL
```

But it can be converted to a sargable query:

```
SELECT *
FROM employees
WHERE last_name = 'Smith'
UNION ALL
SELECT *
FROM employees
WHERE last_name IS NULL
```

### Correctly filtering the Right side of a Left join

Suppose you need to find all customers who never placed an order. **You need to perform a Difference operation: return the data that is in set 1 but not in set 2. You can use `OUTER JOIN` with an `IS NULL` test.** But if you need to apply a filter to the set that you are subtracting from a larger set (the table on the right side of a left join), you can't use a normal filter operation because a `WHERE` clause automatically eliminates any records that don't match in both sets, it essentially changes the query to an `INNER JOIN`.

To correctly filter using an `OUTER JOIN`, you first have to filter the "subtraction" set _before_  it is joined with the set from which you are subtracting:

```
--- Fetches all customers and, if some exist, any order that they placed during the last query of 2015
SELECT c.customerid, c.custfirstname, c.custlastname,
    Ofil.ordernumber, Ofil.orderdate, Ofil.ordertotal
FROM salesorderssample.customers AS c
LEFT OUTER JOIN 
    (SELECT o.ordernumber, o.customerid, o.orderdate, o.ordertotal
    FROM salesorderssample.orders AS o
    WHERE o.orderdate BETWEEN CAST('2015-10-01' AS DATE)
    AND CAST('2015-12-31' AS DATE)) AS Ofil 
ON c.customerid = Ofil.customerid
```

Summary:
* Use `OUTER JOIN` to perform a difference operation in SQL.
* You won't achieve the result you want when you apply a filter in an outer `WHERE` clause to the "right" side of a "left" join or vice versa.
* To correctly subtract a filtered subset, you must apply any filter before the database system performs the outer join. 

## Modifying Data

You can update a record using results from another record with `UPDATE...FROM`. [Documentation](https://www.postgresql.org/docs/10/static/sql-update.html)

`TRUNCATE` is an alternative to `DELETE`. It is usually faster because it doesn't have to do a scan and reclaims disk space immediately. [Documentation](https://www.postgresql.org/docs/10/static/sql-truncate.html)

### Inserting data

To insert a single value, you can include the column names, or exclude them if using all of them. The output of `VALUES` is a temporary table that is then inserted into the table declared by `INSERT INTO`.

```
-- Not specifying the columns
INSERT INTO films VALUES
    ('UA502', 'Bananas', 105, '1971-07-13', 'Comedy', '82 minutes');

-- Specifying the columns using VALUES
INSERT INTO films (code, title, did, date_prod, kind)
    VALUES ('T_601', 'Yojimbo', 106, '1961-06-16', 'Drama');
```

Inserting multiple values:

```
INSERT INTO films (code, title, did, date_prod, kind) VALUES
    ('B6717', 'Tampopo', 110, '1985-02-10', 'Comedy'),
    ('HG120', 'The Dinner Game', 140, DEFAULT, 'Comedy');
```

`VALUES` is best for inserting constant data. But when you need to generate a computed value, say the next id, you can use a `SELECT` in place of `VALUES`:

```
INSERT INTO films SELECT * FROM tmp_films WHERE date_prod < '2004-05-07';
```

[Postgres Documentation](https://www.postgresql.org/docs/current/static/sql-insert.html)

## Aggregation

`GROUP BY` partitions your data into groups or buckets where a group is a set of rows with the same values for all of the grouping columns. Aggregate functions are then applies to each of these buckets.

General syntax:

```
SELECT select_list
FROM table
WHERE search_condition
GROUP BY group_by_expression
HAVING search_condition
ORDER BY order_expression
```

* The `FROM` clause generates the data set
* The `WHERE` clause filters the data set generated by the `FROM` clause (before the grouping is performed)
* The `GROUP BY` clause aggregates the data set that was filtered by the `WHERE` clause
* The `HAVING` clause filters the data set that was aggregated by the `GROUP BY` clause
* The `SELECT` clause transforms the filtered aggregated data set, usually through aggregate functions
* The `ORDER BY` clause sorts the transformed data set

Note that columns in the `SELECT` clause that do not appear in the `GROUP BY` clause must have aggregate functions applied to them. Any column appearing in the `SELECT` clause that is not in an aggregate function *MUST* be in the `GROUP BY` clause.

Common aggregate functions:
* `COUNT`
* `SUM`
* `AVG`
* `MIN`
* `MAX`

[Here is a list of the aggregate functions in Postgres](https://www.postgresql.org/docs/10/static/functions-aggregate.html)

* Don't add unnecessary columns in the `GROUP BY` clause*

In the query below, there are four columns in the `GROUP BY`. However, `customerid` is already unique and the other columns are dependent on it. Aggregating by `columnid` alone will group the results the same way as all four columns.

```
-- Unnecessary columns in GROUP BY
SELECT c.customerid, c.custfirstname, c.custlastname, c.custstate, MAX(o.orderdate) AS lastorderdate, COUNT(o.ordernumber) AS ordercount, SUM(o.ordertotal) AS totalamount
FROM salesorderssample.customers c
LEFT JOIN salesorderssample.orders o ON c.customerid = o.customerid
GROUP BY c.customerid, c.custfirstname, c.custlastname, c.custstate

-- This query will return the exact same results because the
first last, last name and statec.customerid columns are functionally dependent on the
customerid column. There won't be a customerid with different firstname columns.
SELECT c.customerid, c.custfirstname, c.custlastname, c.custstate, MAX(o.orderdate) AS lastorderdate, COUNT(o.ordernumber) AS ordercount, SUM(o.ordertotal) AS totalamount
FROM salesorderssample.customers c
LEFT JOIN salesorderssample.orders o ON c.customerid = o.customerid
GROUP BY c.customerid
```
* When writing aggregations, only include columns in the `GROUP BY` that are actually necessary for aggregating the data. This will make it easier to understand which columns are necessary for the aggregation (in the `GROUP BY`) and solely for presentation (in the `SELECT`).

### HAVING

* The `WHERE` clause filters the data set before the aggregation is applied, whereas the `HAVING` clause filters the resulting aggregates themselves. 

* The `HAVING` clause gives you the ability to filter aggregate expressions, such as the query below.

While `HAVING` allows you to filter literal values, it is really powerful in comparing an aggregate result for a group with another aggregate value, to answer questions such as "Find the companies with net profits that are greater than the average."

Example query to answer the question of finding vendors whose average delivery time exceeds the average delivery time for all vendors:

```
SELECT v.vendname, AVG(DATE_PART('day', p.deliverydate - p.orderdate)) AS deliverydays
FROM salesorderssample.vendors v
INNER JOIN salesorderssample.purchaseorders p
    ON v.vendorid = p.vendorid
WHERE p.deliverydate IS NOT NULL
    AND p.orderdate BETWEEN '2015-10-01' AND '2015-12-31'
GROUP BY v.vendname
HAVING AVG(DATE_PART('day', p.deliverydate - p. orderdate)) > (
    SELECT AVG(DATE_PART('day', p2.deliverydate - p2. orderdate))
    FROM salesorderssample.purchaseorders p2
    WHERE p2.deliverydate IS NOT NULL
    AND p2.orderdate BETWEEN '2015-10-01' AND '2015-12-31'
)
```

One thing to note about the above query is that CTEs would simplify this greatly. You can define a CTE to reuse for both the inner and outer query.

### Complex Grouping Operations

`ROLLUP`, `CUBE` and `GROUPING SETS` allow you to group the data selected by the `FROM` and `WHERE` clauses separately by each specified grouping set and compute aggregates for each group. The only way to achieve similar results is to `UNION` multiple queries together.

For this data set:

```
SELECT * FROM inventory;

color | dimension | quantity
-------+------+-------
 Red   | L    |  10
 Blue  | M    |  20
 Red   | M    |  15
 Blue  | L    |  5
```

* `ROLLUP`: Generates aggregate results across unique combinations of the columns specified:

```
SELECT color, dimension, SUM(quantity)
FROM inventory
GROUP BY ROLLUP (color, dimension)

color | dimension | quantity
-------+------+-------
 Blue   | L    |  5
 Blue   | M    |  20
 Blue   | NULL |  25
 Red    | L    |  10
 Red    | M    |  15
 Red    | NULL |  25
 NULL   | NULL |  50
```

* `CUBE`: Generates aggregate results across unique combinations of the columns specified, plus the third dimension (totals):

```
SELECT color, dimension, SUM(quantity)
FROM inventory
GROUP BY CUBE (color, dimension)

color | dimension | quantity
-------+------+-------
 Red    | M    |  15
 Red    | L    |  10
 Red    | NULL |  25
 Blue   | M    |  20
 Blue   | L    |  5
 Blue   | NULL |  25
 NULL   | M    |  35
 NULL   | L    |  15
 NULL   | NULL |  50
```

* `GROUPING SETS`: Generates aggregate results specific to the columns in the `GROUP BY` clause, which gives you fine-grained control of the result set:

```
SELECT color, dimension, SUM(quantity)
FROM inventory
GROUP BY GROUPING SETS ((color), (dimension), ())

color | dimension | quantity
-------+------+-------
 Red    | NULL |  25
 Blue   | NULL |  25
 NULL   | L    |  15
 NULL   | M    |  35
 NULL   | NULL |  50
```

[Postgres has excellent documentation on these operations](https://www.postgresql.org/docs/10/static/queries-table-expressions.html#QUERIES-GROUPING-SETS)

### Finding maximum or minimum values without using GROUP BY

When you need to answer the question of finding a max or min record that is contained within an aggregation, you can't simply add the attribute to the `SELECT` statement because that will alter the aggregation.

```
-- We can't determine the name of the specific beer style under each aggregated category
-- because that would alter our GROUP BY and the aggregation
SELECT categoryds, MAX(abvhighnb) AS max_alcohol
FROM beerstylesexample.styles s
INNER JOIN beerstylesexample.categories cat
ON s.categoryfk = cat.categoryid
INNER JOIN beerstylesexample.countries cnt
ON s.countryfk = cnt.countryid
GROUP BY categoryds
```

One way around this is to `LEFT JOIN` the table against itself, using a comparison in the `LEFT JOIN` to only return rows where `l.abvhighnb < r.abvhighnb` results in a `NULL` value (meaning they are equal to each other).

```
SELECT categoryds, countrynm, l.stylenm, l.abvhighnb AS left_max_abv
FROM beerstylesexample.styles AS l
LEFT JOIN beerstylesexample.styles AS r
    ON l.categoryfk = r.categoryfk
    AND l.abvhighnb < r.abvhighnb
INNER JOIN beerstylesexample.categories cat
    ON l.categoryfk = cat.categoryid
INNER JOIN beerstylesexample.countries cnt
    ON l.countryfk = cnt.countryid
WHERE r.abvhighnb IS NULL
```

Another way is to use a correlated subquery, but that can often be resource-intensive.

### Avoid getting an erroneous COUNT() when using OUTER JOINs

A common problem is getting a count of the number of associated records for a table, even if there are 0 associated records. Since we always want to get one record from the left table, we need to use a `LEFT OUTER JOIN`:

```
-- Using COUNT(*) will return a 1 for a record even if the right side is NULL!
SELECT rc.recipeclassdescription, COUNT(*) AS recipe_count
FROM recipessample.recipe_classes rc
LEFT OUTER JOIN recipessample.recipes r
ON rc.recipeclassid = r.recipeclassid
GROUP BY rc.recipeclassdescription
```

```
-- Using COUNT(column_name) to count only the rows where the column value is not NULL
SELECT rc.recipeclassdescription, COUNT(r.recipeclassid) AS recipe_count
FROM recipessample.recipe_classes rc
LEFT OUTER JOIN recipessample.recipes r
ON rc.recipeclassid = r.recipeclassid
GROUP BY rc.recipeclassdescription
```

Always see if a subquery is a better performance option. This subquery returns the same values:

```
SELECT rc.recipeclassdescription, (
    SELECT COUNT(r.recipeclassid)
    FROM recipessample.recipes r
    WHERE r.recipeclassid = rc.recipeclassid
) AS recipe_count
FROM recipessample.recipe_classes rc
```

### Include Zero-Value Rows when testing for HAVING COUNT(x) < Some Number

To get zero counts, we have to start off with a `LEFT JOIN` as seen in the previous item. However, we cannot then apply a `WHERE` clause on the "right" side of a left join because it will negate the effect of the outer join (the `WHERE` clause applies its predicates after the joins, which is too late). Instead, we must move the filter into a subquery _before_ doing the join (you can also apply the filter in the `ON` clause because conditions defined in the `ON` clause are filtered before joining to the outer table).

```
SELECT r.recipetitle, COUNT(ri2.recipeid) AS ingred_count
FROM recipessample.recipe_classes rc
INNER JOIN recipessample.recipes r
ON rc.recipeclassid = r.recipeclassid
LEFT OUTER JOIN (
    SELECT ri1.recipeid, ic.ingredientclassdescription
    FROM recipessample.recipe_ingredients ri1
    INNER JOIN recipessample.ingredients i
    ON ri1.ingredientid = i.ingredientid
    INNER JOIN recipessample.ingredient_classes ic
    ON i.ingredientclassid = ic.ingredientclassid
    WHERE ic.ingredientclassdescription = 'Spice'
) AS ri2
ON r.recipeid = ri2.recipeid
WHERE rc.recipeclassdescription = 'Main course'
GROUP BY r.recipetitle
HAVING COUNT(ri2.recipeid) < 3
```

Summary:

* Looking for a count of zero will not work if you use `INNER JOIN`.
* If you filter the "right" side of a "left" join, you get the equivalent of an inner join. Push the filter into a subquery or use the `ON` predicate to filter the right side.
* Looking for a count of zero when you expect a count of 1 or more can help you identify problems in your data.

### Use DISTINCT to get distinct counts

There are three different ways to use the `COUNT()` aggregate function:

1. `COUNT(*)` returns the number of items in a group, _including null values and duplicates._
2. `COUNT(ALL <expression>)` or `COUNT(<expression>)` as `ALL` is the default, evaluates an expression for each row in a group and _returns the number of non-null values._
3. `COUNT(DISTINCT <expression>)` evaluates an expression for each row in a group and _returns the number of unique, non-null values.

You can make use of this in more interesting expressions:

```
-- One way
SELECT COUNT(*)
FROM orders
WHERE order_total > 1000

-- But we can also make use of logic in the COUNT function
-- since this use of COUNT picks up non-null, unique values
SELECT COUNT(DISTINCT CASE WHEN order_total > 1000 THEN customerid END)
FROM orders
```

Summary: 
* Use the appropriate form of the `COUNT()` function to simplify calculations.
* Consider using functions as the argument for the `COUNT()` function in order to be able to combine calculations without needing a `WHERE` clause.

### Window Functions

A "window" refers to a set of rows that surround a considered row, either preceding or following it. **Window functions do not cause rows to become grouped into a single output row like non-window aggregate calls would. Instead, the rows retain their separate identities.**

The `OVER` clause indicates that we want to use a window over the `SUM()` expression. Inside the `OVER` are two predicates: `PARTITION` specifies how the window should be divided and `ORDER BY`, which specifies the ordering of the rows inside the window, since the running totals are sensitive to the order.

```
SELECT o.ordernumber, o.customerid, o.ordertotal,
    SUM(o.ordertotal) OVER (
        PARTITION BY o.customerid
        ORDER BY o.ordernumber, o.customerid
    ) AS total_by_customer,
    -- by default, if you omit PARTITION, it will group over the entire set of rows
    SUM(o.ordertotal) OVER (
        ORDER BY o.ordernumber
    ) AS total_overall
FROM salesorderssample.orders o
ORDER BY o.ordernumber, o.customerid
```

There are many useful window functions that allow you to do things such as rank partitions or output the row number of the record within its partition.

[Postgres Documentation for the various window functions available](https://www.postgresql.org/docs/10/static/functions-window.html)

```
SELECT
    -- outputs a column with the row number ordered
    -- by orderdate-ordernumber over the entire set
    ROW_NUMBER() OVER (
        ORDER BY o.orderdate, o.ordernumber
    ) AS order_sequence,
    -- outputs a column with the row number ordered
    -- by orderdate-ordernumber when grouping by customerid
    ROW_NUMBER() OVER (
        PARTITION BY o.customerid
        ORDER BY o.orderdate, o.ordernumber
    ) AS customer_order_seqence,
    o.ordernumber, o.customerid, o.orderdate, o.ordertotal,
    -- outputs a column with the rank of the record
    -- based on ordertotal over the entire set
    RANK() OVER (
        ORDER BY o.ordertotal DESC
    ) AS order_ranking,
    -- similar to the previous column except grouped by customerid
    RANK() OVER (
        PARTITION BY o.customerid
        ORDER BY o.ordertotal DESC
    ) AS customer_order_ranking
FROM salesorderssample.orders o
ORDER BY orderdate
```

You can also specify the bounds of the window frame for the functions to be applied upon.

* `RANGE`: specify the range of the window frame with three bounding options:
  * `BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (shorthand: `UNBOUNDED PRECEDING`)
  * `BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING` (shorthand: `UNBOUNDED FOLLOWING`)
  * `BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`
* `ROWS`: specify a physical offset with the three bounding options:
  * `BETWEEN N PRECEDING and CURRENT ROW` (shorthand: `UNBOUNDED PRECEDING`)
  * `BETWEEN CURRENT ROW AND N FOLLOWING` (shorthand: `UNBOUNDED FOLLOWING`)
  * `BETWEEN N PRECEDING and N FOLLOWING`

Example (also uses the `LAG` and `LEAD` window functions:

```
SELECT
  s.customerid, s.purchaseyear, s.purchasemonth,
  LAG(s.purchasetotal, 1) OVER (
    PARTITION BY s.customerid, s.purchasemonth
    ORDER BY s.purchaseyear
  ) as previous_month_total,
  s.purchasetotal AS current_month_total,
  LEAD(s.purchasetotal, 1) OVER (
    PARTITION BY s.customerid, s.purchasemonth
    ORDER BY s.purchaseyear
  ) AS next_month_total,
  AVG(s.purchasetotal) OVER (
    PARTITION BY s.customerid, s.purchasemonth
    ORDER BY s.purchaseyear
    ROWS BETWEEN 1 PRECEDING and 1 FOLLOWING
  ) AS month_of_year_average
FROM purchasestatistics AS s -- a CTE defined elsewhere
ORDER BY s.customerid, s.purchaseyear, s.purchasemonth
```

Summary:
* Window functions are aware of the surrounding rows, which makes it easier to create running or moving aggregations than with the traditional aggregation functions and statement-level grouping.
* Window functions do not cause rows to become grouped into a single output row like non-window aggregate calls would. Instead, the rows retain their separate identities.
* Window functions are great alternatives for aggregations that need to be applied over data differently or independently.
* Window functions can be used with existing aggregate functions such as `SUM()`, `COUNT()` and `AVG()` and are enabled by including an `OVER` clause.
* The `PARTITION BY` predicate can be used to specify that grouping must be applied to the aggregation expression.
* The `ORDER BY` predicate is often important as it influences how subsequent rows will have their aggregate expression calculated.
* `ROW_NUMBER()`, `RANK()` and other ranking functions must always be windowed and therefore cannot appear without a corresponding `OVER` clause.
* Give consideration to how ties should be handled with ranking functions. If you need contiguous ranking, you should use `DENSE_RANK()` instead.
* The `ORDER BY` predicate is mandatory for this class of functions because it influences how the results will be sequenced or ranked.
* Whenever you need to change the window frame's bounding to a non-default setting, you must specify an `ORDER BY` predicate even when it is optional.
* If you need to define an arbitrary size for a window frame, you must use `ROWS`, which allows you to input how many rows preceding or following are to be included in the window frame.
* `RANGE` can accept on `UNBOUNDED PRECEDING`, `CURRENT ROW` or `UNBOUNDED FOLLOWING` as valid options.
* You can choose between `RANGE` for logical grouping of rows and `ROWS` for physical offset of the rows. IF the `ORDER BY` predicate does not return duplicate values, the results are equivalent.

[Postgres Documentation](https://www.postgresql.org/docs/10/static/tutorial-window.html)
[Syntax](https://www.postgresql.org/docs/10/static/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)

## Functions

* [Set-returning functions](https://www.postgresql.org/docs/10/static/functions-srf.html) are excellent at generating a series of numbers or timestamps, with the `generate_series` function. These are especially helpful when you need to generate a series for aggregating data, such as each month of the year, but certain dates may not have values (and would thus be missing). You can generate a table with `generate_series` to ensure all intervals are covered, even if they have zero aggregations.

* [Postgres Functions](https://www.postgresql.org/docs/10/static/sql-createfunction.html)

* The [tablefunc](https://www.postgresql.org/docs/9.2/static/tablefunc.html) modules provides functions that return tables. One interesting function is `crosstab`, which allows you to create pivot tables, where data is displayed _across_ the page, rather than down.

## Metadata

### Optimizer and EXPLAIN

Before a SQL statement is executed, the database's optimizer determines how to best run it. It creates an execution plan, which it then follows. An optimizer is analogous to a compiler: optimizers convert SQL statements into execution plans.

To display the execution plan in Postgres, use `EXPLAIN`:

```
EXPLAIN SELECT * FROM users;
```

There are a number of options you can provide:

* `ANALYZE`: Carry out the comment and show actual run times and other statistics (Default FALSE).
* `VERBOSE`: Display additional information regarding the plan (Default FALSE).
* `COSTS`: Include information on the estimated start-up and total cost of each plan node, as well as the estimated number of rows and the estimated width of each row (Default TRUE).
* `BUFFERS`: Include information on buffer usage. May only be used when `ANALYZE` is enabled (Default FALSE).
* `TIMING`: Include the actual start-up time and time spent in the node in the output. May only be used when `ANALYZE` is enabled (Default TRUE).
* `FORMAT`: Specify the output format, which can be TEXT, XML, JSON or YAML (defaults to TEXT).

[Postgres Documentation](https://www.postgresql.org/docs/10/static/sql-explain.html)

### Getting metadata about the database

When a physical data model is implemented, not only are each of the objects such as tables, columns and views created in the database, but also your system stores information about each of those objects in system tables. A set of read-only views exists on those system tables, and those views can provide information about all the tables, views, columns, procedures, constraints and everything else necessary to re-create the structure of the database.

This information is stored in `information_schema` views.

Example usage:

```
-- Get a list of tables and views
SELECT *
FROM information_schema.tables as t
WHERE t.table_type IN ('BASE TABLE', 'VIEW')
```

```
-- Get a list of constraints
SELECT *
FROM information_schema.table_constraints as tc
```

```
-- Get a list of all tables and columns used in any view
-- Useful to see is a possible change has any impacts
SELECT vcu.view_name, vcu.table_name, vcu.column_name
FROM information_schema.view_column_usage AS vcu
```

One caveat, however, is that `information_schema` does not contain 100% of the necessary metadata, and you may have to use `information_schema` in conjunction with `psql`'s `/d` command to capture all the information on your database.

[Postgres documentation on the information schema](https://www.postgresql.org/docs/10/static/information-schema.html)

### Reading an execution plan

* Whenever you read an execution plan, translate it into physical actions, analyze where you have indices that are not being used, and determine why they are not being used.
* Analyze the individual steps and consider whether they are effective. Note that efficiency is influenced by the data distribution. Consequently, there are no "bad" operations. Rather, analyze whether the operation used is appropriate for the query being used.
* Do not fixate on one query and add indices to get a good execution plan. You must consider the overall usage of the database to ensure that indices serve as many queries as possible.
* Watch out for a "mouse and elephant" situation, where the data distribution is unequal and thus requires different optimizations for an identical query. That is especially problematic when execution plans are cached and reused (typically the case with stored procedures or client-side prepared statements).

Resources:
* [Reading an EXPLAIN ANALYZE plan](https://robots.thoughtbot.com/reading-an-explain-analyze-query-plan)
* [Why Postgres won't always use an index](https://robots.thoughtbot.com/why-postgres-wont-always-use-an-index)
* [Postgres Documentation on Using EXPLAIN](https://www.postgresql.org/docs/10/static/using-explain.html)
* [Postgres Performance Tips](https://www.postgresql.org/docs/10/static/performance-tips.html)

## Cartesian Products

Cartesian Products are the result of combining all rows in one table or row set with all rows in a second table or row set. You create them using `CROSS JOIN`.

### Produce combinations of rows between two tables and flag rows in the second that indirectly relate to the first

Suppose we want to see, for each customer, which products that customer has purchased and which he has not purchased:

1. Product a list of all possible combinations of customers and products (the Cartesian Product).
2. Produce a list of all purchases each customer made.
3. Use a left join between the first table and the second to allow you to mark the actual purchases.

However, simply having a list of what each customer has purchased is not sufficient to be able to determine what the customer has not purchased. You must also have a list of all possible purchases (the Cartesian Product). When you left join this table on the left and the actual purchases on the right, you can identify what was not purchased by finding the null values on the right side.

In Postgres, ff more than one table reference is listed in the FROM clause, the tables are cross-joined (that is, the Cartesian product of their rows is formed).

[Documentation](https://www.postgresql.org/docs/10/static/queries-table-expressions.html)

```
-- Use a Cartesian Product to obtain a list of every customer and every product combination
SELECT c.customerid, c.custfirstname, c.custlastname, p.productnumber, p.productname, p.productdescription
FROM salesorderssample.customers c, salesorderssample.products p

-- You can also use CROSS JOIN (there's no difference between these two queries
SELECT c.customerid, c.custfirstname, c.custlastname, p.productnumber, p.productname, p.productdescription
FROM salesorderssample.customers c CROSS JOIN salesorderssample.products p

-- Produce a list of what products each customer has purchased
SELECT o.ordernumber, o.customerid, od.productnumber
FROM salesorderssample.orders o
INNER JOIN salesorderssample.order_details od
ON o.ordernumber = od.ordernumber

-- Listing all customers and products and flagging products already purchased by each customer
SELECT cust_prod.customerid, cust_prod.custfirstname, cust_prod.custlastname, cust_prod.productnumber, cust_prod.productname,
(CASE WHEN order_count > 0
THEN 'You purchased this!'
ELSE ''
END) AS product_ordered
FROM
(SELECT c.customerid, c.custfirstname, c.custlastname, p.productnumber, p.productname, p.productdescription
FROM salesorderssample.customers c, salesorderssample.products p) AS cust_prod
    LEFT JOIN
        (SELECT o.customerid, od.productnumber, COUNT(*) AS order_count
        FROM salesorderssample.orders o
        INNER JOIN salesorderssample.order_details od
        ON o.ordernumber = od.ordernumber
        GROUP BY o.customerid, od.productnumber) AS ord_det
    ON cust_prod.customerid = ord_det.customerid AND cust_prod.productnumber = ord_det.productnumber
ORDER BY cust_prod.customerid, cust_prod.productname    
```

An alternative approach to using a cross join is to use `IN` to determine whether the given customer purchased the given product.

Summary:
* Use a Cartesian Product to produce every possible combination of records between two tables.
* Use `INNER JOIN` to determine those combinations that actually did occur.
* Consider using `LEFT JOIN` to compare the result of the Cartesian Product to the list of combinations that actually occurred.
* You can also use an `IN` subquery in a `CASE` statement in the `SELECT` clause to product the same results as using a Cartesian Product and `LEFT JOIN`, but the relative performance depends on the amount of data and indexes.

### Understand how to rank rows by equal quantiles

Determine how the sales of products in a particular category rank with respect to one another. To determine the quintile, we need a cross join so the total number of products is available to the table that ranks sales by product.

```
-- Total sales by product
WITH prod_sale AS (
    SELECT od.productnumber, SUM(od.quantityordered * od.quotedprice) AS product_sales
    FROM salesorderssample.order_details od
    WHERE od.productnumber IN (
        SELECT p.productnumber
        FROM salesorderssample.products p
        INNER JOIN salesorderssample.categories c
        USING (categoryid)
        WHERE c.categorydescription = 'Accessories'
    )
    GROUP BY od.productnumber
),
-- rank of each category by sales
ranked_categories AS (
    SELECT c.categorydescription, p.productname, prod_sale.product_sales,
    RANK() OVER (
        ORDER BY prod_sale.product_sales DESC
    ) AS rank_in_category
    FROM salesorderssample.categories c
    INNER JOIN salesorderssample.products p
    USING (categoryid)
    INNER JOIN prod_sale
    USING (productnumber)
),
-- Total count of sold products
prod_count AS (
    SELECT COUNT(productnumber) AS num_products
    FROM prod_sale
)

-- cross join ranked_categories against the total count so the num_products value is available
-- for each product
SELECT p1.categorydescription, p1.productname, p1.product_sales, p1.rank_in_category,
CASE
    WHEN rank_in_category <= ROUND(0.2 * num_products, 0)
        THEN 'First'
    WHEN rank_in_category <= ROUND(0.4 * num_products, 0)
        THEN 'Second'
    WHEN rank_in_category <= ROUND(0.6 * num_products, 0)
        THEN 'Third'
    WHEN rank_in_category <= ROUND(0.8 * num_products, 0)
        THEN 'Fourth'
    ELSE 'Fifth'
    END AS quintile
FROM ranked_categories AS p1
CROSS JOIN prod_count
ORDER BY p1.product_sales DESC
```

Summary:
* Breaking a set of quantified data into ranking partitions can be an interesting and useful way to evaluate information.
* Use the `RANK()` window function to easily create a ranking value.
* Divide 1 by the number of groups you want to create the count multiplier for each group.

### Pair rows in a table with all other rows

Finding all possible combinations of a set of data can be very useful. Suppose we want to create a list of all combinations (unique numbers, not unique positions which is the permutation).

```
SELECT teams1.team_id AS team1_id, teams1.teamname AS team1_name,
       teams2.team_id AS team2_id, teams2.teamname AS team2_name
FROM teams AS teams1
CROSS JOIN teams AS teams2
WHERE teams2.team_id > teams1.team_id -- this only creates combinations of unique pairs not based on position
ORDER BY teams1.team_id, teams2.team_id
```

The query above generates combinations of pairs of two. You can add another `CROSS JOIN` to create pairs of three.

## Tally Tables

A tally table is a table with a single column of sequential numbers, with values starting from 1 or 0 to a maximum number appropriate for the situation. It can also be a single column of sequential dates that cover a range of interest, or something more complex to aid in "pivoting" a set of summaries. These allow us to solve problems that cannot be solved with Cartesian Products because Cartesian Products are dependent on actual values in the underlying tables, whereas tally tables cover all possibilities.

### Use a Tally Table to generate null rows based on a parameter

Suppose you want to generate `N` blank rows ahead of your data. Once way to do this is to use a recursive CTE that generates blank rows and `UNION` it with the data:

```
With RECURSIVE seq_num_tbl AS (
    SELECT 1 AS seq_num
    UNION ALL
    SELECT seq_num + 1
    FROM seq_num_tbl
    WHERE seq_num < 100
),
seq_list AS (
    SELECT seq_num
    FROM seq_num_tbl
)

SELECT ' ' AS cust_name, ' ' AS cust_street_address, ' ' AS cust_city_state, ' ' AS cust_zip_code
FROM seq_list
WHERE seq_num <= 3
UNION ALL
SELECT concat(c.custfirstname, ' ', c.custlastname) AS custname,
c.custstreetaddress,
concat(c.custcity, ', ', c.custstate, ' ', c.custzipcode) AS custcitystate, c.custzipcode
FROM salesorderssample.customers c
ORDER BY cust_zip_code
```

Another way, however, is to use a tally table to provide the number sequence. The `ztblseqnumbers` table simply contains the numbers 1 - 60.

```
SELECT ' ' AS custname, ' ' AS custstreetaddress, ' ' AS custcitystate, ' ' AS custzipcode
FROM salesorderssample.ztblseqnumbers
WHERE sequence <= 3
UNION ALL
SELECT concat(c.custfirstname, ' ', c.custlastname) AS custname,
c.custstreetaddress,
concat(c.custcity, ', ', c.custstate, ' ', c.custzipcode) AS custcitystate, c.custzipcode
FROM salesorderssample.customers c
ORDER BY custzipcode
```

And to make the parameter dynamic, use a `FUNCTION`:

```
CREATE OR REPLACE FUNCTION salesorderssample.mailing_labels(skip integer)
RETURNS Table (custname text, custstreetaddress text, custcitystate text, custzipcode text)
AS $$
    SELECT ' ' AS custname, ' ' AS custstreetaddress, ' ' AS custcitystate, ' ' AS custzipcode
    FROM salesorderssample.ztblseqnumbers
    WHERE sequence <= $1
    UNION ALL
    SELECT concat(c.custfirstname, ' ', c.custlastname) AS custname,
    c.custstreetaddress,
    concat(c.custcity, ', ', c.custstate, ' ', c.custzipcode) AS custcitystate, c.custzipcode
    FROM salesorderssample.customers c
$$
LANGUAGE SQL;

SELECT * FROM salesorderssample.mailing_labels(5) AS ml
ORDER BY custzipcode
```

[Postgres Functions](https://www.postgresql.org/docs/10/static/sql-createfunction.html)

Summary:
* Generating blank rows can be useful, particularly for reports.
* You can use either a recursive CTE or a tally table to help you generate blank rows. In some cases, using the table may be faster.
* To make it easy to supply a parameter value for the number of blank rows, create a function that accepts the parameter so that you can call it from a `SELECT` statement.

### Use a Tally Table and Window Functions for Sequencing

You can use a tally table in combination with window functions to sequence an order of data. Suppose we need to inventory the buys and sells of a stock. The buys and sells need to be properly sequenced so we match one share's buy price to its sell price. The following query does this:

```
WITH buys AS (
  SELECT
    ROW_NUMBER() OVER (
      PARTITION BY t.stock_id
      ORDER BY t.transaction_date, t.transaction_id, c.num
    ) AS transaction_seq,
    c.num AS stock_seq,
    t.stock_id,
    t.transaction_id,
    t.transaction_date,
    t.price AS cost_of_product
  FROM tally AS c
  INNER JOIN transactions AS t
  ON c.num <= t.quantity
  WHERE t.transaction_type_id = 1 -- the buy id
),
sells AS (
  SELECT
    ROW_NUMBER() OVER (
      PARTITION BY t.stock_id
      ORDER BY t.transaction_date, t.transaction_id, c.num
    ) AS transaction_seq,
    c.num AS stock_seq,
    t.stock_id,
    t.transaction_id,
    t.transaction_date,
    t.price AS cost_of_product
  FROM tally AS c
  INNER JOIN transactions AS t
  ON c.num <= t.quantity
  WHERE t.transaction_type_id = 2 -- the sell id
)

SELECT
  b.stock_id,
  b.transaction_seq,
  b.transaction_id AS buy_id,
  s.transaction_id AS sell_id,
  b.transaction_date AS buy_date,
  s.transaction_date AS sell_date,
  b.cost_of_product,
  s.revenue_of_product,
  s.revenue_of_product - b.cost_of_product AS gross_margin
FROM buys AS b
INNER JOIN sells AS s
ON b.stock_id = s.stock_id AND b.transaction_seq = s.transaction_seq
ORDER BY b.transaction_seq
```

Summary:
* Tally tables can be used in tandem with window functions to provide more ways to sequence or otherwise describe formulas that require a window.
* Non-equijoins with tally tables are useful when you need to create records out of thin air.

### Convert a value based on a range of values in a tally table

`GROUP BY` requires the aggregated buckets to have the same values. What if you want buckets for ranges, such as a numerical grade range that maps to a letter grade, ie 90 - 100 => A?

Using `GROUP BY`, as in the query below, doesn't work because it returns counts of 1 for each numerical grade.

```
WITH student_grades AS (
  SELECT stu.student_first_name AS student, sub.subject_name AS subject,
  ss.final_grade
  FROM student_subjects AS ss
  INNER JOIN students AS stu
  USING (student_id)
  INNER JOIN subjects AS sub
  USING (subject_id) 
)

SELECT subject, final_grade, COUNT(*) AS number_of_students
FROM student_grades
GROUP BY subject, final_grade
ORDER BY subject, final_grade

=>

Subject       Final Grade     Number of Students
Advanced SQL      90                  1
Advanced SQL      92                  1
...
```

Instead, we can create a tally table that maps a range of grades to a letter grade:

```
Letter Grade     Low Grade Point     High Grade Point
A+                     97                   120
A                      93                    96.99
...
```

We can now join the students and their grades to this tally table:

```
WITH student_grades AS (
  SELECT stu.student_first_name AS student, sub.subject_name AS subject,
  ss.final_grade
  FROM student_subjects AS ss
  INNER JOIN students AS stu
  USING (student_id)
  INNER JOIN subjects AS sub
  USING (subject_id) 
)

SELECT sg.student, sg.subject, sg.final_grade, gr.letter_grade
FROM student_grades AS sg
INNER JOIN grade_ranges AS gr
ON sg.final_grade >= gr.low_grade_point
AND sg.final_grade <= gr.high_grade_point
ORDER BY sg.student, sg.subject

=>

Student          Subject          Final Grade      Letter Grade
Ben             Advanced SQL          102               A+
Ben             Arithmetic             99               A+
...
```

Now, we can summarize all the marks by letter grade:

```
WITH student_grades AS (
  SELECT stu.student_first_name AS student, sub.subject_name AS subject,
  ss.final_grade
  FROM student_subjects AS ss
  INNER JOIN students AS stu
  USING (student_id)
  INNER JOIN subjects AS sub
  USING (subject_id) 
)

SELECT ag.subject, gr.final_grade, COUNT(*) AS number_of_students
FROM student_grades AG sg
INNER JOIN grade_ranges AS gr
ON sg.final_grade >= gr.low_grade_point
AND sg.final_grade <= gr.high_grade_point
GROUP BY subject, gr.letter_grade
ORDER BY subject, gr.letter_grade

=>

Subject       Letter Grade     Number of Students
Advanced SQL      A+                  2
Advanced SQL      A                   1
... 
```

### Use a date table to simplify date calculations

* For applications that are heavy on dates and date-based calculations, a date table may simplify the logic significantly, which would otherwise be contained in datetime functions.
* The date table can be extended to include application-specific domains such as working days, holidays or fiscal years.
* Because the date table is basically a dimension table, it can be heavily indexed.

## Modeling Hierarchical Data

Although the relational model is not strictly hierarchical, we often need to describe more complex relationship between entities that are hierarchical. Whenever you have requirements for modeling hierarchical data, you must make a tradeoff between data normalization and ease of querying and maintenance of metadata. There are four different models that you can use. Each modeling will work optimally depending on your answers to the following questions:

1. How much work do you want to invest in storing and maintaining the required metadata? Note that the metadata itself might not be normalized.
2. How efficient and fast should the queries on the hierarchy be?
3. Will queries on the tree search in only one direction?

### Use an Adjacency List Model as the starting point

Suppose we have employees that have supervisors. All employees have supervisors, but supervisors themselves are actually employees. We do not want to have separate tables for employees and supervisors because people could belong in both. Instead, we should create a column on the employees table with a foreign key constraint that self-references its primary key.

```
id    |     name     |     position     | supervisor
1            Amy           President          NULL
2            Tom            Manager            1
3            Alice          Manager            1
4            Bob            Associate          2
5            Lee            Associate          2
```

We can model unlimited depths of hierarchy with this model. Note that Amy is at the top-level in the hierarchy because her supervisor column is `NULL`. This is also the only one of the four models that is completely and properly normalized, requiring no metadata to maintain.

The tradeoff with this model is query performance for an arbitrary hierarchy depth. It is easy to create a query for a fixed-depth, in this case 3:

```
SELECT *
FROM employees AS e1
LEFT JOIN employees AS e2 ON e1.supervisor_id = e2.employee_id
LEFT JOIN employees AS e3 ON e2.supervisor_id = e3.employee_id
```

But if you need to query at a different depth, the query would have to be revised. And one that allows for variable depth using this model would be slow and inefficient. Therefore, it is recommended to combine the adjacency list model with one of the other models. You would use the adjacency list model to build a consistent hierarchy, then derive the required metadata to accurately represent the other models.

Summary:

* The adjacency list simply adds a column to the table and uses a FK that self-references the table's primary key. No metadata is needed.
* Always use the adjacency list model to build a consistent hierarchy that is useful for the other models.

### Use nested sets for fast querying performance with infrequent updates

It the hierarchical data does not change frequently, nested sets are a great option to obtain fast query performance.

![Nested Sets](https://github.com/paulghaddad/dotfiles/blob/master/images/nested_sets.jpg)

Each node in the hierarchy gets a set of numbers: left and right. The range of numbers available to a hierarchy is double the number of nodes (24 in the example above). The topmost node would have the difference of `(<number of nodes> * 2) - 1`. Other properties include:

* A node with no children will have a difference of only 1 in its left and right numbers.
* We can count numbers of nodes below a node with the formula `(right - (left + 1))/2`.
* We can determine all children of a given node by looking for nodes whose left and right numbers are both contained within the range of the considered node's own left and right numbers.
* We can trace the ancestry by finding nodes whose left and right numbers are not contained within the considered node's own range.

To implement this model on an existing adjacency list model, we simply have to add two columns: `lft` and `rgt`. Note that if the hierarchy changes, we'll need to rebuild these numbers, which is why this model is best for infrequent updates.

```
-- Get all children
SELECT e.*
FROM employees AS e
WHERE e.lft >= $1
AND e.rgt <= $2
```

```
-- Get all ancestors
SELECT e.*
FROM employees AS e
WHERE e.lft <= $1
AND e.rgt >= $2
```

To manage the updating of the nested sets, you'll need to use stored procedures or triggers.

Summary:

* You must maintain the nested sets model using a stored procedure to encapsulate the logic behind building the set and assigning correct left and right numbers to each node.
* The nested sets model is not good for frequent updates because changes to the hierarchy require renumbering several other nodes, likely the entire table, which makes it susceptible to deadlocking.
* Getting a count requires no lookups of other records as it can be calculated from the `lft` and `rgt` metadata columns, making the nested sets very efficient for maintaining records.
* The nested sets model works best with only a single hierarchy with a single root node. If you need multiple hierarchies and therefore multiple rootnodes, consider other models.

### Use a Materialized Path for simple setup and limited searching

A materialized path is similar to file system paths:

```
id    |     name     |     position     | supervisor   |    path
1            Amy           President          NULL            1
2            Tom            Manager            1              1/2
3            Alice          Manager            1              1/3
4            Bob            Associate          2              1/2/4
5            Lee            Associate          2              1/2/5
```

The slash is simply a placeholder to separate the keys in the `path` column.

To query for all employees under a person, you'll filter on the `path` using a `LIKE` followed by a `%` wildcard:

```
SELECT *
FROM employees
WHERE path LIKE '1/2/%'
```

You'll likely need to index the path to speed up queries. The above query is sargable because the wildcard comes at the end.

To find ancestors, you won't be able to use a sargable query. In this case, the materialized path solution may not be best.

Summary:

* Materialized path has the advantage of being fairly simple to understand and follow, because it is based on familiar metaphors such as file system paths.
* It is difficult to clearly identify the limit of the design because there is no simple way of knowing in advance if you will break the character limit of the index because a hierarchy is too deep or too wide. For that reason, you must place an arbitrary and conservative restriction on how large the hierarchy can be to avoid problems.
* The search on materialized path is effective in only one direction because you cannot create a sargable query when there are wildcards at the start or within the predicate, rather than at the end. Factor this consideration into your design.

### Use Ancestry Traversal Closure for Complex Searching

This approach is similar to the materialized path approach, except the connections are stored in a separate table, not in a column. All possible connections are recorded regardless of how many nodes there are between the two nodes considered.

Because all possible connections are enumerated in the ancestry table, you can now join the ancestry table to the data tale to trace the complete path from a given node to whatever node is of interest.

![Ancestry Traversal Closure](https://github.com/paulghaddad/dotfiles/blob/master/images/ancestry_traversal_closure.jpg)

Maintenance of the table can be a challenge, though. Records will be inserted and deleted when you change the hierarchy, but this logic can be place in a stored procedure or trigger.

To find all children for a node:

```
SELECT e.*
FROM employees e
INNER JOIN employees_ancestry a
ON e.employee_id = a.supervised_employee_id
WHERE a.supervising_employee_id = @employee_id AND a.distance > 0
```

To find all ancestors for a node:

```
SELECT e.*
FROM employees e
INNER JOIN employees_ancestry a
ON e.employee_id = a.supervised_employee_id
WHERE a.employee_id = @employee_id AND a.distance > 0
```

To find all nodes without children:

```
SELECT e.*
FROM employees e
WHERE NOT EXISTS (
  SELECT NULL
  FROM employees_ancestry a
  WHERE e.employee_id = a.supervising_employee_id AND a.distance > 0
)
```

Summary:

* Consider the ancestry closure traversal model for when you require both frequent updates and ease of searching, especially in the middle of a tree, to justify the extra complexity of maintaining an ancestry table.
* Though it is normalized, failing to keep the metadata in the ancestry table up to date could result in incorrect query results. This can be alleviated by using triggers on the `employees` table to automatically modify the ancestry table, but this is not free.