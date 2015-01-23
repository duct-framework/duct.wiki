Duct projects derive their configuration from the environment, as recommended by the [12 Factor App](http://12factor.net/) methodology.

It's important to note that while the configuration is derived from the environment, it isn't equivalent to the environment. The environment is always fixed for a running process, but the configuration, particularly during development, may change.