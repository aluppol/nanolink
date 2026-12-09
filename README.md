# NanoLink

[![ci on dev](https://github.com/aluppol/nanolink/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/aluppol/nanolink/actions/workflows/ci.yml?query=branch%3Adev)
[![deploy from main](https://github.com/aluppol/nanolink/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/aluppol/nanolink/actions/workflows/deploy.yml?query=branch%3Amain)
[![license: AGPL-3.0-only](https://img.shields.io/badge/license-AGPL--3.0--only-blue)](LICENSE)

NanoLink is a URL shortener built as a small distributed system. Link creation is asynchronous: an API gateway queues each request on NATS JetStream, a batch worker creates the links in MongoDB, and a notification service pushes the result to the browser. Clicks take a separate hot path: a Fastify redirect service reads through a Valkey cache and falls back to MongoDB when the cache is down.

Nine hardened containers, all non-root and read-only, run within a 1.25 GB memory budget. Sign-in is Keycloak (OpenID Connect) through oauth2-proxy, and the application still checks every access token itself. Short links are public: anyone can follow one without signing in.

- **Status:** live at [nanolink.luppol.com](https://nanolink.luppol.com) on the demo server since 2026-09-24; sign in with *Continue as guest*. Every push to `dev` runs the tests and the stack in CI, and a green `dev` commit pushed to `main` deploys itself.
- **Source:** [github.com/aluppol/nanolink](https://github.com/aluppol/nanolink) · License: [AGPL-3.0-only](LICENSE)

<p>
  <img src="docs/screenshots/ui-guest.jpg" alt="NanoLink signed in as the shared guest account: sandbox banner, the shorten form and the seeded links" width="68%">
  <img src="docs/screenshots/ui-mobile.jpg" alt="NanoLink on a narrow screen: the shorten form and a user's links" width="28%">
</p>

*The UI from a local run, signed in as the guest (left) and as a user on a narrow screen (right).*

## Try it

1. Open [nanolink.luppol.com](https://nanolink.luppol.com) and choose *Continue as guest* on the sign-in page.
2. Paste an address into *Long URL* and press *Shorten*. The short link appears in the list as soon as the worker has created it.
3. Press *Copy* and open the short link in a private window. It needs no sign-in.
4. You land on the *You are leaving NanoLink* page, which shows the full address and a *Continue* link. Only links an admin wrote redirect straight; every other link, the guest's included, asks first, so nobody can use the public demo to hide a phishing address behind this domain ([Serving a click](#serving-a-click)).

## Architecture

```mermaid
flowchart LR
    browser([Browser]) --> edge["Caddy + oauth2-proxy<br/>sign-in at auth.luppol.com<br/>(short links pass without it)"]
    edge --> web["web<br/>nginx + UI"]
    web -- "/api/*" --> gateway["gateway<br/>FastAPI"]
    web -- "/api/notifications (SSE)" --> notifier["notifier<br/>FastAPI"]
    web -- "/{code}" --> redirect["redirect<br/>Fastify"]
    gateway -- "create task" --> tasks[("JetStream<br/>LINK_TASKS")]
    tasks -- "pull, batches of 100" --> creator["creator<br/>batch worker"]
    creator -- "insert links,<br/>record outcomes" --> mongo[("MongoDB")]
    creator -- "result" --> results[("JetStream<br/>LINK_RESULTS")]
    results --> notifier
    gateway -- "record tasks,<br/>list, change, delete links" --> mongo
    gateway -- "quota counters,<br/>invalidate" --> cache[("Valkey")]
    redirect -- "read-through" --> cache
    redirect -- "miss or cache down" --> mongo
```

| Service | Built with | Job | Memory limit |
|---|---|---|---|
| `web` | nginx 1.29, TypeScript UI (no framework, esbuild) | the only entry point: serves the UI and routes `/api/*`, the notification stream and short codes | 32 MiB |
| `gateway` | Python 3.12, FastAPI | API gateway: checks the token, validates input, applies the quota, queues creation, manages links, reports tasks | 128 MiB |
| `creator` | Python 3.12 | Create URL service: pulls tasks in batches, inserts links with collision retry, publishes results | 96 MiB |
| `notifier` | Python 3.12, FastAPI | Notification service: pushes results to the creator over Server-Sent Events, and by e-mail when SMTP is configured | 96 MiB |
| `migrate` | Python 3.12 | creates database users, validators, indexes, streams and consumers, then stays up as a readiness marker | 96 MiB |
| `redirect` | TypeScript, Node 24, Fastify 5 | redirect hot path: read-through cache; `302` for links an admin wrote, a confirmation page for every other link, `410` / `404` | 128 MiB |
| `mongo` | MongoDB 7.0 | link and task storage (WiredTiger cache capped at 256 MiB) | 448 MiB |
| `queue` | NATS 2.12 JetStream | the distributed queue; its file store is the log disk | 64 MiB |
| `cache` | Valkey 8.1 | 24 MiB cache, no persistence; when full it evicts keys with the least time left first (Valkey samples keys, so the order is approximate): link entries live minutes, quota counters days | 48 MiB |

The four Python services are one codebase and one image. Each runs its own entry point, and the code is layered hexagonally: `domain` → `application` → `adapters` → `entrypoints`.

### Creating a link

1. The browser sends `POST /api/links {"long_url": …}`. oauth2-proxy adds the user's Keycloak access token.
2. The gateway validates the token itself (JWKS signature, `iss`, `aud` = `nanolink`, `exp`, token type) and checks the URL. It never fetches the URL; see [Security](#security). Then it counts the request against the caller's quota for the current UTC day (for a guest: the quota of their sign-in session and a cap shared by the whole guest sandbox) and publishes a task to `links.create.<owner id>` (the user's id, or `sandbox` for every guest) with the task id as the JetStream message id, so the queue stores each task id once within two minutes. JetStream's acknowledgement is **ack 1**; the gateway then answers `202 Accepted` with the task id (**ack 2**).
3. The creator pulls up to 100 tasks at a time. It drops duplicates and reuses the user's existing active link for the same URL. It inserts the rest in one unordered `insert_many`, with timestamps taken from the MongoDB server clock. Unique indexes decide collisions, and a taken short code is retried with a new one. It writes the outcome to the task ledger, which is **ack 3**, and publishes the result. Redelivered tasks are recognised by their task id, so processing is idempotent.
4. The notifier forwards the result to the creator's open `EventSource`, and the new link appears in the UI. `GET /api/tasks/{id}` gives the same answer to clients that poll.

### Serving a click

`GET /{code}` → redirect service → Valkey `link:<code>`:
- On a hit it answers straight away: `302` for a link an admin wrote, `200` with the target for every other link (below), `410` for a deleted link, or `404` for an unknown code.
- On a miss it reads MongoDB and caches the answer. Live links are cached for 5 minutes, deleted ones for 1 hour, unknown codes for 30 seconds. So a repeated unknown code is answered from the cache, but every code that is not cached yet costs one database read.
- If Valkey is slow or down (50 ms deadline), it reads MongoDB directly.

Browsers get small HTML pages; other clients get JSON.

**Short links are public.** The login gateway lets anonymous `GET` and `HEAD` of a short-link path through and nothing else (the exact pattern is under [Security](#security)). The redirect service never looks at who is asking, and its answers carry only the target, never who owns the link.

**Only links an admin wrote redirect straight.** Anyone can sign in as the shared guest or register an account, so a redirect from their links would make NanoLink an open redirector for phishing on a personal domain. When a link is created or re-pointed, the gateway records whether the caller's token carries the realm role `ADMIN` (the `trusted` field); only such links answer `302`. Every other link (members', the guest sandbox's and the seeded ones) answers `200` with its target: browsers get a *You are leaving NanoLink* page that shows the destination host and the full address (the host in punycode) and a *Continue* link to it, and other clients get `{"long_url": …}`. Nothing moves on by itself, and no variant of a short link redirects after a confirmation, since sharing that variant would bring the open redirect back. A sandbox link never redirects, whatever its `trusted` field says. Links stored before the field existed count as untrusted; an admin makes one of theirs redirect by re-pointing it, even to the same address.

The gateway deletes the cache entry whenever a link changes or is deleted. A redirect that read the old value just before the change can put it back, so a stale target can live at most 5 minutes.

### From the 2024 sketch to what runs

The original design, kept for history: [first iteration (2024)](docs/iter1.jpg) · [final design sketch (2024)](docs/approximate_final.jpg).

| Sketch | Built as |
|---|---|
| Auth service (black box, 403) | Keycloak realm `luppol` + oauth2-proxy in front; the gateway verifies the access token (401 / 403) |
| API gateway (queue + ack) | `gateway`, JetStream publish acknowledgement → `202` |
| Distributed queue, tasks grouped by user id | NATS JetStream stream `LINK_TASKS`, subjects `links.create.<owner id>` |
| Log disk (task duplication) | JetStream file store on a volume; tasks are kept for 7 days |
| Create URL service (batch) | `creator`, pull consumer, batches of 100 |
| Notification service (e-mail) | `notifier`: live SSE to the UI, e-mail through an SMTP adapter |
| Distributed cache (read-through, DB fallback) | Valkey, read-through decorator in the redirect service, 50 ms deadline, MongoDB fallback |
| Redirect service | `redirect` (Fastify) |

**Re-scoped to fit 1.25 GB on a shared 8 GB server:**
- NATS JetStream (a 64 MiB memory limit) replaces three Kafka brokers, and one Valkey node replaces a Redis cluster.
- Every stateful service is a single node. JetStream replication is configuration (`num_replicas` on a NATS cluster); a Valkey cluster would also need the cluster-aware clients.
- Tracing (Jaeger) is left out. Each service writes its log to the container's output: the redirect service as JSON lines, the Python services as plain text lines.

### What this design buys and what it costs

Creating a link goes through the queue; re-pointing and deleting do not.

What the queue buys: the API answers `202` once JetStream has stored the task and the task record is written, without waiting for the link. The creator pulls up to 100 tasks at a time and writes them with one unordered `insert_many`. The queue stores each task id once within two minutes, and a redelivered task never creates a second link, because the creator first looks for a link with that task id. One failing task does not hold back its batch, and an outage retries the batch with growing delays and gives up after six deliveries with a failed result.

What it costs: a worker and a notifier beside the gateway, two streams with a durable consumer each, and two consistency models. A new link is eventual: until the creator has written it, `GET /api/links` does not list it and its task says `queued`. Its result is pushed once over Server-Sent Events, and a notifier restart can lose that push, so the UI falls back to polling the task. Re-pointing and deleting are immediate: after the owner check the gateway updates the one document by its id and then deletes its cache entry. They touch an existing document and need no new short code.

## Run it locally

Requirements: Docker with Compose ≥ 2.24, `openssl`.

```bash
dev/up.sh        # builds the images, starts the stack with throwaway secrets, resets the guest sandbox to its six demo links
open http://127.0.0.1:8088   # macOS; on Linux: xdg-open
dev/down.sh      # stops it; add --volumes to drop the data
```

Locally, a small development proxy (`dev/identity/proxy.py`) plays the part of oauth2-proxy and Keycloak. It signs short-lived tokens with its own key and lets you sign in as `alice`, `bob` (users), `admin` or `guest`, and like the server it passes `GET` and `HEAD` of a short link through without a sign-in. The services run exactly the production `deploy/compose.yaml`; only the token issuer, the public URL and the published port differ (`dev/compose.yaml`).

```bash
docker run --rm -i --network nanolink_back nanolink/backend:dev python - < dev/e2e.py
```
This end-to-end check signs in, creates a link through the queue and waits for the pushed result, re-points and deletes it, and checks that an anonymous visitor is redirected straight only by an admin's link while members' and sandbox links show their target (to visitors, members and admins alike), that only short links are reachable without a sign-in, owner isolation, the admin view, the guest sandbox, that two guest sessions count their quota separately, and the input rules.

## API

Every `/api` route below needs the access token (`X-Forwarded-Access-Token`, set by oauth2-proxy); short links are public and need nothing. Errors are `{"error": code, "message": text}`.

| Route | Answer |
|---|---|
| `GET /api/me` | who you are, your roles, today's quota |
| `POST /api/links {long_url}` | `202 {task_id, status: "queued"}` + `Location: /api/tasks/{id}`; `422 invalid_long_url`, `429 quota_exceeded` |
| `GET /api/tasks/{task_id}` | `{task_id, status: queued\|created\|failed, link, failure}` |
| `GET /api/links?cursor=&limit=` | your active links, newest first, `{links, next_cursor}` |
| `GET` / `PATCH {long_url}` / `DELETE /api/links/{id}` | one of your links; `409 duplicate_long_url` when you already have that target |
| `GET /api/admin/links`, `DELETE /api/admin/links/{id}` | moderation, role `ADMIN` |
| `GET /api/notifications` | Server-Sent Events, event `link-result` |
| `GET /{code}` | `302` to the target for a link an admin wrote, `200` with the target for every other link, `410` deleted, `404` unknown; public |

The gateway serves its OpenAPI document at `/api/openapi.json` without asking for a token; on the server it still sits behind the sign-in like every page but the short links. The document also lists the gateway's internal reset route and its health checks, which nginx does not pass on from outside (`/internal/*` and `/readyz` answer `404`, and nginx answers `/healthz` itself). The notification stream is not in it; it is the `GET /api/notifications` row above.

## Security

- **Tokens:** oauth2-proxy handles the login. The gateway and the notifier still verify every access token themselves: RS256 only, JWKS signature, `iss`, `aud` containing `nanolink`, `exp`, and `typ` = `Bearer`, so an ID token is refused. Roles come from `realm_access.roles`. Tests cover forged, expired, foreign-audience, algorithm-confusion (HS256 signed with the public key) and unsigned tokens.
- **Object-level checks:** every link and task query is scoped to the caller. The guest role works in a shared sandbox; the `demo-reset` command, which the demo server runs nightly, wipes and reseeds it and restores its shared quota. Moderation needs `ADMIN`.
- **Daily quotas:** 200 links per user, none for admins. Guests get 25 per sign-in session (the Keycloak `sid`), so one session cannot use up the demo for everyone, and 500 for the whole sandbox, which bounds what the public login can write in a day. Someone who keeps signing in again can still reach that cap; guests then get `429` until midnight UTC or the nightly reset. The counters live in Valkey without persistence, and while it is unreachable requests are let through rather than refused.
- **No open redirect:** only links written by an account with the realm role `ADMIN` redirect; every other link shows its target and waits for a click ([Serving a click](#serving-a-click)). The trust is recorded on the link when it is written, never looked up at click time, and a link without it asks first. That page has its own strict CSP (no scripts, no framing), escapes the address, and its *Continue* link is `rel="noopener noreferrer nofollow ugc"`.
- **Public short links, nothing else:** the login gateway skips the sign-in only for `GET` and `HEAD` of a path that is exactly a short code, written as one anchored pattern that also leaves out the reserved route words `assets`, `oauth2` and `readyz`:
  `^/(?:[0-9A-Zb-npqs-z][0-9A-Za-z]{5}|a(?:[0-9A-Za-rt-z][0-9A-Za-z]{4}|s[0-9A-Za-rt-z][0-9A-Za-z]{3}|ss[0-9A-Za-df-z][0-9A-Za-z]{2}|sse[0-9A-Za-su-z][0-9A-Za-z]|sset[0-9A-Za-rt-z])|o(?:[0-9A-Zb-z][0-9A-Za-z]{4}|a[0-9A-Za-tv-z][0-9A-Za-z]{3}|au[0-9A-Za-su-z][0-9A-Za-z]{2}|aut[0-9A-Za-gi-z][0-9A-Za-z]|auth[013-9A-Za-z])|r(?:[0-9A-Za-df-z][0-9A-Za-z]{4}|e[0-9A-Zb-z][0-9A-Za-z]{3}|ea[0-9A-Za-ce-z][0-9A-Za-z]{2}|ead[0-9A-Za-xz][0-9A-Za-z]|eady[0-9A-Za-y]))$`
  The redirect service reads no identity header, so a signed-in visitor gets exactly what an anonymous one gets.
- **No server-side requests to user URLs:** NanoLink never fetches a submitted address, so there is no SSRF surface. It still refuses destinations that point into private space: non-http(s) schemes, embedded credentials, loopback, private, link-local and CGNAT addresses (including `169.254.169.254` and IPv4-mapped IPv6), numeric host forms such as `2130706433` or `0x7f.1`, single-label hosts, and internal top-level domains.
- **Least privilege in the data layer:** the MongoDB users are `gateway` and `creator` (readWrite) and `redirect` (read only). A JSON-schema validator guards the `links` collection.
- **Containers:** `cap_drop: [ALL]`, `no-new-privileges`, read-only root filesystems with a small `/tmp`, non-root users, memory and PID limits. The data and service networks are `internal` and have no route out. Of the application services only the gateway and the notifier also join a network with egress, for JWKS and SMTP; `web` joins the network the server's login gateway provides.
- **Dependencies:** Python locked with hashes, npm lockfiles, base images pinned by digest. CI fails on any known advisory: `pip-audit` checks both backend locks (runtime and development), and `npm audit` checks the redirect service and the UI. The same four audits run again every Monday at 06:29 UTC on `main` (`.github/workflows/audit.yml`), so an advisory published between pushes shows up as a failed run within a week. Dependabot proposes updates against `dev`: weekly for the two npm projects, monthly for the workflow actions and the container images.
- **Reporting an abusive link:** send the short link to the contact address under [License](#license). An admin can switch off any link; it then answers `410`.
- **A known limit:** the deploy contract delivers every secret through one `.env`, so each container holds all of them. The per-service database users protect against bugs, not against a compromised container; per-service secret files would close that gap.

## Tests and quality gates

| Part | Checks | Tests |
|---|---|---|
| `services/backend` | `ruff` (lint + format), `mypy --strict`, house-rule check (no comments or docstrings, functions ≤ 30 lines), `pip-audit` | 51 unit tests, with the rules in 17 `CASES` tables, + 14 integration tests against real MongoDB, NATS and Valkey |
| `services/redirect` | Biome, `tsc` strict, comment check, `npm audit` | 21 contract tests (Fastify `inject` with in-memory ports) |
| `services/web` | Biome, `tsc` strict, comment check, `npm audit` | 16 contract tests: 14 of the UI model, 2 of the build scripts; nginx `-t` at image build |
| whole stack | `deploy/smoke.sh`: 12 HTTP checks against the production compose file; `dev/e2e.py`: the signed-in and anonymous flows | CI jobs `stack` and `e2e` |

CI (`.github/workflows/ci.yml`) runs all of this on every push to `dev`, builds the five images, and brings the production compose file up with `--wait`. `main` is the deploy branch: a green `dev` commit pushed to it is deployed to the demo server by `.github/workflows/deploy.yml`.

## Benchmark

Two scripts, both run in containers on the stack's network, so no host port forwarding sits in the path. The target is a link an admin made (locally, sign in as `admin` and shorten any URL), which takes the production route minus Caddy and oauth2-proxy: nginx → redirect → Valkey. Only admins' links redirect, so neither script has a default target. `latency.py` checks that every answer is a `302`; `redirect.sh` stops when its warm-up gets anything but redirects.

**Latency on one keep-alive connection:** `docker run --rm -i --network nanolink_back -e SHORT_CODE=<code> nanolink/backend:dev python - < bench/latency.py`. It sends 200 warm-up and 2,000 measured sequential requests.

| Path | Req/s | mean | p50 | p90 | p99 | max |
|---|---|---|---|---|---|---|
| through nginx (3 runs) | 622–643 | 1.55–1.60 ms | 1.46–1.50 ms | 1.90–2.03 ms | 2.54–3.08 ms | 6.6–8.4 ms |
| redirect service directly | 744 | 1.34 ms | 1.29 ms | 1.59 ms | 2.17 ms | 12.4 ms |

The second row skips nginx: the same script points at the redirect service on the internal service network, `docker run --rm -i --network nanolink-dev_edge -e BASE_URL=http://redirect:8080 -e SHORT_CODE=<code> nanolink/backend:dev python - < bench/latency.py`.

**Throughput under concurrency:** `TARGET=http://web:8080/<code> bench/redirect.sh` runs [autocannon](https://github.com/mcollina/autocannon) for 30 s at each level after a 5 s warm-up. The script reads autocannon's results with `jq`, so `jq` must be installed on the host.

| Connections | Requests | Req/s | Socket errors |
|---|---|---|---|
| 1 | 22,649 | 755 | 2 |
| 10 | 103,764 | 3,459 | 1 |
| 50 | 65,272 | 2,176 | 0 |
| 100 | 80,391 | 2,680 | 0 |

**Where it ran:** a 2019 MacBook Pro (Intel i9-9980HK, 8 cores) under Docker Desktop, 2026-09-24 03:45–03:52 UTC, against the seeded link `/Albert`, which still redirected then; an admin's link takes the same path. The laptop was shared with other workloads: the load average moved between 6 and 36 during the runs, and throughput varied by up to 3.5× between runs. At 1 and 10 connections autocannon's latency histogram disagreed with its own throughput (Little's law), so latency comes from the sequential script. Treat these as a floor on a busy developer machine. They were measured on the code of that day and have not been repeated since, and the scripts have not been run on the demo server.

## Repository

```
services/backend    Python: domain, application, adapters (MongoDB, NATS, Valkey, OIDC, SMTP), entrypoints
services/redirect   TypeScript: redirect service
services/web        nginx config, UI source, demo-reset command
services/queue      NATS JetStream configuration
services/cache      Valkey start script
deploy/             production compose file, image list, secret names, smoke checks
dev/                local override, development sign-in proxy, end-to-end check
bench/              latency.py (one connection) and redirect.sh (autocannon)
docs/               the two 2024 sketches and the screenshots
.github/workflows   ci.yml (dev), deploy.yml (main → demo server)
```

## License

GNU Affero General Public License v3.0 only (`AGPL-3.0-only`); the text is in [LICENSE](LICENSE). Contact: [albert.y.luppol@gmail.com](mailto:albert.y.luppol@gmail.com).
