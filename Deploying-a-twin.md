# Deploying a twin

A twin runs as one Docker Compose project. The core's `docker-compose.yml` is the production layout. Only the
`ingress` service publishes a port, and it serves the whole twin from one web address.

| Path | Goes to |
|---|---|
| `/` | Terria |
| `/api/` | The backend. The ingress removes `/api` before the request reaches it. WPS is at `/api/wps`. |
| `/geoserver/` | GeoServer. Its admin UI and REST API at `/geoserver/web`, `/geoserver/rest` and `/geoserver/gwc/rest` return 404. |

Postgres and Redis are on an internal network called `data`. Only the backend, the worker and GeoServer can reach
them. Postgres and Redis have no internet access.

## Running it

1. In `.env`, set `WWW_PORT` to the port the ingress publishes.
2. In `.env`, set `EDDIE_PUBLIC_URL` to the address people open, such as `http://localhost:3001` on your machine or
   `https://twin.example.org` on a server. Compose refuses to start without it.
3. In `.env.docker-override`, use service names as hosts: `db_postgres`, `message_broker` and `geoserver`.
4. Run `docker compose up -d`.

## Development

```
docker compose -f docker-compose.yml -f docker-compose-dev.yml up -d
```

The dev overlay adds the data bind mounts for `DATA_DIR`, `DATA_DIR_MODEL_OUTPUT` and `DATA_DIR_GEOSERVER`. It also
publishes these ports on `127.0.0.1` only:

- Postgres on `POSTGRES_PORT`
- the backend on 5000
- the worker on 5001
- GeoServer on `GEOSERVER_PORT`, with its admin UI
- Redis on `MESSAGE_BROKER_PORT`

Database tests and tools such as DBeaver need this overlay.

To skip the `-f` flags on your own machine, copy `docker-compose-dev.yml` to `docker-compose.override.yml`. Compose
loads that file automatically. Never put it on a server.

## HTTPS

The ingress speaks plain HTTP. Pick one of these setups.

- **TLS in front.** A proxy in front of the ingress, such as the cloud provider's or the host's reverse proxy,
  terminates TLS. It forwards to `WWW_PORT` and sets `X-Forwarded-Proto`. Only that proxy may reach the ingress.
  Block other traffic with a firewall, or publish the port as `127.0.0.1:${WWW_PORT}:80`. The core sets no rate
  limit. Use the front proxy's limits if you need one.
- **TLS at the ingress.** For a self-hosted twin, copy `docker/ingress.conf`. Add `listen 443 ssl`,
  `ssl_certificate` and `ssl_certificate_key` to the copy, and replace `$forwarded_proto` with `$scheme`. No proxy
  sits in front, so a client could otherwise set `X-Forwarded-Proto` itself. Mount the copy, the certificate and the
  key into `ingress`, and publish port 443. You renew the certificate yourself, for example with certbot.

In both setups, set `EDDIE_PUBLIC_URL` to the `https://` address.

## A shared reverse proxy on the host

Some hosts already run a reverse proxy, such as nginx-proxy, on its own Docker network. On such a host, join only
`ingress` to that network and remove its `ports`:

```yaml
services:
  ingress:
    ports: !reset []
    networks: [ default, webproxy ]
    environment:
      VIRTUAL_HOST: twin.example.org
networks:
  webproxy:
    external: true
```

Other projects on that network can have services called `backend` or `geoserver`. The ingress reaches its own
services by their container names, such as `mytwin-backend-1`, so it never sends traffic to theirs.
