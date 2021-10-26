Here is a listing of the Duct framework (integrant based) supported modules:

## Core
* [core](https://github.com/duct-framework/core) - Core for Duct
* [module.web](https://github.com/duct-framework/module.web) - Module for running web applications
* [duct.module.pedestal](https://github.com/lagenorhynque/duct.module.pedestal) - Module for Pedestal, a library for building APIs/services (an alternative to module.web)

## Logging
* [logger.timbre](https://github.com/duct-framework/logger.timbre) - Integrant methods for the Timbre logging library
* [module.logging](https://github.com/duct-framework/module.logging) - Logging module using the logger.timbre library
* [duct.module.cambium](https://github.com/lagenorhynque/duct.module.cambium) - Module for Cambium, a library for structured (JSON) logging (an alternative to module.logging)

## Databases
* [database.sql](https://github.com/duct-framework/database.sql) - Integrant methods for connecting to a SQL database
* [module.sql](https://github.com/duct-framework/module.sql) - Module for working with a SQL database
* [database.sql.hikaricp](https://github.com/duct-framework/database.sql.hikaricp) - A JDBC connection pool based on HikariCP
* [handler.sql](https://github.com/duct-framework/handler.sql) - Duct library for building simple database-driven handlers
* [database.redis.carmine](https://github.com/duct-framework/database.redis.carmine) - Integrant methods for connecting to Redis via Carmine
* [duct-mongodb](https://github.com/agrison/duct-mongodb) - Integrant methods for connecting to MongoDB via Monger
* [duct-elasticsearch](https://github.com/agrison/duct-elasticsearch) - Integrant methods for connecting to ElasticSearch via Spandex
* [migrator.ragtime](https://github.com/duct-framework/migrator.ragtime) - Running database migrations using Ragtime
* [stork](https://github.com/magnetcoop/stork) - A Clojure/Datomic migrations library heavily inspired by rkneufeld/conformity

## Routing
* [module.ataraxy](https://github.com/duct-framework/module.ataraxy) - Module and router for the Ataraxy routing library

## Handlers
* [handler.sql](https://github.com/duct-framework/handler.sql) - Duct library for building simple database-driven handlers
* [handler.honeysql](https://github.com/hden/handler.honeysql) - A simple database-driven handlers with HoneySQL
* [handler.honeysql-postgres](https://github.com/hden/handler.honeysql/tree/postgres) - A simple database-driven handlers with HoneySQL (with PostgreSQL extensions)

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

## GraphQL

* [duct-lacinia](https://github.com/kakao/duct-lacinia) - Integrant keys for using Lacinia graphQL library, with graphiQL IDE

## OpenID Authentication

* [buddy-auth.jwt-oidc](https://github.com/magnetcoop/buddy-auth.jwt-oidc) - Integrant keys and associated code implementing a :duct.middleware.buddy/authentication compatible JWT token validation function for OpenID Connect ID Tokens

## Object storage

* [object-storage.core](https://github.com/magnetcoop/object-storage.core) - Library that provides an object-storage protocol that can be implemented by other libraries.
* [object-storage.ftp](https://github.com/magnetcoop/object-storage.ftp) - Integrant keys for managing objects in an FTP server
* [object-storage.s3](https://github.com/magnetcoop/object-storage.s3) - Integrant keys for managing AWS S3 objects

## Secret storage

* [secret-storage.aws-ssm-ps](https://github.com/magnetcoop/secret-storage.aws-ssm-ps) - Integrant keys for managing user's secret keys stored in AWS System Manager Parameter Store

## Integration with third party systems

* [cms.webflow](https://github.com/magnetcoop/cms.webflow) A Duct library for managing Webflow CMS
* [payments.stripe](https://github.com/magnetcoop/payments.stripe) - A Duct library for interacting with Stripe
* [dashboard-manager.grafana](https://github.com/magnetcoop/dashboard-manager.grafana) - A Duct library for managing dashboards and associated users and organizations in Grafana
* [magnet.esignatures/docusign](https://github.com/magnetcoop/esignatures.docusign) - A Duct library for interacting with the Docusign eSignature API 

## Messaging protocols

* [pubsub](https://github.com/magnetcoop/pubsub) - MQTT and AMQP Publish Subscribe library

## Scheduling 

* [scheduling.twarc](https://github.com/magnetcoop/scheduling.twarc) - Integrant keys for using Twarc scheduling library, with persistent JobStore backed by a Postgresql database

## Notifications

* [notifications.firebase](https://github.com/magnetcoop/notifications.firebase) - Integrant keys for managing notifications in Firebase Cloud Messaging.
