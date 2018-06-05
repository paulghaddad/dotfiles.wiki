# SQL

* [Relational Algebra](#relational-algebra)
* [Filtering](#filtering)


***

## Relational Algebra

There are eight main operations you can perform in SQL:

1. `SELECT`: Selection and filtering of rows to obtain a subset. You use a combination of the `FROM` clause with the `WHERE` or `HAVING` clause.

![SELECT Operation](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/select.jpg)

## Filtering

* The following operators can be used in making comparisons: `= <> (not equal) > < >= <=`.
* Use parentheses to build complex comparisons: `SELECT * FROM people WHERE (age > 10 AND age < 20) AND (country = 'US' OR country = 'Canada')`.
* `BETWEEN`: Used to filter records in a range, such as: `SELECT title FROM films WHERE release_year BETWEEN 1994 AND 2000;`
* `IN`: Used to succinctly filter multiple values. `WHERE id IN (1, 2, 3)`
* `LIKE` and `NOT LIKE`: Allow you to filter on patterns. There are two wildcard characters:
  * `%`: matches 0, 1, or more values in a text.
  * `_`: matches exactly one value in a text.