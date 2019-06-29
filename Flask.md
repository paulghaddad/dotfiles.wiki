# Development

* Utility functions:
  * Auxiliary functions that perform self-contained tasks can be easily moved to separate modules.
  * [Example](https://github.com/miguelgrinberg/flack/commit/26fc2fce59d6822d02ca4ddaf2892d3fab2d6d17)
* Database Models:
  * Model imports should occur _after_ the database engine is instantiated to avoid circular dependencies.
  * [Example](https://github.com/miguelgrinberg/flack/commit/f67535e158addd632041978f54243751ba27ab18#diff-0307d7ff2f13efcac92fb10fc27486a6R35)
* Use an Application Package
  * This avoids issues encountered with `__main__` when running the application as the `main` module.
  * You can build a CLI and script interface with [Flask and Click](http://flask.pocoo.org/docs/1.0/cli/).
    * [Example](https://github.com/miguelgrinberg/flack/commit/9c5dbab79b30162f53c5efec4eec8a41205a72a8#diff-632b651e5579af0e928ed63482e9bc77R1)