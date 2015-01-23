Duct projects derive their configuration from the environment, as recommended by the [12 Factor App](http://12factor.net/) methodology.

It's important to note that while the configuration is generally derived from the environment, it isn't *equivalent* to the environment. The environment is always fixed for a running process, but the configuration, particularly during development, may change.

The configuration is represented as a Clojure map, and is used to create a [system](https://github.com/stuartsierra/component#systems) instance.

For example:

```clojure
(new-system {:http {:port 4000}})
=> #<SystemMap>
```

Here the configuration specifies the port the HTTP server starts on, and this configuration is used to create a system that can be started or stopped.
