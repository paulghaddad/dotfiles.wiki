* [Data Model Design](#data-model-design)
  * [Entity-Relationship Diagrams and the Relational Model](#entity-relationship-diagrams-and-the-relational-model)
  * [Data Normalization](#data-normalization)
* [Index Design](#index-design)
* [When you can't change the design](#when-you-cant-change-the-design)

***

# Data Model Design

Good references:

[Database Design for Mere Mortals](https://www.amazon.com/Database-Design-Mere-Mortals-Hands/dp/0321884493/ref=sr_1_1?ie=UTF8&qid=1534418554&sr=8-1&keywords=database+design+for+mere+mortals)

[Postgres Tutorial](http://www.postgresqltutorial.com)

## Entity-Relationship Diagrams and the Relational Model

Describing Data: Data Models

* Data Model: A collection of concepts for describing data. It is an abstraction.
* Schema: Description of a particular collection of data, using a given data model.
* Relational Model of data:
  * Main concept: relation (table), rows, columns
  * Every relation has a schema
    * Describes the columns
    * Column names and domains (data types)

The relational model occupies the middle ground between the very simple (ie using a key-value store) and the complex (ie a document store or json), where things are nested and you have to reason about trees.

There are three levels of abstraction in a database:

![Three levels of Database Abstraction](https://github.com/paulghaddad/dotfiles/blob/master/images/bradfield/apis/three_levels_of_abstraction.png)



## Data Normalization

The normalization rules are designed to prevent update anomalies and data inconsistencies. With respect to performance tradeoffs, these guidelines are biased toward the assumption that all non-key fields will be updated frequently. They tend to penalize retrieval, since data which may have been retrievable from one record in an unnormalized design may have to be retrieved from several records in the normalized form.

### First Normal Form

All occurrences of a record type must contain the same number of fields; there should be no variable number of fields.

### Second Normal Form

This is violated when a non-key field is a fact about a subset of a key (ie a composite key). 
Take this table for example:

```
part
warehouse
quantity
warehouse_address
```

The composite key is part-warehouse, but the warehouse_address is only a fact about warehouse.

This table should be decomposed into two:

```
part
warehouse
quantity
```

```
warehouse
warehouse_address
```

### Third Normal Form

This is violated when a non-key field is a fact about another non-key field. For example:

```
employee (key)
department
location
```

department and location are non-key fields, but location is a fact about department. We should decompose:

```
employee (key)
department
```

```
department (key)
location
```

**In second and third normal forms, all fields should either be part of the key itself, or provide a fact about the _entire_ key and nothing else.

### Fourth Normal Form

A record type should not contain two or more _independent_ multivalued facts about an entity.

Consider employees, skills and languages. There are two many-to-many relationships: an employee has many skills and an employee has many languages. Thus, if we have the following table, fourth normal form is violated because there are two independent facts about employees.

```
employees
skills
languages
```

We should decompose into two record types:

```
employees
skills
```

```
employees
languages
```

Note that this applies when the fields are independent. If they are _interdependent_, then keeping them in the same record conveys important information. For example:

If an employee can only employee a skill in certain languages, then the pairing of skill and language is meaningful. For example, if someone can only cook French cuisine, but type in German and French.
```
employee
skill
language
```

### Fifth Normal Form

This form deals with cases where information can be reconstructed from smaller pieces of information, and could be maintained with less redundancy. This always involves some sort of constraint imposed on the data, such as agents may only sell a product for a single company.



## Ensure all tables have a primary key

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

## Eliminate redundant storage of data items

Databases should be normalized.

* A goal of database normalization is the elimination of redundant data and minimizing resource use when processing data.
* By eliminating redundant data, you eliminate insert, update and delete anomalies.
* By eliminating redundant data, you minimize the occurrence of inconsistent data.

## Get rid of repeating groups

If you see table attributes such as address1, address2, etc, this is a repeating group.

* A goal of database normalization is the elimination of repeating groups of data and minimizing the schema change.
* By eliminating repeating groups of data, you can use indexing to prevent accidental duplication of data, and you great simplify any queries needed.
* Removing repeating groups of data makes the design more flexible because adding a new group simply requires adding another row of data, not changing the table design to add more columns.

## Store only one property per column

It is not a good idea to store more than one property value in a single column (ie storing street, city, state and zip in one column) because that makes it difficult to isolate that property value when performing searches or aggregating values. Fundamentally, you should consider putting important individual properties in their own columns.

* Correct table design assigns each individual property to its own column, because when a column contains multiple properties, searching and grouping become difficult if not impossible.
* For some applications, the need to filter the parts in columns such as address or phone number may dictate the level of granularity.
* When you need to reassemble properties for a report or a printed listing, use concatenation.

## Storing calculated data is usually a bad idea

Calculated data may result from the same table (order total  = order quantity * order price), or require a lookup on another table.

* Many systems let you define calculated columns when you define your table, but you need to be aware of the performance implications, particularly when using non-deterministic expressions or functions.
* YOu can also define calculated columns as regular columns and then maintain them with triggers, but the code to do so may be complex.
* Calculated columns cause additional overhead in your database system, so use them only when the benefits outweigh the costs.
* Most of the time, you will want to create an index on the calculated columns to reap some benefits in exchange for increased storage and slower updates.
* Using views to define calculations is often a desirable alternative to actually storing calculations on a table for cases where indexing does not apply.

## Define foreign keys to protect referential integrity

The database system knows how to enforce data integrity when inserting or changing a table on the "many" side of a relationship or changing or deleting a table on the "one" side of a relationship. You need to ensure that or child rows can be created that contain an invalid or missing parent_id. It it is possible to change the parent record's id in the parent table, you want to be sure that the value propagates (`ON UPDATE CASCADE`) to all related child rows. And if a user attempts to delete a parent row that has related rows in the child table, you want to ensure that either the deletion of the parent row is disallowed, or that all related rows in the child table are also deleted (`ON DELETE CASCADE`).

* Making foreign keys explicit helps ensure data integrity between related tables by ensuring that no child row exists without a matching parent row.
* Attempting to add a `FOREIGN KEY` constraint in tables that contain data will fail if data exists that violates the constraint.
* Create an index to cover the `FOREIGN KEY` constraint.

## Make sure table relationships make sense

It is the business that dictates whether a data model is correct, and you need to factor in the application's design. This is often a challenge because people are more likely to allow the application to drive the data model design when it should actually be the other way around. In reality, choose one data model over another usually entails significant changes in how one should design the applications that will use the database. These changes can influence the costs and time to market for the application.

* Carefully examine whether it really makes sense to combine tables that appear to contain similar columns in order to simplify relationships.
* You can create a join between columns in two tables as long as the data types match (or can be implicitly casted), but a relationship is valid only if the columns are in the same domain. However, it is optimal to have the same data types on both sides of the join.
* Check whether you are in fact dealing with structured data before including it in your data model. If the data is semi-structured, make the necessary provisions (JSON documents).
* It is usually helpful to clearly identify the goals of a data model to help you assess whether a given design justifies the added complexity or anomalies due to simplifications and the design of the applications using the data model.

## When 3NF is not enough, normalize more

* Higher normal forms are likely to be already achieved in most data models. Therefore, you need to watch for cases where higher normal forms are explicitly violated. It is more likely for tables that have composite keys or participate in several many-to-many relationships.
* Fourth normal form can be violated by the special case where all possible combinations of two unrelated attributes on an entity must be enumerated for that entity.
* Fifth normal form deals with ensuring that all join dependencies are implied by candidate keys, meaning that you should be able to constrain what are valid values for a candidate key based on the individual elements. This can happen only if the key is composite.
* Six normal form deals with reducing the relations to only one non-key attribute generally, thus resulting in an explosion of tables, but enabling us to never need to define a nullable column.
* Testing for lossless decomposition can be an effective tool for detecting if your table violates higher normal forms.

## Use denormalization for information warehouses

In normalized data models, performance is usually better because the tables are small enough to fit into the buffer. Because the data is located in a single place, updates and inserts are fast. And because the data is not duplicated, there is less need for heavy-duty `GROUP BY` and `DISTINCT` queries.

These arguments only apply to applications that are write-intensive. For read-heavy applications such as data warehouses, there is likely little to no write load and a high read load. A concern with fully normalized tables is that normalized data means joins between tables. The more joins there are, the more difficult it is for the optimizer to find the best possible execution plan, which hurts the performance of reads.

Denormalized databases work well under heavy read loads, because the data is present in fewer tables and the need for joins is low or non-existent, thus resulting in faster selects. A single table with all the required data also allows for much more efficient index usage. If the columns are indexed properly, results can be filtered and sorted quickly using those indexes without reading the wide table directly. Also, because writes are infrequent, there is no concern about too many indexes dramatically affecting write performance. You can, if necessary, index every column in the table to dramatically improve search and sort performance.

* Decide what data to duplicate and why.
* Plan how to keep the data in sync.
* Refactor the queries to use the denormalized fields.

# Index Design

## Factor in Nulls when creating indexes

When you index a column, you need to consider whether the column contains null values and understand how your database system treats null values in indexes.

In Postgres, nulls are not allowed within a primary key; it also treats null values as being unequal. Therefore, you can create a `UNIQUE` index and insert several null values into the column covered by the `UNIQUE` index. Postgres includes null values in the index, but you can exclude them by defining a `WHERE` predicate:

```
CREATE INDEX cust_phone_idx
  ON customers(cust_phone_number)
  WHERE cust_phone_number IS NOT NULL
```

Finally, Postgres does not convert a zero-length string to `NULL` or vice versa and considers the two things to be different.

Summary:

* Consider whether a column you want to index will contain null values.
* If you want to search for null values, but the majority of values in the column are likely to be `NULL`, it is better not to index the column. It may also be an indication that redesign of the table is warranted.
* When you want to be able to search for values on a column more quickly, but the majority of the values will be `NULL`, build the index without null values if your database supports it.
* Every database system supports null values in indexes differently. Be sure you understand the options for your database system before considering building an index on a column that may contain null values.

## Carefully consider creation of indexes to minimize index and data scanning

A common problem is a lack of indexes or having incorrect indexes, which results in processing more data to find the results of a query. These issues are _index scans_ and _table scans_, which occur when the engine has to scan the index or data pages to find the appropriate records, as opposed to a _seek_, where an index is used to pinpoint the records that are needed for the query.

Queries can use indexes in two ways.

1. Suppose we run `SELECT * FROM users WHERE id = 1`. This will do a unique index seek of the primary key, then enter the table from the index to return everything for the query (in `EXPLAIN`, this will have `INDEX SCAN using...`).

2. If instead we run `SELECT id FROM users WHERE id = 1`, then the engine just needs to reference the index and not enter the table because the index contains the needed data (in `EXPLAIN`, this will have `INDEX ONLY SCAN using...`).

There is also a difference where a value in the index is unique. If it's unique, the engine can refer to the index and stop looking once it finds the value. If it's not unique, such as `SELECT state FROM users WHERE state = 'OH'`, then the engine has to look through the entire index to find all matches.

Be aware that many indexes do not speed up retrieval and can actually slow down updates. A problem is that whenever you update an indexed column, you force an update to one or more "index tables", which means more disk reads and writes. Because indexes are highly organized, making updates to them is often more expensive than the update to the table.

### Types of indexes

B-tree indexes are more common. Postgres has a number of other index types, [referenced here](https://www.postgresql.org/docs/10/static/indexes-types.html).

### Factors to consider when indexing

* If a column is not typically included in a `WHERE` clause, there is little benefit in having it indexed.
* If a column has low cardinality (a large percentage of the index entries all have the same value), there is little benefit in having it indexed.
* If an index will not result in the database engine reading less than a minimum percentage of the table, the engine will not use the index.
* An index only makes sense if the table is large. Most engines load small tables into memory. And once there, searching it goes quickly.
* When searching multiple indexes, individual indexes on the columns may work, or a [multi-column index](https://www.postgresql.org/docs/10/static/indexes-multicolumn.html) may be needed (see discussion [here](https://www.postgresql.org/docs/10/static/indexes-bitmap-scans.html) and [here](https://www.postgresql.org/docs/10/static/indexes-index-only-scans.html). Also note the order in which the columns are specified in creating a multi-column index matters.

Summary:

* Analyze your data so that the appropriate indexes are created to improve performance.
* Ensure that the indexes you have created are, in fact, going to be used.

## Use indexes for more than just filtering

Whether or not a column is indexed can affect how efficiently joins between tables get executed. The `JOIN` operation allows the data from a normalized data model to be transformed into a denormalized form for a specific processing purpose. Because `JOIN` operations combine data that is scattered through many tables, thus needing more reads from different pages, they are particularly sensitive to disk seek latencies, so proper indexing can have a great impact on response times.

There are three common join algorithms [see reference](https://www.postgresql.org/docs/9.5/static/planner-optimizer.html):

* Nested loops
* Hash join
* Sort-merge join

All process two tables at a time. A SQL query involving more tables requires multiple steps. First, an intermediate result set is built by joining two tables, then that result set is joined with the next table, etc.

### Nest loops join

Think of this as two nested queries: the outer (driving) query fetches the results from one table, and the second query fetches the corresponding data from the other table for each row of the driving query. Nested loops joins, therefore, work best with indexes on the columns being joined. They deliver good performance if the driving query returns a small result set, otherwise the optimizer will likely choose a different join algorithm.

### Hash join

Hash joins load the candidate records from one side of the join into a hash table that can be probed very quickly for each row from the other side of the join. Tuning a hash join requires an entirely different indexing approach from the nested loops join. Because the join is done using the hash table, there is no need to index the columns that are being joined. The only indexes that can improve the performance of a hash join are on columns in the `WHERE` predicate or the `ON` predicate of joins. In fact, that is the only time when a hash join uses an index. Realistically, the performance of hash joins is achieved by reducing the size of the hash table either horizontally (fewer rows) or vertically (fewer columns).

### Sort-merge join

A sort-merge join requires that both sides of the join be sorted by the join predicates. It then combines the two sorted lists like a zipper. In many ways, a sort-merge join is similar to a hash join. Indexing the join predicates alone is useless, but there should be an index for the independent conditions to read all candidate records in one shot. THere is one aspect, however, that is unique to the sort-merge join: the join order does not make any difference, not even for performance. For the other algorithms, the direction of the outer joins (left or right) implies the join order. However, that is not the case for sort-merge joins. THe sort-merge join can even do a full join at the same time.  Although the sort-merge join performs well once the inputs are sorted, it is seldom used because sorting both sides is very expensive. However, if there is an index corresponding to the sort order, the sort operations can be avoided entirely, and the sort-merge is best. Otherwise, the hash join needs to pre-process only one of the join, and is superior in many cases.

Summary:

* Whether or not columns in `WHERE` clauses are included in indexes has an impact on the performance of the query.
* Whether  or not columns in `SELECT` clauses are indexed can also affect the efficiency of the query.
* Whether or not a column is indexed can affect how efficiently joins between tables get executed.
* Indexes can also have an impact on the efficiency of `ORDER BY` clauses.
* The existence of multiple indexes can have an impact on write operations.

## Be cautious of triggers

Triggers are stored procedures that are run automatically whenever a `DELETE`, `INSERT` or `UPDATE` is performed. In Postgres, you can also use the `PL/pgSQL` languages to run "stored procedures."

In most cases, using database constructs, such as constraints, foreign keys, checks, actions (`CASCADE`, `NO ACTION`, `SET NULL`, `SET DEFAULT`, accomplish the same thing triggers are used for an are more efficient.

[Postgres Reference for contraints/actions](https://www.postgresql.org/docs/10/static/ddl-constraints.html)
[Postgres Reference for triggers](https://www.postgresql.org/docs/10/static/sql-createtrigger.html)

As with many things in databases, there are several ways of achieving the same results. Although triggers are one approach to maintaining data, they may not be the best, as noted above. However, there are cases where they are appropriate:

* Maintenance of duplicate or derived data: Denormalized databases generally introduce data redundancy. You can keep the data synchronized through triggers.
* Complex column constraints: If a column constraint depends on other rows within the same table, or rows in other tables, a trigger is the best method for that column constraint.
* Complex defaults: You can use a trigger to generate default values based on data in other columns, rows or tables.
* Inter-database referential integrity: When related tables are found in two different databases, you can use triggers to ensure referential integrity across the databases.

Summary:

* Because performance is usually better with constraints and with calculated columns using built-in features when you create a table, using constraints or the built-in features for calculated columns should be the default approach.
* Triggers are generally not portable: it is difficult to create a trigger for one DBMS and expect it to run without modification on another DBMS.
* Use triggers only when absolutely necessary. If possible, ensure that the triggers are idempotent.

## Use a partial index to include or exclude a subset of data

A partial index is a non-clustered index that contains only a subset of the number of rows contained in a table. They are typically much smaller than traditional non-clustered indexes which have a 1:1 ratio between the number of rows in the table and the number of rows in the index. So a partial index can provide both performance and storage advantages because there are fewer rows in the index, and therefore less I/O is required.

[Postgres Documentation](https://www.postgresql.org/docs/10/static/indexes-partial.html)

Summary:

* Partial indexes are useful to preserve space when the index is useful for only a small fraction of the rows.
* Partial indexes can be used to implement unique constraints on a subset of rows (ie, `WHERE active = TRUE`).
* Partial indexes can be used to avoid a sort operation.
* Consider whether partitioning your table can offer benefit similar to a partial index without the overhead of maintaining another index.

## Use declarative constraints 

SQL constraints provide a way to specify rules for the data in a table. For any data action (Insert, Delete, Update), all constraints are checked. If there are any violations of those constraints, the action is aborted.

* `NOT NULL`
* `UNIQUE`
* `PRIMARY KEY`
* `FOREIGN KEY`
* `CHECK`
* `DEFAULT`

There are alternative ways to enforce referential integrity other than constraints. It can be enforced through procedural referential integrity, where rules are checked using procedural code, with the following mechanisms:

* Code in the client application
* Stored procedures
* Triggers

It is not a good idea to enforce and maintain referential integrity is the application. Enforcing and maintaining business rules and relationships in the data is part of the data model, and the responsibility belongs to the database. Data rules should be separated from the application.

Summary:

* Consider using constraints to enforce data integrity.
* The query optimizer can use constraint definitions to build high-performance query execution plans.

# When you can't change the design

## Use views to simplify what cannot be changed

Views are simply a composition of a table in the form of a predefined SQL query on one or many tables or other views. 

Consider using views in the following situations:

* Solving some denormalization issues.
* "Normalizing" a table that contains repeating groups.
* Focus on specific data.
* To simplify or clarify column names.
* To bring data together from different tables.
* To simplify data manipulation.
* To protect sensitive data.
* Provide backward compatibility.
* To customize data.
* To provide summarizations.
* To export and import data.

Summary:

* Use views to structure data in a way that users will find natural or intuitive.
* Use views to restrict access to the data such that users can see (and sometimes modify) exactly what they need and no more. Remember to use `WITH CHECK OPTION` when necessary.
* Use views to hide and reuse complex queries.
* Use views to summarize data from various tables that can be used to generate reports.
* Use views to implement and enforce naming and coding standards, especially when working with legacy database designs that need to be updated.

[Postgres Reference](https://www.postgresql.org/docs/10/static/sql-createview.html)

## Use ETC to turn non-relational data into information

ETL: Extract; Transform; Load. A set of procedures or tools to extract data from an external source. Transform it to conform to relational design rules or to conform to other requirements. Then Load it into your database for further use or analysis.

Summary:

* ETL tools allow you to import non-relational data into your database with less effort.
* ETL tools help you reformat and rearrange imported data so that you can turn it into information.
* Most database systems offer some level of ETL tools, and there are also commercial tools available.

## Create summary tables and maintain them

Although views can be used to simplify complex queries, depending on the volume of data, there are times when it may be more appropriate to create summary tables.

One way to do this is to create a table that summarizes your data, and write triggers to update the summary table every time something changes in the underlying table(s). However, if these tables are frequently modified, this can be processor intensive.

Another approach is to use a stored procedure to refresh the summary table on a regular basis: delete all existing data rows and reinsert the summarized information.

Summary:

* Storing summarized data can help minimize the processing required for aggregation.
* Using tables to store the summarized data allows you to index fields containing the aggregated data for more efficient queries on aggregates.
* Summarization works best on tables that are more or less static. If the source tables change too often, the overhead of summarization may be too great.
* Triggers can be used to perform summarization, but a stored procedure to rebuild the summary table is usually better.