# TL;DR

At the end of June 2025 we will drop support to ARMv6, ARMv7, MySQL v5 and will require Docker v24+ and Docker Compose v2.25+. You should upgrade.

# Changes

At the end of June 2025 there will be some backward icompatible changes released.

* We will drop support for ARM x32 v6 and ARM x32 v7 architectures. Mostly they are x32 Raspbians. That means we WILL NOT release any new SUPLA Cloud version targetting these architectures from July 2025 onwards.
* We will drop support for MySQL v5.x that was initially installed on Docker configurations since 2018 (!).
* We will adjust configuration files to be compliant with Docker v24+ and Docker Compose v2.25+. That means for example getting rid of obsolete `version` attribute from compose files, that gives now a warning on newer instances which says that *the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion*.

Since the version v25.04 we deprecated support for MySQL v5 and the separate `docker-compose.ARCHITECTURE.yml` configurations. Since the `v25.04` we use a multi architecture builds that should automatically detect the platform you are using and this in turn required us to upgrade the database containers (which is a good move by the way).

Technically, it it possible to stick with MySQL v5 and most of the features *should* work, though it's not recommended. We will stop paying attention to the support for MySQL v5 at the end of July 2025. We will stop to release ARMv7 containers then, too, so in order to use SUPLA on such devices you will have to build it yourself. We will release a configuration that might not work on older infrastructure than claimed above in July 2025.

The current recommended OS for running SUPLA containers is `linux/amd64` or `linux/arm64`. The first one corresponds to most of the VPS / private server Linux distributions. The second one corresponds to the Raspberry Pi OS (64 bit) and family, which you should upgrade your Raspberry to, if you are using it. They can introduce themselves as `x86_64` or `aarch64`, respectively.

You can check your current architecture with `uname -m` command.

# How to upgrade

Based on the version of your Docker, you might need to replace `docker compose` with `docker-compose` (with hyphen) below.

1. Create a database backup. Store it in a safe place.
   ```
   TODO
   ```
2. Stop and remove the containers.
   ```
   docker compose down
   ```
3. OPTIONAL BUT RECOMMENDED: If you stick with your system (i.e. it meets the requirements described above), you can free up space taken by previous containers with the following command.
   ```
   docker system prune -fa
   ``` 
4. Rename currect `supla-docker` to `supla-docker-old`.
5. Clone the repository again while NOT being inside the supla-docker-old.
   ```
   git clone https://github.com/SUPLA/supla-docker.git
   ```
6. Generate new config.
   ```
   ./supla-docker/supla.sh
   ```
7. Review the settings in `./supla-docker/.env` file. Make necessary changes to match the old configuration (domain, ports, MQTT settings).
8. Start fresh SUPLA app.
   ```
   ./supla-docker/supla.sh
   ```
9. Make sure it works, i.e. you can visit the SUPLA Cloud homepage and the services are in `healthy` state when you run `docker ps`.
10. Restore the database backup
   ```
   TODO
   ```
11. Restart the application.
   ```
   ./supla-docker/supla.sh restart
   ```
12. Enter the application. Make sure that everything works. Try to connect with phone and switch some device etc.
13. Delete the `supla-docker-old` directory.
