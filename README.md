# ipthing-analysis

Static analysis of traffic recorded by [ipthing](https://github.com/jonhadfield/ipthing) — a public HTTP request inspector at [ipthing.net](https://ipthing.net).

**Live report:** [stats.ipthing.net](https://stats.ipthing.net/)

License: [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) (same as [ipthing](https://github.com/jonhadfield/ipthing)).

## What this is

A **separate** repo from the Go service. It reads the production Postgres database in **read-only** fashion and builds a static HTML report: charts, tables, and short explanations of what the data shows.

The production app keeps writing request logs; this project only interprets them.

Production Postgres for ipthing runs on the Contabo VM (`ipthing.net`) and listens on **localhost only**. A systemd timer on that host builds the report with a read-only role and force-pushes the static site to the `gh-pages` branch (GitHub Pages). The database is never exposed on the public internet; CI runners never connect to it.

## Dataset (high level)

| Fact | Meaning |
|------|---------|
| Source | `http_requests` + `ip_info` in the local `ipthing` Postgres database on Contabo |
| Shape | Mostly `GET /` (only `GET` was allowed until 23 Sep 2026) — people and bots probing “what is my IP / headers” |
| Useful dimensions | Time, IP/ASN/country (geo cache), TLS version/cipher/curve/resume, HTTP proto, JA3/JA4 fingerprints, User-Agent class, spoofed forwarding headers; `Host` was not recorded 19 Dec 2025–23 Sep 2026 |
| Exclusions | IPv6 was only enabled on 25 Sep 2026. IPv6 client addresses logged before then are unreliable and are excluded from every figure: `build.py` prefixes each query with CTEs that shadow `http_requests` and `ip_info` (cut-off set by `IPV6_ENABLED`). Loopback `::1` and IPv4-mapped `::ffff:` addresses are kept |

Privacy: public pages use **aggregates only**. Cookie/Authorization values are not stored by the app (redacted at write time). Do not publish raw `headers` blobs, PTR hostnames, mTLS subjects, or individual client identifiers. Fingerprint hashes appear only as frequency / cluster stats. See [SCHEMA.md](SCHEMA.md) for column-level rules and the owner `ALTER TABLE` deploy note.

## Quick start

```bash
cp .env.example .env
# set DATABASE_URL to a read-only URL for database "ipthing"
# (on Contabo: source /etc/ipthing-analysis/env)

uv sync
uv run ipthing-report
open docs/index.html
```

## Layout

```
sql/           # named queries used by the report
src/           # report builder
templates/     # HTML shell + narrative
static/        # favicon, apple-touch-icon, web manifest
docs/          # generated static output (commit or publish via Pages)
SCHEMA.md      # http_requests / ip_info column reference + privacy rules
```

## Publishing

The public report is at **[https://stats.ipthing.net/](https://stats.ipthing.net/)** (GitHub Pages behind that hostname).

Contabo rebuilds and publishes the report **daily** (≈06:05 UTC) via `ipthing-analysis-publish.timer`, using `/etc/ipthing-analysis/env` (read-only `DATABASE_URL` to localhost). Output is force-pushed to the `gh-pages` branch; GitHub Pages serves `stats.ipthing.net` from that branch.

1. In **Settings → Pages**, source should be **Deploy from a branch** → `gh-pages` / `/ (root)`.
2. To publish immediately on the server: `ssh bob '/opt/ipthing-analysis/scripts/publish-pages.sh'`.
3. GitHub Actions on this repo runs tests only (no database access).

Local `docs/index.html` is still useful for preview (`make open`).
