* [Duct-HikariCP-Component](https://github.com/weavejester/duct-hikaricp-component) - A JDBC connection pool
* [Duct-Ragtime-Component](https://github.com/weavejester/duct-ragtime-component) - Database migrations
* [Fixtures-Component](https://github.com/banzai-inc/fixtures-component) – Database fixtures

Note: Fixtures expects your HikariCP (or your alternative datastore component) to explicitly be assigned to the keyword `:store` in the system map, e.g.:

    (component/system-using
     (component/system-map
      :app (handler-component (:app config))
      :http (jetty-server (:http config))
      :store (hikaricp (:db config)) ;; <---------------------
      :ragtime (ragtime (:ragtime config))
      :fixtures (fixtures (:fixtures config))
      ...
     {:http [:app]
      :app  [...]
      :ragtime [:store]
      :fixtures [:store] ;; <---------------------
      ....})))

* [Ring-Jetty-Component](https://github.com/weavejester/ring-jetty-component) - Component for the Ring Jetty adapter
* [Ring-Sentry-Component](https://github.com/banzai-inc/ring-sentry-component) – [Sentry exception](https://getsentry.com/welcome/) integration for Duct endpoints