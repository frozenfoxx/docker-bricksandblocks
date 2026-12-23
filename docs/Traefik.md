# Traefik

## Overview

The external Traefik ([traefik.yml](../compose/traefik/traefik.yml)) serves the public sites. Requests reach it through Cloudflare. Its dynamic config lives on the data host in `/volume1/Docker/traefik/conf`, with one file per site and two shared files:

* `security.yml`: answers common scanner paths with a `418` on every site, and defines the `edge` and `edge-media` chains. The source is [configs/traefik/security.yml](../configs/traefik/security.yml).
* `cloudflare.yml`: defines `cloudflare-only`, which both chains use to refuse anything that didn't come from Cloudflare or a private network. [update_cloudflare_ips.sh](../scripts/update_cloudflare_ips.sh) generates it, so don't edit it by hand.

> **Note:** Traefik doesn't notice changes made to these files on the data host. Restart it after every edit with `docker restart traefik`.

## Procedures

### Protecting a site

Add a chain to the site's router, then restart Traefik:

```yaml
      middlewares:
        - edge
```

Use `edge-media` for apps that load many files at once, such as Jellyfin, Immich and BookOrbit. It has the same rules with a higher rate limit.

### Updating the Cloudflare ranges

Run this on the host running the external Traefik:

```shell
task update:cloudflare
```

* It writes to `${DATA_PREFIX}/traefik/conf`. Change that with `TRAEFIK_CONF_DIR`.
* Traefik only restarts when the ranges have changed.
* If a list can't be fetched or doesn't look right, the current file stays in place.

Cloudflare rarely changes its ranges and publishes new ones before using them, so schedule it monthly with cron:

```shell
0 4 1 * * cd /path/to/docker-bricksandblocks && task update:cloudflare >> /var/log/update_cloudflare.log 2>&1
```

## Troubleshooting

### A site returns 403

If every site does, Cloudflare may be using a range that isn't in `cloudflare.yml`. Run `task update:cloudflare`. If only one does, check the app itself.

### A site returns 404

Its router names a middleware that doesn't exist. Check the spelling, and that `cloudflare.yml` and `security.yml` are both in place.

### A site returns 418

The path matches the scanner block. Adjust the `block-probes` rule in `security.yml`.

### A site returns 429

The visitor hit the rate limit. Move the site to `edge-media`, or raise `average` and `burst` in `security.yml`.
