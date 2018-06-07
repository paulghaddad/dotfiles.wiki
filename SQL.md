# SQL

* [Relational Algebra](#relational-algebra)
* [Filtering](#filtering)
* [Aggregation](#aggregation)


***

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

## Aggregation

