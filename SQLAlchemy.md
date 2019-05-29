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
* We can obtain the `MetaData` object through our declarative base instance:

```
Base.metadata
``` 

* The `MetaData` object is a collection of `Table` objects and their associated schema constructs. It has a number of schema altering operations, including:
  * `create_all()`
  * `drop_all()`