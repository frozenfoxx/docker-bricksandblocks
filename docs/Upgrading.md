# Upgrading

Containers are never upgraded automatically. Two tools tell us when an update is available, and a person applies it with `task upgrade`.

| Tool | Watches | Covers | Result |
|------|---------|--------|--------|
| [Dependabot](#dependabot) | The compose files in this repository | Images pinned to a version tag | A pull request that bumps the tag |
| [DIUN](#diun) | The containers running on each host | Every image, including `:latest` | A notification |

## Dependabot

Dependabot version updates are configured in [`.github/dependabot.yml`](../.github/dependabot.yml). Once a week it scans the compose files under `compose/` and opens pull requests, labelled `dependencies` and `containers`, with a `deps` commit prefix. Updates are grouped by risk:

* **container-images**: minor and patch bumps, collected into one pull request for routine review.
* **container-images-major**: major bumps, in their own pull request, since these usually need release notes read and a maintenance window.

Things to know:

* Dependabot only matches files whose names end in `compose.yml` or `-compose.yaml` and similar (for example `diun-compose.yml`). A file such as `compose/media/sonarr.yml` is not scanned, whatever directory it is in. Rename a file to the `-compose` form if you want Dependabot to track it.
* Images on a floating tag such as `:latest` have nothing for Dependabot to bump. DIUN covers those.
* Postgres major versions are ignored, because they need a dump and restore. Minor and patch updates still come through. See [Postgres](Postgres.md) for the manual upgrade.

To apply an update, merge the pull request, then on each affected host:

```shell
task update
task upgrade -- compose/[role].yml
```

## DIUN

Docker Image Update Notifier ([DIUN](https://crazymax.dev/diun)) runs on every host ([`compose/containers/diun-compose.yml`](../compose/containers/diun-compose.yml), and [`compose/synology/diun-compose.yaml`](../compose/synology/diun-compose.yaml) on the NAS). It watches the images of the running containers, including stopped ones, and sends a notification when a newer image is published under the same tag. It does not upgrade anything.

The watch settings live in [`configs/diun/diun.yml`](../configs/diun/diun.yml): every 6 hours, with 10 workers. The container reads its config from `/volume1/Docker/diun/config` on the data host, so copy changes there after editing them here.

To stop DIUN watching a container, add this label to its service:

```yaml
labels:
  - "diun.enable=false"
```

To test a notification, issue the following on a server running diun:

```shell
docker exec -it diun /bin/ash
diun notif test
```

When DIUN reports an update, pull and recreate the container on that host:

```shell
task upgrade -- compose/[role].yml
```

Or upgrade everything on the host at once with `task upgrade:host`.
