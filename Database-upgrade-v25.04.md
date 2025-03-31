Since the version v25.04 we deprecated support for MySQL v5 and the separate `docker-compose.ARCHITECTURE.yml` configurations. Since the `v25.04` we use a multi architecture builds that should automatically detect the platform you are using and this in turn required us to upgrade the database containers (which is an advantage besides it).

Technically, it it possible to stick with MySQL v5 and most of the features *should* work, though it's not recommended. We will stop paying attention to the support for MySQL v5 at the end of 2025. We will stop to release ARMv7 containers then, too.

TODO
