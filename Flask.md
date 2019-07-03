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
* Move all authentication-related code to a separate module
  * [Example](https://github.com/miguelgrinberg/flack/commit/551a6ff99b37fe220c6de1a02a789c2a1842383a)
* Move all tests to a package, along with runner commands
  * [Example](https://github.com/miguelgrinberg/flack/commit/5aa43f62cfa027e5872af05669367d2fb9d3ec2d)
* Move configuration to its own module
  * Configuration is an external concern of the application
  * Use the desired configuration with the `FLASK_CONFIG` environment variable: [Example](https://github.com/miguelgrinberg/flack/commit/d174a713603c0967f1a62629059156ba6f88c485#diff-bac57f41e19a1897dd172e35f1657cacR13)
  * Flask supports a number of ways to handle configuration, ie, classes, modules, etc.
  * [Example](https://github.com/miguelgrinberg/flack/commit/d174a713603c0967f1a62629059156ba6f88c485#diff-fdf313ed2303059c44a9ebfffbef8eeb)
* Create an API Blueprint
  * This helps modularize the application
  * The purpose of a blueprint is to group related endpoints together. You can also apply certain properties to the endpoints in a Blueprint. In this [example](https://github.com/miguelgrinberg/flack/commit/cf0bdf2563b452050ad3517d8b4091ecf4397d9e#diff-bac57f41e19a1897dd172e35f1657cacR27), we apply the same `url_prefix` to all endpoints.
  * [Example](https://github.com/miguelgrinberg/flack/commit/cf0bdf2563b452050ad3517d8b4091ecf4397d9e#diff-bfdfff0a0698bdeb59ea3088a72d19dd)
* Use an application factory
  * This allows you to work with more than one application, such as unit tests that need applications with different configurations
  * Using an application factory requires a number of changes because we no longer have a global `app` variable:
    * `app.route` cannot be used so we need to move all routes to Blueprints. This includes routes defined at the top-level, such as those [here](https://github.com/miguelgrinberg/flack/commit/96fd46fc81ddf964246e3a21d85ada5b240aac0a#diff-bac57f41e19a1897dd172e35f1657cacR9). They 
    * References to `app` cannot be used, so we need to use the `current_app` context variable to access the application
    * You'll need to manually push the app context when working outside the context of a request (such as in a background thread)
  * The general structure of the application factory function is:
    * Create application
    * Initialize configuration
    * Initialize Flask extensions
    * Register routes through Blueprints
    * Return `app`
  * [Example](https://github.com/miguelgrinberg/flack/commit/96fd46fc81ddf964246e3a21d85ada5b240aac0a#diff-755318665469b093af9d5c8c3e2cb3a1R17)
* Create an API package
  * Replacing the API module with a package leaves more space for growth by having one module per resource.
  * You basically put the initialization code in an `__init__.py` and then use `from . import api`.
  * [Example](https://github.com/miguelgrinberg/flack/commit/667b0c1537bd2e9f795e75ed088dec82e8696eba)
* We can continue small refactorings in this manner; some possibilities include:
  * `models.py` can become a package, with a module per model inside.
  * The api module can have submodules for different API versions.
  * The client-side application can be moved to a separate project.

# Production Scaling

* Scaling web servers
  * Multiple Threads
    * Limited use of multiple threads due to the GIL
    * Application might need to synchronize access to shared resources 
  * Multiple Processes
    * Great way to take advantage of multiple cores
    * Synchronization problems are less common than with threads
  * Green threads/coroutines (eventlet; gevent; asyncio)
    * Extremely lightweight; thousands of threads have minimal impact
    * Cooperative multi-tasking makes synchronization much easier
    * Non-blocking IO and threading functions

* Using Production Web Servers
  * Gunicorn
    * Written in Python, fairly robust and easy to use
    * Supports multiple processes, and eventlet or gevent green threads
    * Limited load balancer
  * Uwsgi
    * Written in C, very fast, extensive and somewhat hard to configure
    * Supports multiple threads, multiple processes and gevent green threads
  * Nginx
    * Written in C, very fast
    * Ideal to serve static files in production, bypassing Python application
    * Great as reverse proxy and load balancer in front of gunicorn
  * [Example](https://github.com/miguelgrinberg/flack/commit/a56033368ff067d6b77a9e18c16e63f34a7833a1)

* Scaling with nginx
    * Place nginx between the client and server.
    * nginx can handle SSL, so traffic between it and the client is encrypted while that between nginx and the server are not
    * Scaling is easy since nginx is a reverse proxy: simply place multiple servers behind nginx

* Bottlenecks: IO-bound vs. CPU-bound
  * IO bottlenecks arise when your processes are waiting on IO to complete
    * Solutions:
      * Concurrent request handlers through multiple threads, processes or green threads; putting multiple servers behind nginx, but this is only going to scale until your concurrent heavy requests exceeds the number of servers.
      * Make IO heave requests async
  * CPU bottlenecks
    * Solutions:
      * Make CPU intensive requests async and offload the CPU heavy tasks to auxiliary threads or processes to keep the server unblocked

* Asynchronous HTTP Requests
  * The requests should start the actual task in the background and return.
  * The status code in the response should be 202 (Accepted).
  * The Location header should include a URL where the client can ask for status for the async task
  * Requests sent to the status URL should continue to return 202 while the background task is still in progress. The response body can include progress updates if desired.
  * After the background task is finished, the status URL should return the response from the task, as it would have been returns by a synchronous version of the request.
  * [Example](https://github.com/miguelgrinberg/flack/commit/0c372464b341a2df60ef8d93bdca2001009a42b50)

* Celery Workers
  * Sometimes it is desirable to have a fixed pool of workers dedicated to running async tasks.
  * Celery runs a pool of worker processes that listen for tasks provided by the main process. The processes communicate through a message queue, such as Redis or RabbitMQ.
  * The `async` decorator can be modified to send tasks to Celery.
  * To start the celery work processes, use: `./manage.py celery`
  * [Example](https://github.com/miguelgrinberg/flack/commit/68f6af7f50563c20782cd107e6fa97472c9de971)
  * So we can vertically scale in two ways: either increase the number of servers handling web requests or increase the number of celery workers.

* Battling Request/Response Churn
  * With REST, clients are forced to poll to stay updated, adding extra load.
  * Switching to a "server-pushed" model can help. You have four options:
    * Streaming: Flask supports this with a generator function
    * Long-polling
    * WebSocket
    * Socket.IO (long-polling + WebSocket)
      * [Example of implementing Socket.IO](https://github.com/miguelgrinberg/flack/commit/2aa4c643ae0b3b992e1104a6e8db27f7d665d2e0)
      * [Example of Celery integration](https://github.com/miguelgrinberg/flack/commit/e998ee00b4e222135bfe75d074d929bd1d8ffee3)