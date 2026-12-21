# Mealie

This repository documents my Mealie installation and the choices behind it. I aim to explain both what each setting does and how it fits into the homelab, so visitors can understand the setup rather than copy it without context.

## Current installation

Mealie is installed at `http://<your-mealie-host>:9925`. I completed the initial setup: the SQLite database was initialized, migrations ran, the container started, and the initial settings were completed. I have not verified the service's current health, so this is not a claim that it is healthy right now.

## iPad access

The iPad Air (5th generation) uses the Mealie Recipes app by Michael Haiszan. Set the app's server address to `http://100.115.208.74:9925`. This is the Tailscale endpoint; connect the iPad to Tailscale before using Mealie remotely.

The Compose file is `/opt/docker/compose/mealie/docker-compose.yml`. It keeps Mealie's application data in `/opt/docker/config/mealie`, separate from the recipe documents served by Copyparty below.

Before using the file, replace `<your-mealie-host>` in both URLs with the hostname or address kept in your private inventory; do not publish the real LAN endpoint in this README.

## Docker Compose configuration

This is the configuration for the installation:

```yaml
services:
  mealie:
    image: ghcr.io/mealie-recipes/mealie:v3.33.0
    container_name: mealie
    restart: unless-stopped

    ports:
      - "9925:9000"

    deploy:
      resources:
        limits:
          memory: 1000M

    volumes:
      - /opt/docker/config/mealie:/app/data/

    environment:
      ALLOW_SIGNUP: "false"
      PUID: 1000
      PGID: 1000
      TZ: America/Montreal
      BASE_URL: "http://<your-mealie-host>:9925"
      DEFAULT_GROUP: Home
      DEFAULT_HOUSEHOLD: Family
```

In `9925:9000`, the first port is on the host and the second is inside the container. The bind mount keeps Mealie's application data, including its SQLite database, under `/opt/docker/config/mealie` when the container is replaced. The container runs with UID and GID `1000`, uses the `America/Montreal` timezone, restarts unless stopped, and has a configured memory limit of `1000M`. Signup is disabled; the default group and household are `Home` and `Family`.

## Start, update, and troubleshoot

Save the configuration above as `/opt/docker/compose/mealie/docker-compose.yml`, then start Mealie:

```sh
docker compose -f /opt/docker/compose/mealie/docker-compose.yml up -d
```

To pull the image specified in the Compose file and apply it:

```sh
docker compose -f /opt/docker/compose/mealie/docker-compose.yml pull
docker compose -f /opt/docker/compose/mealie/docker-compose.yml up -d
```

The image is pinned to `v3.33.0`, so these commands use that configured tag. To upgrade to another release, change the image tag deliberately before pulling and starting the service.

Restart the service:

```sh
docker compose -f /opt/docker/compose/mealie/docker-compose.yml restart
```

Follow its logs:

```sh
docker compose -f /opt/docker/compose/mealie/docker-compose.yml logs -f
```

Before making changes or upgrades, back up both `/opt/docker/config/mealie` (the persistent application data and SQLite database) and `/opt/docker/compose/mealie/docker-compose.yml` (the service configuration) to a safe destination you choose. Stop the service before copying its data directory so the SQLite files are not changing during the backup. No backup destination is prescribed here.

## Recipe documents and Copyparty

Recipe documents are stored separately in `/data/media/Recipes`. Copyparty serves that directory at `/w/Recipes`; the directory is owned by `media:media` (UID/GID `1000`).

This file share is for recipe documents. Mealie keeps its own recipe, meal-planning, and household data in its SQLite database under `/opt/docker/config/mealie`. Copyparty file storage and Mealie's database are separate: Mealie does not automatically scan or sync `/data/media/Recipes`.

*Documentation developed with assistance from ChatGPT. Infrastructure deployment, configuration and verification were performed as part of the homelab project.*
