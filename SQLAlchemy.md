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

