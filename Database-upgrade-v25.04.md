Since the version v25.04 we dropped support for MySQL v5 and the separate `docker-compose.ARCHITECTURE.yml` configurations. Since the `v25.04` we use a multi architecture builds that should automatically detect the platform you are using and this in turn required us to upgrade the database containers (which is an advantage besides it).

TODO
