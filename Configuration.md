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