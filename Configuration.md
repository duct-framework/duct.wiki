## Files

Duct structures applications around an immutable configuration. By default this is split across three edn files:

* `dev/resources/local.edn`
* `dev/resources/dev.edn`
* `resources/<project>/config.edn`

### local.edn

The first file Duct loads is `local.edn`. This is created by the `lein duct setup` command and should contain configuration local to the current machine that is used during development.

By default it looks like:

```edn
{:duct.core/include ["dev"]}
```

This tells Duct to include all the configuration in the `dev.edn` resource, located at `dev/resources/dev.edn`.

### dev.edn

This `dev.edn` file contains configuration that is used during development, but that should be shared by all developers in the project. Unlike `local.edn`, `dev.edn` is stored in version control.

By default it looks like:

```edn
{:duct.core/environment :development
 :duct.core/include ["<project>/config"]}
```

We can see that this file sets the current environment to `:development`. This is a hint to modules that we're in the development environment, rather than the production environment. This key will override any keys with the same name in an included file.

The `dev.edn` resource includes the `<project>/config.edn` resource, located at `resources/<project>/config.edn`. This is where the main configuration is stored, and the one that is used in production.

### config.edn

If you create a Duct project with no profile hints, `config.edn` will look like:

```edn
{:duct.core/project-ns  <project>
 :duct.core/environment :production

 :duct.module/logging {}
 :duct.module/web {}

 :duct.router/cascading
 []}
```

This configuration has a `:duct.core/project-ns` option that sets the top-level namespace of the project. This is useful for telling modules where to put resources by default.

The `:duct.core/environment` key is set to `:production`, but in development this is overridden by the value in `dev.edn`.

The logging and web modules transform the configuration, adding in keys for logging and for serving a web application. Modules are used heavily in Duct to provide behavior that can be queried and customized.

Finally, the `:duct.router/cascading` key provides a simple router, compatible with [Compojure](https://github.com/weavejester/compojure).

## Completed Configuration

Before Duct initiates the configuration, it must first be prepped. Prepping involves three steps:

1. Read the configuration
2. Merge in any included resources
3. Apply the modules

Once the configuration has been prepped, the result will be much larger. We can access the completed configuration through the REPL:

```clojure
user=> (dev)
:loaded
dev=> (prep)
:prepped
dev=> (pprint config)
```

For the basic configuration we've described so far, this is the completed configuration map:

```edn
{:duct.core/project-ns  <project>
 :duct.core/environment :development
 :duct.core/include     ["foo/config" "dev"]

 :duct.module/logging {}
 :duct.module/web     {}

 :duct.router/cascading
 []

 :duct.logger/timbre
 {:level     :debug
  :appenders {:duct.logger.timbre/spit  #ig/ref :duct.logger.timbre/spit
              :duct.logger.timbre/brief #ig/ref :duct.logger.timbre/brief}}

 :duct.logger.timbre/brief {:min-level :report}
 :duct.logger.timbre/spit  {:fname "logs/dev.log"}

 :duct.server.http/jetty
 {:port    3000
  :handler #ig/ref :duct.core/handler
  :logger  #ig/ref :duct/logger}

 :duct.core/handler
 {:router     #ig/ref :duct/router
  :middleware [#ig/ref :duct.middleware.web/not-found
               #ig/ref :duct.middleware.web/defaults
               #ig/ref :duct.middleware.web/log-requests
               #ig/ref :duct.middleware.web/log-errors
               #ig/ref :duct.middleware.web/stacktrace]}

 :duct.handler.static/bad-request
 {:headers {"Content-Type" "text/plain; charset=UTF-8"}
  :body    "Bad Request"}

 :duct.handler.static/not-found
 {:headers {"Content-Type" "text/plain; charset=UTF-8"}
  :body    "Not Found"}

 :duct.handler.static/method-not-allowed
 {:headers {"Content-Type" "text/plain; charset=UTF-8"}
  :body    "Method Not Allowed"}

 :duct.handler.static/internal-server-error
 {:headers {"Content-Type" "text/plain; charset=UTF-8"}
  :body    "Internal Server Error"}

 :duct.middleware.web/not-found
 {:error-handler #ig/ref :duct.handler.static/not-found}

 :duct.middleware.web/defaults
 {:params    {:urlencoded true, :keywordize true}
  :responses {:not-modified-responses true
              :absolute-redirects     true
              :content-types          true
              :default-charset        "utf-8"}}

 :duct.middleware.web/log-requests {:logger #ig/ref :duct/logger}
 :duct.middleware.web/log-errors   {:logger #ig/ref :duct/logger}

 :duct.middleware.web/stacktrace {}

 :duct.middleware.web/hide-errors
 {:error-handler #ig/ref :duct.handler.static/internal-server-error}}
```

### Environment Variables
Environment variables can be incorporated into the configuration via the `#duct/env` reader literal.  For example:
```
...
:duct.server.http/jetty
 {:host    #duct/env "SERVER_HOST"
  :port    #duct/env [ "SERVER_PORT" Int ]
  :ssl?    #duct/env [ "SERVER_SSL" Bool :or false ]
  :handler #ig/ref :duct.core/handler
  :logger  #ig/ref :duct/logger}
...
```

Note on the example above how Duct can coerce the environment variable to a number or boolean, plus you can specify a default value to be used if the environment variable is not defined.

In the case of boolean coercion, true values are ``true``, ``t``, ``yes``, ``y``. False values are ``false``, ``f``, ``no``, ``n``, the empty string and nil.

### Top level components

Aka components that aren't a dependency for other components.

A top level component like a scheduler (a component for periodic tasks) has to derive from `:duct/server` or `:duct/daemon`. The reason is that when running Duct from `-main`, only keys that are derived from `:duct/daemon` are executed. Imagine that in `myapp/scheduler.clj` is defined the component:

```clojure
(ns myapp.scheduler
  (:require
    [integrant.core :as ig]))

(defmethod ig/init-key :myapp/scheduler
  [_ conf]
  ;; start the scheduler here
  )
```

Now the scheduler has to be derived from `:duct/daemon`, thus add following line into `myapp/scheduler.clj`:

```clojure
(derive :myapp/scheduler :duct/daemon)
```
Don't forget to require `myapp/scheduler.clj` somewhere, e.g. in `main.clj`.

Or the derivation can be defined in `resources/duct_hierarchy.edn` like:

```edn
{:myapp/scheduler [:duct/daemon]}
```

### Composite Keys

Vectors denote composite keys in Integrant, and are often used to give a unique identifier to keys we want to use multiple times.

```clojure
[:duct.migrator.ragtime/sql :foo.migration/example]
{:up ["CREATE TABLE example (id int)"]
 :down ["DROP TABLE example"]}
```

In this case, the base key is `:duct.migrator.ragtime/sql`, which denotes a SQL migration. Because it’s likely we’ll want multiple migrations eventually, we make the key unique by adding `:foo.migration/example` as an identifier. For more about composite keys, see [Integrant](https://github.com/weavejester/integrant#composite-keys).

### Constants

In order to create a key with a constant value you'll need to derive that key from `:duct/const`.

```clojure
[:duct/const :foo.aws/access-key] #duct/env ["AWS_ACCESS_KEY_ID" Str]
```

This example creates a composite key which Integrant treats as being derived from both `:foo.aws/access-key` and `:duct.const`. The value is that of the environment variable `AWS_ACCESS_KEY_ID` coerced to a String.
