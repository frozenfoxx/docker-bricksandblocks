# Wrapperr

[Wrapperr](https://github.com/aunefyren/wrapperr) builds a yearly "wrapped" report for each Plex user from Tautulli's watch history. It is deployed via the [compose](../compose/media/wrapperr-compose.yml) file on `docker-1`, served on port `8282`, and published through Traefik at `wrapperr.${NETWORK_DOMAIN}` once enabled.

## First-run setup

Wrapperr lets the first visitor create its admin account, so the Traefik route stays off until that is done.

1. Create the config directory on the data host and make it writable by `1000:50` (the container's `PUID`/`PGID`): `/volume1/Docker/wrapperr/config`.
2. Deploy with `task deploy -- compose/docker-1.yml` (or the single file). `WRAPPERR_PUBLIC` is unset, so Traefik ignores the container.
3. Open `http://<docker-1>:8282/admin` from the LAN and create the admin account. Turn on TOTP under the admin settings.
4. Under **Tautulli**, connect to `http://tautulli:8181` (same Docker network) with Tautulli's API key (Tautulli → Settings → Web Interface → API Key).
5. Pick the date range (usually Jan 1 to Dec 31) and the stats to show, then test with your own Plex login.
6. Set `WRAPPERR_PUBLIC=true` in `.env` and redeploy to publish the Traefik route.
7. Optional: once settings are final, set `WRAPPERR_DISABLE_ADMIN_PAGE=true` and redeploy to turn off the admin pages entirely. Set it back to `false` to change settings.

## Settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `WRAPPERR_PUBLIC` | `false` | Enables the Traefik route. |
| `WRAPPERR_DISABLE_ADMIN_PAGE` | `false` | Turns off the admin pages. |
| `WRAPPERR_APPLICATION_NAME` | `BricksandBlocks Wrapped` | Title shown to users. |
| `WRAPPERR_TRUSTED_PROXIES` | `172.16.0.0/12` | Proxies allowed to set `X-Forwarded-For`; covers Docker bridge networks, so Traefik is trusted. |

`PLEX_AUTH=true` is fixed in the compose file: viewers must sign in with a Plex account that has access to the server, and they only see their own stats.

## Security notes

* The Tautulli API key is full admin on Tautulli and is stored in plaintext in `config/config.json`. Treat the config volume as a secret.
* The only outbound calls Wrapperr makes are to `plex.tv` for sign-in.
* The image is pinned by digest; Dependabot picks it up because the file name ends in `-compose.yml`.
* Wrapperr is seasonal. It is safe to `task destroy -- compose/media/wrapperr-compose.yml` outside December and January; the config volume keeps its settings.
