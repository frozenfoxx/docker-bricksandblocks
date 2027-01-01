# Traefik

## Overview

The external Traefik ([traefik.yml](../compose/traefik/traefik.yml)) serves the public sites. Requests reach it through Cloudflare. Its dynamic config lives on the data host in `/volume1/Docker/traefik/conf`, with one file per site and two shared files:

* `security.yml`: answers common scanner paths with a `418` on every site, and defines the `edge` and `edge-media` chains. The source is [configs/traefik/security.yml](../configs/traefik/security.yml).
* `cloudflare.yml`: defines `cloudflare-only`, which both chains use to refuse anything that didn't come from Cloudflare or a private network. [update_cloudflare_ips.sh](../scripts/update_cloudflare_ips.sh) generates it, so don't edit it by hand.

The internal Traefik ([traefik-internal.yml](../compose/traefik/traefik-internal.yml)) serves local devices directly, without Cloudflare. Its dynamic config lives in `/volume1/Docker/traefik/conf-internal`.

> **Note:** Traefik doesn't notice changes made to these files on the data host. Restart it after every edit with `docker restart traefik`, or `docker restart traefik-internal` for the internal one.

## Procedures

### Protecting a site

Add a chain to the site's router, then restart Traefik:

```yaml
      middlewares:
        - edge
```

Use `edge-media` for apps that load many files at once, such as Jellyfin, Immich and BookOrbit. It has the same rules with a higher rate limit.

### Serving Immich locally

Cloudflare refuses requests over 100 MB on the Free and Pro plans, which blocks large videos. Local devices can skip it by reaching Immich through the internal Traefik on the same hostname:

1. Redeploy the internal Traefik to pick up its longer upload timeout.
2. Copy [immich-internal.yml](../configs/traefik/immich-internal.yml) to `/volume1/Docker/traefik/conf-internal/`, then run `docker restart traefik-internal`.
3. Check the route before changing DNS, using the address of the host running the internal Traefik. It should print `200`:

   ```shell
   curl -s -o /dev/null -w "%{http_code}\n" --resolve immich.bricksandblocks.net:443:192.168.105.25 https://immich.bricksandblocks.net/
   ```

4. Add a local DNS record on the router pointing `immich.bricksandblocks.net` at that address. Leave the public Cloudflare record alone.

The external Traefik keeps serving the same hostname through Cloudflare, using [immich-external.yml](../configs/traefik/immich-external.yml) in `/volume1/Docker/traefik/conf`.

> **Note:** Each folder should hold only one Immich file. If an older `immich.yml` is still there, remove it before restarting that Traefik. Both files define the same router, so Traefik uses one and ignores the other.

> **Note:** Away from home, large uploads need WireGuard with the router as its DNS server. Everything else still works through Cloudflare.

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

### Large Immich uploads fail

* **At home:** the device may still be going through Cloudflare. `curl -sI https://immich.bricksandblocks.net/` shows a `server: cloudflare` header if so. Look for IPv6, private DNS or iCloud Private Relay bypassing the local DNS record.
* **After an hour:** the upload hit the internal Traefik's `readtimeout`. Raise it in [traefik-internal.yml](../compose/traefik/traefik-internal.yml).
* **Away from home:** connect to WireGuard first.
