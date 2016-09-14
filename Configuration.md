## System

Duct defines its system and configuration using [edn](https://github.com/edn-format/edn) files that are [meta-merged](https://github.com/weavejester/meta-merge) together. By default Duct uses one during production:

* `resources/{project}/system.edn`

And an additional two during development:

* `dev/resources/dev.edn`
* `dev/resources/local.edn`

The `dev.edn` file contains development configuration that is shared between all developers. The `local.edn` file contains configuration that is kept out of source control, and just for you.

The system files should contain maps with four keys:

```edn
{:components   {} ; a map of keys to components
 :endpoints    {} ; a map of keys to endpoints
 :dependencies {} ; a map of component/endpoint keys to their dependencies
 :config       {} ; a map of component/endpoint keys to their configuration
```

At minimum you'll need at least one endpoint, a HTTP adapter, and the Duct `handler-component` to generate a handler from a set of dependent endpoints. A minimal configuration might therefore look like:

```edn
{:components
 {:app  duct.component.handler/handler-component
  :http ring.component.jetty/jetty-server}
 :endpoints
 {:example foo.endpoint.example/example-endpoint}
 :dependencies
 {:http [:app]
  :app  [:example]}
 :config
 {:http {:port 3000}}}
```

Notice how our HTTP adapter is labeled `:http`, and it depends on the handler, labeled `:app`. The handler in turn depends on the endpoint labeled `:example`.

A system is loaded via `duct.util.system/load-system`:

```clojure
(load-system [(io/resource "foo/system.edn")])
```

As a system can be constructed from multiple configurations, the configuration sources are specified as an ordered collection.

Often it's necessary to draw configuration from the environment. For instance, a common pattern is to place the port of the HTTP server in the `PORT` environment variable. To facilitate this, Duct allows configurations to contain placeholder symbols in lieu of values. For example, we might have a configuration:

```edn
{:components
 {:app  duct.component.handler/handler-component
  :http ring.component.jetty/jetty-server}
 :endpoints
 {:example foo.endpoint.example/example-endpoint}
 :dependencies
 {:http [:app]
  :app  [:example]}
 :config
 {:http {:port http-port}}}
```

In this case, the symbol `http-port` is our placeholder. If we want to replace that with a value, we can write:

```clojure
(load-system [(io/resource "foo/system.edn")]
             {'http-port (Integer/parseInt (System/getenv "PORT"))})
```

This mechanism is used in `src/{project}/main.clj` to get configuration from the environment in production. During development, such information is set via the `dev/src/dev.edn` file instead. For example, we might write:

```edn
{:config {:http {:port 3000}}}
```

This configuration will be merged with the previous, overwriting the `http-port` placeholder with a value for the port.

## Handler

The handler component is included in all systems, and combines the endpoints into a Ring handler that can then be passed to the adapter. The handler component also manages Ring middleware shared between all endpoints.

The handler component has two configuration keys:

```edn
{:endpoints  []  ; override the order endpoints are tried
 :middleware {}  ; what middleware to apply to the handler
```

By default, endpoints are added in order of their key, so an endpoint labeled `:aaa` would be attempted before `:zzz`. You can override this order with the `:endpoints` option.

The `:middleware` option is more commonly used. It's divided into three keys:

```edn
{:middleware
 {:functions {}   ; a map of keys to functions
  :arguments {}   ; a map of keys to function arguments
  :applied   []}} ; a vector of keys to specify what functions are applied,
                  ; and in what order
```

For example, let's say we want to add the `duct.middleware.not-found/wrap-not-found` middleware function. This function returns a 404 "Not Found" page if no endpoint matches.

```edn
{:middleware
 {:functions {:not-found duct.middleware.not-found/wrap-not-found}
  :arguments {:not-found "Resource Not Found"}
  :applied   [:not-found]}}
```

Putting it in the context of the `system.edn` file, we get:

```edn
{:components
 {:app  duct.component.handler/handler-component
  :http ring.component.jetty/jetty-server}
 :endpoints
 {:example foo.endpoint.example/example-endpoint}
 :dependencies
 {:http [:app]
  :app  [:example]}
 :config
 {:http {:port http-port}}
  :app  {:middleware
         {:functions {:not-found duct.middleware.not-found/wrap-not-found}
          :arguments {:not-found "Resource Not Found"}
          :applied   [:not-found]}}}
```

The design of the middleware options allows for middleware to be easily excluded or changed in development. For instance, we might want to use the `duct.middleware.errors/wrap-hide-errors` in production, but not in development. In such a case, our `system.edn` file would look like:

```edn
{:components
 {:app  duct.component.handler/handler-component
  :http ring.component.jetty/jetty-server}
 :endpoints
 {:example foo.endpoint.example/example-endpoint}
 :dependencies
 {:http [:app]
  :app  [:example]}
 :config
 {:http {:port http-port}}
  :app  {:middleware
         {:functions {:not-found   duct.middleware.not-found/wrap-not-found
                      :hide-errors duct.middleware.errors/wrap-hide-errors}
          :arguments {:not-found   "Resource Not Found"
                      :hide-errors "Internal Error"}
          :applied   [:not-found :hide-errors]}}}
```

And our `dev.edn` file would look like:

```edn
{:config {:http {:port 3000}
          :app  {:applied ^:replace [:not-found]}}}
```

Note: Because `dev.edn` will `^:replace` the applied middleware, middleware that you would like in both production and development will need to be declared in both `dev.edn` and `system.edn`. For instance, say you want to use `ring.middleware.json/wrap-json-response` in your application handler for both production and development, you will need to declare the middleware in the `:functions` and `:applied` keys of `system.edn`, and you need to declare it in `:applied` of `dev.edn` as well.

## Readers

Duct has one more trick up its sleeve. You can define custom data readers by extending the `duct.util.system/reader` multimethod. By default, Duct has one additional data reader:

```clojure
(defmethod reader 'resource [_ value]
  (io/resource value))
```

This allows resources on the classpath to be specified as part of the configuration. For example:

```edn
{:middleware
 {:functions {:not-found duct.middleware.not-found/wrap-not-found}
  :arguments {:not-found #resource "foo/errors/404.html"}
  :applied   [:not-found]}}
```