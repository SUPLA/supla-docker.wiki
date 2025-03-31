# TL;DR

At the end of 2025 we will drop support to ARMv6, ARMv7, MySQL v5 and will require Docker v24+ and Docker Compose v2.25+. You should upgrade.

# Changes

At the end of 2025 there will be some backward icompatible changes released.

* We will drop support for ARM x32 v6 and ARM x32 v7 architectures. Mostly they are x32 Raspbians. That means we WILL NOT release any new SUPLA Cloud version targetting these architectures from 2026 onwards.
* We will drop support for MySQL v5.x that was initially installed on Docker configurations since 2018 (!).
* We will adjust configuration files to be compliant with Docker v24+ and Docker Compose v2.25+. That means for example getting rid of obsolete `version` attribute from compose files, that gives now a warning on newer instances which says that *the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion*.

Since the version v25.04 we deprecated support for MySQL v5 and the separate `docker-compose.ARCHITECTURE.yml` configurations. Since the `v25.04` we use a multi architecture builds that should automatically detect the platform you are using and this in turn required us to upgrade the database containers (which is a good move by the way).

Technically, it it possible to stick with MySQL v5 and most of the features *should* work, though it's not recommended. We will stop paying attention to the support for MySQL v5 at the end of 2025. We will stop to release ARMv7 containers then, too. We will release a configuration that might not work on older infrastructure than claimed above.

The current recommended OS for running SUPLA containers is `linux/amd64` or `linux/arm64`. The first one corresponds to most of the VPS / private server linux distributions that introduce themselves as `x86_64` and similar. The second one corresponds to the Raspberry Pi OS (64 bit) and family, which you should upgrade your Raspberry to, if you are using it.

You can check your current architecture with `uname -m` command.

# How to upgrade

TODO
