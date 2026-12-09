# Running the Telescope server

`compose.yaml` runs the server, its PostgreSQL database and, optionally, the
updater.

## Start

Put the settings in `.env` beside `compose.yaml`:

```
POSTGRES_PASSWORD=<a long random password>
# Optional:
# TELESCOPE_IMAGE=ghcr.io/glupskbaluga/telescope-server   the image's repository
# TELESCOPE_CHANNEL=stable                                or beta
# TELESCOPE_PORT=3001
```

Then:

```
docker compose up -d
```

The server is on port 3001. Add your media folders under the `server`
service's `volumes`, read only.

## Updates

The server checks the release feed every six hours and tells administrators
when a newer version is out.

- **By hand:** `docker compose pull && docker compose up -d`.
- **One press:** with the `updater` service running, Server Settings →
  General has an **Update** button. The server backs up its database, the
  updater pulls the release by its digest, starts the server on it and
  checks that it answers; if it stops, or doesn't answer within five
  minutes, the old server comes back. The image the server ran before
  stays tagged `<repository>:previous`.

To leave the updater out, delete its service: the server then only notifies.
The updater is the only container with the Docker socket, which gives it
control of Docker on this host.
