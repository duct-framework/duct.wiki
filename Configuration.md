Duct defines its system and configuration using [edn](https://github.com/edn-format/edn) files that are [meta-merged](https://github.com/weavejester/meta-merge) together. By default Duct uses one during production:

* `resources/{project}/system.edn`

And an additional two during development:

* `dev/resources/dev.edn`
* `dev/resources/local.edn`

The `dev.edn` file contains development configuration that is shared between all developers. The `local.edn` file contains configuration that is kept out of source control, and just for you.

The edn files should contain maps with four keys:

```clojure
{:components   {} ; a map of keys to components
 :endpoints    {} ; a map of keys to endpoints
 :dependencies {} ; a map of component/endpoint keys to their dependencies
 :config       {} ; a map of component/endpoint keys to their configuration
```