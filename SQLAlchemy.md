* [Overview](#overview)
* [Engine](#engine)
* [Connection Pools](#connection-pools)
* [Mappings](#mappings)
* [MetaData](#metadata)
* [Relationships](#relationships)
* [Session](#session)
* [Querying Data](#querying-data)
* [Deleting and Cascades](#deleting-and-cascades)
* [Joins](#joins)
* [Exceptions](#exceptions)
* [Transactions](#transactions)
* [Resources](#resources)

***

# Overview

![Structural Overview](https://github.com/paulghaddad/dotfiles/blob/master/images/sqlalchemy/overview.png)

SQLAlchemy is structured as components that are built on top of each other. So the ORM is a layer above Core, and goes through the Core to do its work.

* DBAPI: Underlying Python abstraction to work with databases.
* Core:
  * Engine: a registry that provides connectivity to a particular database server.
  * Dialect: interprets generic SQL and database commands in terms of a specific DBAPI and database backend.
  * Connection Pool: holds a collection of database connections in memory for fast reuse.
  * SQL Expression Language: Allows SQL statements to be written using Python expressions.
  * Schema/Types: Uses Python objects to represent tables, columns and datatypes.
* ORM:
  * Allows construction of Python objects that can be _mapped_ to relational database tables.
  * Transparently persists objects into their corresponding database tables using the *Unit of Work* Pattern.
  * Provides a query system that loads objects and attributes using SQL generated from mappings.
  * Builds on top of the Core: uses the Core to generate SQL and talk to the database.

# DBAPI

* psycopg is the Postgres adapter for the the DBAPI.

Resources:
* [Talk](https://www.egenix.com/library/presentations/EuroPython2008-Using-the-Python-Database-API/)
* [psycopg](http://initd.org/psycopg/docs/)

# Engine

* An [engine](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#connecting) is used to connect to a database. [`create_engine()`](https://docs.sqlalchemy.org/en/13/core/engines.html#engine-creation-api) creates an instance of an engine.
* An engine instance references both a Dialect and Pool, which together interpret the [DBAPI](https://docs.sqlalchemy.org/en/13/glossary.html#term-dbapi) module functions as well as the behavior of the database.
* An engine creates a [Dialect](https://docs.sqlalchemy.org/en/13/core/internals.html#sqlalchemy.engine.interfaces.Dialect) object and a [Pool](https://docs.sqlalchemy.org/en/13/core/pooling.html#sqlalchemy.pool.Pool) object. The Dialect object is tailored to the particular database, while the Pool object that will establish a connection to the database.
* An engine can be used to interact directly with the database, or can be passed to a `Session` object to work with the ORM.
  * When you use the engine to directly interact with the db, you are responsible for opening and closing connections to it: [reference](https://docs.sqlalchemy.org/en/13/core/connections.html#basic-usage).

# Connection Pools

* [Pooling](https://docs.sqlalchemy.org/en/13/core/engines.html#pooling): The engine asks the connection pool for a connection when `connect()` or `execute()` are called. There is a default connection pool, `QueuePool`, that opens connections to the database on an as-needed basis. You should create a single engine instance that will open concurrent connections rather than creating a new engine instance for every connection you need.
* [Documentation](https://docs.sqlalchemy.org/en/13/core/pooling.html)
* You can customize the connection pool by passing in certain arguments to `create_engine`.

# Mappings

* [Mapping Documentation](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#declare-a-mapping)
* When using the ORM, we need to describe our tables and then map classes to those tables.
* We create a `declarative_base_class` whose purpose is to maintain a catalog of classes and tables. An application should create a single instance of this base class and import it in a common module.
* Once the base is created, you can create mapped classes in terms of it through inheritance.
* Each mapped class will have a `__table__` attribute that returns a `Table` object.
* Declarative will do three things when creating a mapped class:
  * Use a Python metaclass to perform activities after the class declaration.
  * Create a `Table` object according to the class we created.
  * Associate the `Table` object to our class with a `Mapper` object.
* [`Table`](https://docs.sqlalchemy.org/en/13/core/metadata.html#sqlalchemy.schema.Table) objects are part of a larger collection: [`MetaData`](https://docs.sqlalchemy.org/en/13/core/metadata.html#sqlalchemy.schema.MetaData) objects.

# MetaData

* We can obtain the `MetaData` object through our declarative base instance:

```
Base.metadata
``` 

* The `MetaData` object is a collection of `Table` objects and their associated schema constructs. It has a number of schema altering operations, including:
  * `create_all()`
  * `drop_all()`


* When building mapped classes, refer to this [page](https://docs.sqlalchemy.org/en/13/core/metadata.html) of the documentation. It covers describing tables, columns, foreign keys, and working with schemas.
* The documentation on [Column and Data Types](https://docs.sqlalchemy.org/en/13/core/type_basics.html) covers how to describe individual columns.
* See the documentation on [Constraints and Indexes](https://docs.sqlalchemy.org/en/13/core/constraints.html#metadata-foreignkeys) on how to specify them tables and columns.

# Relationships

* To create a relationship, you have to do two things:
  * Add a `ForeignKey` as an attribute to the referenced column.
  * Add a `relationship` directive to the related class that tells the ORM to link the class to the related class. A relationship directive should also be added to the class on the other side of the relationship.

```
from sqlalchemy import Integer, ForeignKey, String, Column
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import relationship

Base = declarative_base()

class User(Base):
    __tablename__ = 'user'
    id = Column(Integer, primary_key=True)
    name = Column(String)

    addresses = relationship("Address", back_populates="user")

class Address(Base):
    __tablename__ = 'address'
    id = Column(Integer, primary_key=True)
    email = Column(String)
    user_id = Column(Integer, ForeignKey('user.id'))

    user = relationship("User", back_populates="addresses")
```

* `back_populates` tells each relationship about the other side of the relationship. This also establishes bi-directional behavior, such as when you append an object on one side of the relationship, it is reflected on the other.
* In contrast, the old `back_ref` attribute is only needed on one side of the relationship. It is a shortcut for adding `relationship` to the other side of the relationship. Remember, when the `backref` keyword is used on a single relationship, it’s exactly the same as if the above two relationships were created individually using `back_populates` on each.

# Session

* The session serves as the ORM's handle to the database.
* You create a factory class that creates session instances:

```
from sqlalchemy.orm import sessionmaker
Session = sessionmaker(bind=engine) # create the session factory

session = Session() # create a new session instance
```

* Each session instance will retrieve a database connection from the pool when it's used, and hold onto it until we do a commit, rollback or close it.
* The Session is capable of having a lifespan across many transactions, though only one at a time. We refer to these two concepts as `transaction scope` and `session scope`.
* Session lifecycle tips:
  * As a general rule, keep the lifecycle of the session separate and external from functions and objects that access and/or manipulate database data. This will greatly help with achieving a predictable and consistent transactional scope.
  * Make sure you have a clear notion of where transactions begin and end, and keep transactions short, meaning, they end at the series of a sequence of operations, instead of being held open indefinitely.
  * As a general rule, the application should manage the lifecycle of the session externally to functions that deal with specific data. This is a fundamental separation of concerns which keeps data-specific operations agnostic of the context in which they access and manipulate that data.

Documentation:
* [Session Tutorial](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#creating-a-session)
* [Session Basics](https://docs.sqlalchemy.org/en/13/orm/session_basics.html#session-basics)
* [Session FAQ](https://docs.sqlalchemy.org/en/13/orm/session_basics.html#session-frequently-asked-questions)

# Using the Session

## Adding New or Existing Items

* Use `add()` to place instances in the session.

```
user1 = User(name='user1')
user2 = User(name='user2')
session.add(user1)
session.add(user2)

session.commit()     # write changes to the database
```

* Use `add_add()` to add multiple items at once.

```
session.add_all([item1, item2, item3])
```

* `add()` will cascade with the [#save-update](https://docs.sqlalchemy.org/en/13/orm/cascades.html#save-update) cascade.
* Use `session.dirty` to see a modified `IdentitySet`.
* Use `session.new` to see pending objects.
* Use `session.commit()` to commit and end the transaction. `commit()` flushes the remaining changes to the database, and commits the transaction. The connection resources referenced by the session are now returned to the connection pool. Subsequent operations with this session will occur in a new transaction, which will again re-acquire connection resources when first needed.
* Object instances also have [object states](https://docs.sqlalchemy.org/en/13/orm/session_state_management.html#quickie-intro-to-object-states):
  * Transient
  * Pending
  * Persistent
  * Deleted
  * Detached
* To see the current state of an object, the `inspect()` method is very useful:

```
# Loop through all states
for state in ['transient', 'pending', 'persistent', 'deleted', 'detached']:
    print(f'{state}: {getattr(insp, state)}')

# get status of a particular state
insp.transient
insp.pending
insp.persistent
insp.deleted
insp.detached

# see if the object has modifications
insp.modified

# see which attributes have changes
for attr, attr_state in insp.attrs.items():
    if attr_state.history.has_changes():
        print(f'{attr}: {attr_state.value}')
        print(f'(History: {attr_state.history}\n')

```

* Flushing vs. Committing
  * When the Session is used with its default configuration, the flush step is nearly always done transparently. Specifically, the flush occurs before any individual Query is issued, as well as within the `commit()` call before the transaction is committed. It also occurs before a `SAVEPOINT` is issued when `begin_nested()` is used.
  * Regardless of the autoflush setting, a flush can always be forced by issuing flush(): `session.flush()`
  * The flush process always occurs within a transaction. So there can be multiple flushes within a transaction. Commits or rollbacks then end the transaction.
  * `commit()` is used to commit the current transaction. It always issues flush() beforehand to flush any remaining state to the database
* Rollbacks
  * `rollback()` rolls back the current transaction.
* Closing
  * The `close()` method issues a expunge_all(), and releases any transactional/connection resources. When connections are returned to the connection pool, transactional state is rolled back as well.
* There are also [bulk operation methods](https://docs.sqlalchemy.org/en/13/orm/persistence_techniques.html#bulk-operations) available on the session, but keep in mind they bypass many of the ORM features for increased performance.
* Documentation:
  * [Adding and Updating Objects Tutorial](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#adding-and-updating-objects()
  * [Basics of Using a Session](https://docs.sqlalchemy.org/en/13/orm/session_basics.html#basics-of-using-a-session)
    * Querying
    * Adding New or Existing Items
    * Deleting
    * Flushing
    * Committing
    * Rolling Back
    * Closing
  * [Session State Management](https://docs.sqlalchemy.org/en/13/orm/session_state_management.html)

## Querying Data

* If we use `all()`, we get back all the records at once.
* Basic queries:
  * When we pass in specific columns to the `query` method, it will return named tuples.
  * Use `label` to control the column names returned
  * Use `order_by` for ordering and `desc` to order in descending order.
  * Use the `func` module to use SQL functions, such as `COUNT` and `SUM`.
  * `filter` can take in a number of operators:
    * `==`
    * `!=`
    * `LIKE`
    * `ILIKE`
    * `IN`
    * `NOT IN`
    * `IS NULL`
    * `IS NOT NULL`  
    * `AND`
    * `OR`
    * `MATCH`: uses `MATCH` or `CONTAINS` SQL keywords
  * `gruop_by` for using aggregate functions.
  * A key point is that the `Query` object is fully generative, meaning that most method calls return a new Query object upon which further criteria may be added. 
```
session.query(User)
=> returns mapper class instances

session.query(User.name, User.fullname)
=> returns named tuples

session.query(User.name.label('name_label')).all()

# filter_by
>>> for name, in session.query(User.name).\
...             filter_by(fullname='Ed Jones'):
...    print(name)
ed

# filter
>>> for name, in session.query(User.name).\
...             filter(User.fullname=='Ed Jones'):
...    print(name)
ed

# The Query object is generative
>>> for user in session.query(User).\
...          filter(User.name=='ed').\
...          filter(User.fullname=='Ed Jones'):
...    print(user)
<User(name='ed', fullname='Ed Jones', nickname='eddie')>
```

* Returning lists and scalars
  * `all()`
  * `first()`: applies a `LIMIT` of 1
  * `one()`: fully fetches all rows and returns a record if one found, or an error if 0 or multiple records found.
  * `one_or_none()`: Like `one()` except returns `None` if multiple records found.
  * `scalar`: invokes `one()` and returns the first column of the row.
  * Tips:
    * Use the iterable version of the query over the `all()` method, and operate one record at a time over the result set.
    * To get a single record, use `first()` over `one()` or `scalar()`. Only use `one()` if there must be one and only one result.
    * Use `scalar()` sparingly.

  
* Documentation
  * [Querying Tutorial](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#querying)
    * Common Filter Operations
    * Returning Lists and Scalars
    * Textual SQL
    * Counting

# Deleting and Cascades

* Use the `delete` method:

```
>>> session.delete(jack)
SQL>>> session.query(User).filter_by(name='jack').count()
0
```

* But notice that any associated objects don't reflect this. You must tell SQLAlchemy to delete related objects.
* To do this, you must configure the `delete/delete-orphan` cascade option on the parent object:

```
class User(Base):
...     __tablename__ = 'users'
...
...     id = Column(Integer, primary_key=True)
...     name = Column(String)
...     fullname = Column(String)
...     nickname = Column(String)
...
...     addresses = relationship("Address", back_populates='user',
...                     cascade="all, delete, delete-orphan")
...
...     def __repr__(self):
...        return "<User(name='%s', fullname='%s', nickname='%s')>" % (
...                                self.name, self.fullname, self.nickname)

>>> class Address(Base):
...     __tablename__ = 'addresses'
...     id = Column(Integer, primary_key=True)
...     email_address = Column(String, nullable=False)
...     user_id = Column(Integer, ForeignKey('users.id'))
...     user = relationship("User", back_populates="addresses")
...
...     def __repr__(self):
...         return "<Address(email_address='%s')>" % self.email_address
```

* Cascades refer to how operations performed on a “parent” object relative to a particular Session should be propagated to items referred to by that relationship (e.g. “child” objects).
* There are six cascade types:
  * `save-update`: if an object is placed in a session, all objects associated with it are also added to the session.
  * `delete`: indicates that when a “parent” object is marked for deletion, its related “child” objects should also be marked for deletion.
  * `delete-orphan`: adds behavior to the `delete` cascade, such that a child object will be marked for deletion when it is de-associated from the parent, not just when the parent is marked for deletion. 
  * `merge`: propagates `session.merge()` to child objects.
  * `refresh-expire`: propagates `session.expire()` to child objects.
  * `expunge`: propagates `session.expire()` to child objects.
* The defaults are `save-update` and `merge`.
* If a child object should only exist if they are attached to a parent, the `delete` and `delete-orphan` cascades should be added.
* The `all` keyword applies the `save-update`, `merge`, `refresh-expire`, `expunge`, `delete`. You'll typically see it combined with `delete-orphan` to indicate that the child object should follow along with its parent in all cases, and be deleted once it is no longer associated with that parent: `cascade="all, delete-orphan"`.
* This cascade functionality is difference from that at the database level. The database is far more efficient. See the green box in this [section](https://docs.sqlalchemy.org/en/13/orm/cascades.html#delete). You can take advantage of this by using the `passive_deletes` option in conjunction with correctly configured foreign key constraints.

```
class MyClass(Base):
    __tablename__ = 'mytable'
    id = Column(Integer, primary_key=True)
    children = relationship("MyOtherClass",
                    cascade="all, delete-orphan",
                    passive_deletes=True)

class MyOtherClass(Base):
    __tablename__ = 'myothertable'
    id = Column(Integer, primary_key=True)
    parent_id = Column(Integer,
                ForeignKey('mytable.id', ondelete='CASCADE')
                    )
```

Documentation:
* [Configuring the delete-delete orphan Cascade](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#configuring-delete-delete-orphan-cascade)
* [All about cascades](https://docs.sqlalchemy.org/en/13/orm/cascades.html)
* [`passive-deletes`](https://docs.sqlalchemy.org/en/13/orm/collections.html#using-passive-deletes)

# Joins
* The `Query.join()` method will typically join from the leftmost item in the list of entities. To control the first entity in a series of joins, use the `Query.select_from()` method:

```
query = session.query(User, Address).select_from(Address).join(User)
```
* If you have the same table referenced multiple times in the same join query, you'll have to alias the tables.
* You can use `subquery()` to produce a SQL Expression construct representing a `SELECT` embedded within an alias:
* You can use `aliased()` to associate an “alias” of a mapped class to a subquery.
* The `EXISTS` keyword in SQL is a boolean operator which returns True if the given expression contains any rows. It may be used in many scenarios in place of joins, and is also useful for locating rows which do not have a corresponding row in a related table.
  * You can use `exists` explicitly: `from sqlalchemy.sql import exists`
  * Or implicitly by using `any()`
  * And `has()` is the same operator as `any()` for many-to-one relationships

Documentation:
* [Basic Joins](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#querying-with-joins)
* [Table Aliasing](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#using-aliases)
* [Subqueries](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#using-subqueries)
* [Using EXISTS](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#using-exists)
* [Common Relationship Operators](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#common-relationship-operators)

# Exceptions

* All SQLAlchemy Exceptions live in the `sqlalchemy.orm.exc` module.
* Common exceptions include:
  * `MultipleResultsFound`: For example, when more than one row is returned when calling `one()` on a query.
  * `DetachedInstanceError`: When we've expunged a parent record from the session, and then try to access associated records. Since relations are lazy loaded, this results in an error because it can't retrieve the records from the database.

* [Documentation](https://docs.sqlalchemy.org/en/13/orm/exceptions.html)

# Transactions

A session operates within the lifecycle of a transaction. After a new session is created, a transaction begins when the session first obtains a connection to the database. This transaction will continue until:

* `commit` is called on the session; pending changes are flushed with `session.flush()`, the session is committed a and the connection closed.
* `rollback` is called on the session; the session is also closed.
* `close()` is called on the session

This is illustrated in the following progression:

```
engine = create_engine("...")
Session = sessionmaker(bind=engine)

# new session.   no connections are in use.
session = Session()
try:
    # first query.  a Connection is acquired
    # from the Engine, and a Transaction
    # started.
    item1 = session.query(Item).get(1)

    # second query.  the same Connection/Transaction
    # are used.
    item2 = session.query(Item).get(2)

    # pending changes are created.
    item1.foo = 'bar'
    item2.bar = 'foo'

    # commit.  The pending changes above
    # are flushed via flush(), the Transaction
    # is committed, the Connection object closed
    # and discarded, the underlying DBAPI connection
    # returned to the connection pool.
    session.commit()
except:
    # on rollback, the same closure of state
    # as that of commit proceeds.
    session.rollback()
    raise
finally:
    # close the Session.  This will expunge any remaining
    # objects as well as reset any existing SessionTransaction
    # state.  Neither of these steps are usually essential.
    # However, if the commit() or rollback() itself experienced
    # an unanticipated internal failure (such as due to a mis-behaved
    # user-defined event handler), .close() will ensure that
    # invalid state is removed.
    session.close()
```

You can also use `SAVEPOINT` transactions, where you can nest transactions within one another by calling `begin_nested()` on the session. They can be independently committed and rolled back:

```
Session = sessionmaker()
session = Session()
session.add(u1)
session.add(u2)

session.begin_nested() # establish a savepoint
session.add(u3)
session.rollback()  # rolls back u3, keeps u1 and u2

session.commit() # commits u1 and u2
```

Documentation:
* [Basics of Transactions](https://docs.sqlalchemy.org/en/13/orm/session_transaction.html#managing-transactions)
* [SAVEPOINT Transactions](https://docs.sqlalchemy.org/en/13/orm/session_transaction.html#using-savepoint)

# Resources

* [Building the App](https://www.sqlalchemy.org/library.html#buildingtheapp)
* [SQLAlchemy and data access in Python](https://www.sqlalchemy.org/library.html#sqlalchemyanddataaccessinpython)
* [Mike Bayer Tutorial](https://www.sqlalchemy.org/library.html#introductiontosqlalchemy)
* [Mike Bayer Tutorial Slides](https://speakerdeck.com/zzzeek/introduction-to-sqlalchemy-pycon-2013)

