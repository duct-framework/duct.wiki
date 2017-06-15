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