# uptime-kuma

[Uptime Kuma](https://github.com/louislam/uptime-kuma) status/uptime monitoring
for `casjb-main-1`, deployed as a submodule of
[`Casjb-Server/apps`](https://github.com/Casjb-Server/apps) under
`/opt/apps/uptime-kuma`. Fronted by Caddy at `status.casjb.co.uk` → `:3001`.

Prebuilt upstream image — this repo is just the `docker-compose.yml`. Runtime
state (`data/kuma.db` + monitor history) lives on the box, is **gitignored**,
and persists across deploys. The Docker socket is mounted so Kuma can run
container-based monitors.

## Deploy

Standard `apps` flow — never run `docker compose` by hand on the box. Push here
(or to `apps`) and the deploy webhook redeploys just this app. See the
[`apps` README](https://github.com/Casjb-Server/apps).

## Backup

`data/` holds all monitors, notifications and history. It's gitignored and must
persist — back it up.
