# Wrapperr

[Wrapperr](https://github.com/aunefyren/wrapperr) builds a yearly "wrapped" report for each Plex user from Tautulli's watch history. It is deployed via the [compose](../compose/media/wrapperr-compose.yml) file on `docker-1`, served on host port `9494` (container port `8282`), and published through Traefik at `wrapperr.bricksandblocks.net` by a dynamic config file in Traefik's `conf` volume.

## First-run setup

Wrapperr lets the first visitor create its admin account, so add the Traefik route only after that is done.

1. Create the config directory on the data host and make it writable by `1000:50` (the container's `PUID`/`PGID`): `/volume1/Docker/wrapperr/config`.
2. Set `WRAPPERR_DISABLE_ADMIN_PAGE=false` in `.env`, then deploy with `task deploy -- compose/docker-1.yml` (or the single file). The repo default is `true`, so a deploy without that override comes up locked.
3. Open `http://<docker-1>:9494/admin` from the LAN and create the admin account. Turn on TOTP under the admin settings.
4. Under **Tautulli**, connect to `http://tautulli:8181` (same Docker network) with Tautulli's API key (Tautulli → Settings → Web Interface → API Key).
5. Pick the date range (usually Jan 1 to Dec 31) and the stats to show, then test with your own Plex login.
6. Add a Traefik dynamic config routing `wrapperr.bricksandblocks.net` to `http://docker-1.bricksandblocks.net:9494`. Traefik picks it up without a restart.
7. Keep `WRAPPERR_DISABLE_ADMIN_PAGE=false` in `.env` for as long as users should be able to sign in (see the note below). Remove it at the end of the season to lock Wrapperr down again.

> **Note:** in Wrapperr v3.4.0, `DISABLE_ADMIN_PAGE=true` also blocks the user session routes (`/api/validate/plex-auth` and friends sit behind the same middleware). With `PLEX_AUTH=true`, viewers can't get past the Plex sign-in while it is `true`. That makes `true` a safe "off" state, not a hardened "on" state. While it is `false`, the admin login is protected by bcrypt, rate limiting and TOTP.

## Settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `WRAPPERR_DISABLE_ADMIN_PAGE` | `true` | Turns off the admin pages, and in v3.4.0 also viewer Plex sign-in; set `false` in `.env` while Wrapperr is in use. |
| `WRAPPERR_APPLICATION_NAME` | `BricksandBlocks Wrapped` | Title shown to users. |
| `WRAPPERR_TRUSTED_PROXIES` | `172.16.0.0/12` | Proxies allowed to set `X-Forwarded-For`; covers Docker bridge networks, so Traefik is trusted. |

`PLEX_AUTH=true` is fixed in the compose file: viewers must sign in with a Plex account that has access to the server, and they only see their own stats.

## Security notes

* The Tautulli API key is full admin on Tautulli and is stored in plaintext in `config/config.json`. Treat the config volume as a secret.
* The only outbound calls Wrapperr makes are to `plex.tv` for sign-in.
* The image is pinned by digest; Dependabot picks it up because the file name ends in `-compose.yml`.
* Wrapperr is seasonal. It is safe to `task destroy -- compose/media/wrapperr-compose.yml` outside December and January; the config volume keeps its settings.
