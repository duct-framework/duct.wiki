Here is a listing of the Duct framework (integrant based) supported modules:

## Core
* [core](https://github.com/duct-framework/core) - Core for Duct
* [module.web](https://github.com/duct-framework/module.web) - Module for running web applications

## Logging
* [logger.timbre](https://github.com/duct-framework/logger.timbre) - Integrant methods for the Timbre logging library
* [module.logging](https://github.com/duct-framework/module.logging) - Logging module using the logger.timbre library

## Databases
* [database.sql](https://github.com/duct-framework/database.sql) - Integrant methods for connecting to a SQL database
* [module.sql](https://github.com/duct-framework/module.sql) - Module for working with a SQL database
* [database.sql.hikaricp](https://github.com/duct-framework/database.sql.hikaricp) - A JDBC connection pool based on HikariCP
* [handler.sql](https://github.com/duct-framework/handler.sql) - Duct library for building simple database-driven handlers
* [database.redis.carmine](https://github.com/duct-framework/database.redis.carmine) - Integrant methods for connecting to Redis via Carmine
* [duct-mongodb](https://github.com/agrison/duct-mongodb) - Integrant methods for connecting to MongoDB via Monger
* [duct-elasticsearch](https://github.com/agrison/duct-elasticsearch) - Integrant methods for connecting to ElasticSearch via Spandex
* [migrator.ragtime](https://github.com/duct-framework/migrator.ragtime) - Running database migrations using Ragtime
* [magnetcoop/stork](https://github.com/magnetcoop/stork) - A Clojure/Datomic migrations library heavily inspired by rkneufeld/conformity

## Routing
* [module.ataraxy](https://github.com/duct-framework/module.ataraxy) - Module and router for the Ataraxy routing library

## Middlewares
* [middleware.buddy](https://github.com/duct-framework/middleware.buddy) - Integrant keys for Buddy middleware

## Servers
* [server.http.jetty](https://github.com/duct-framework/server.http.jetty) - Integrant methods for running a Jetty web server
* [server.http.http-kit](https://github.com/duct-framework/server.http.http-kit) - Integrant methods for running a HTTP-Kit web server
* [server.http.aleph](https://github.com/duct-framework/server.http.aleph) - Integrant methods for running an Aleph web server
* [duct-immutant](https://github.com/agrison/duct-immutant) - Integrant methods for running an Immutant web server

## Frontend
* [compiler.sass](https://github.com/duct-framework/compiler.sass) - Compile Sass into CSS
* [compiler.cljs](https://github.com/duct-framework/compiler.cljs) - Integrant methods for compiling ClojureScript
* [module.cljs](https://github.com/duct-framework/module.cljs) - Develop and compile ClojureScript
* [server.figwheel](https://github.com/duct-framework/server.figwheel) - Integrant methods for running Figwheel
