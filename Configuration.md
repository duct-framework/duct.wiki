Duct projects derive their configuration from the environment, as recommended by the [12 Factor App](http://12factor.net/) methodology. A configuration is represented as a Clojure map.

For example:

```clojure
(require '[environ.core :refer [env]])

(def env-config
  {:http {:port (some-> env :port Integer.)}})
```

In the code above, the port number is derived from the `PORT` environment variable.

It's important to note that while the configuration is generally derived from the environment, it isn't *equivalent* to the environment. The environment is always fixed for a running process, but the configuration, particularly during development, may change.

Duct facilitates this flexibility by using the [Meta-Merge](https://github.com/weavejester/meta-merge) library to merge configurations together. For example:

```clojure
(require '[meta-merge.core :refer [meta-merge]])

(def default-config
  ^:displace {:http {:port 3000}})

(def config
  (meta-merge env-config default-config))
```

This configuration merges `default-config` and `env-config` together. The `^:displace` metadata ensures that the defaults are overridden by the configuration from the environment.

Once a configuration has been created, it can be used to create a system:

```clojure
(new-system config)
=> #<SystemMap>
```