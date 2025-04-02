# TL;DR

At the end of June 2025 we will drop support for MySQL v5 and will require Docker v24+ and Docker Compose v2.25+. At the end of December we will drop support for for ARMv6 and ARMv7 x32 architectures. You should upgrade.

# Changes

At the end of June 2025 there will be some backward icompatible changes released.

* We will drop support for MySQL v5.x that was initially installed on Docker configurations since 2018 (!).
* We will adjust configuration files to be compliant with Docker v24+ and Docker Compose v2.25+. That means for example getting rid of obsolete `version` attribute from compose files, that gives now a warning on newer instances which says that *the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion*.

At the end of December 2025 we will also drop support for ARM x32 v6 and ARM x32 v7 architectures. Mostly they are x32 Raspbians. That means we WILL NOT release any new SUPLA Cloud version targetting these architectures from 2026 onwards.

Since the version v25.04 we deprecated support for MySQL v5 and the separate `docker-compose.ARCHITECTURE.yml` configurations. Since the `v25.04` we use a multi architecture builds that should automatically detect the platform you are using and this in turn required us to upgrade the database containers (which is a good move by the way).

Technically, it it possible to stick with MySQL v5 and most of the features *should* work, though it's not recommended. We will stop paying attention to the support for MySQL v5 at the end of July 2025. We will release a configuration that might not work on older Docker infrastructure than claimed above in July 2025. We will stop to release ARMv7 containers with SUPLA in 2026, too, so in order to run it on such devices you will have to build it yourself.

The current recommended OS for running SUPLA containers is 'x86_64' / 'amd64' or `arm64` / `aarch64`. The first one corresponds to most of the VPS / private server Linux distributions. The second one corresponds to the Raspberry Pi OS (64 bit) and family, which you should upgrade your Raspberry to, if you are using it.

You can check your current architecture with `uname -m` command.

# How to upgrade

Based on the version of your Docker, you might need to replace `docker compose` with `docker-compose` (with hyphen) below. After the upgrade, only `docker compose` (as a plugin) will be used.

1. Make sure the current instance is running. Create a database backup. Store it in a safe place.
   ```
   ./supla-docker/supla.sh backup
   ```
2. Stop and remove the containers.
   ```
   cd supla-docker && docker compose down
   ```
3. OPTIONAL BUT RECOMMENDED: If you stick with your system (i.e. it meets the requirements described above), you can free up space taken by previous containers with the following command.
   ```
   docker system prune -fa
   ``` 
4. Rename current `supla-docker` to `supla-docker-old`.
   ```
   mv supla-docker supla-docker-old
   ```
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
9. Make sure it works, i.e. you can visit the SUPLA Cloud homepage and the services claim they are running with `docker ps`.
10. Restore the database backup
   ```
   TODO
   ```
11. Restart the application.
   ```
   ./supla-docker/supla.sh restart
   ```
12. Enter the application. Make sure that everything works. Try to connect with phone and switch some device etc.
13. Delete the old `supla-docker-old` directory.
