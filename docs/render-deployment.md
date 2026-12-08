# Render deployment with Neon PostgreSQL

[Project overview](../README.md) · [Local Docker setup](development.md) · [Testing](testing.md)

| Resource | Configuration | Connection |
| --- | --- | --- |
| [map-capitals-web](https://map-capitals-web.onrender.com/) | Render Static Site | Browser calls the public HTTPS API |
| [map-capitals-api](https://map-capitals-api.onrender.com/) | Render Free Docker Web Service, Frankfurt | Direct PostgreSQL via `DATABASE_URL` |
| Neon `production` branch | Free, AWS Frankfurt, fixed 0.25 CU | `neondb` over verified TLS |

This guide describes the target deployment. The production Neon cutover and
live verification are pending. Both Render services deploy from `main` after CI
passes. The API image includes
`db/schema.sql` and the reset snapshot, and listens on Render's `PORT` (local
default 3001). The static site builds from the workspace root with Node 24.22.1
and its bundled npm 11.19.1. `SKIP_INSTALL_DEPS` lets the Blueprint's explicit
`npm ci --include=dev` handle installation before the Vite build.

## Owner cutover

1. In the Neon Console, confirm the existing Free project is in **AWS Frankfurt**
   with branch `production`, database `neondb`, a fixed 0.25 CU compute, and a
   role that can create tables and sequences in its schema. For a fresh setup,
   create a Free project in that region and configure the branch and compute
   with those settings. Free computes suspend after five idle minutes.
2. In Neon **Connect**, select the branch, database and role. Turn off
   **Connection pooling** and copy the direct PostgreSQL URI. Change its
   `sslmode` to `verify-full` for certificate chain and hostname verification.
   The app enables SCRAM channel binding via pg's `enableChannelBinding`.
   The pg driver can negotiate SCRAM-PLUS when offered. It does not enforce
   libpq's URI-level `channel_binding=require` policy. Keep the URI private.
3. After merging, record the migration commit SHA on `main` and open the
   existing Blueprint in Render. Verify the merged Blueprint has synchronized,
   or review and sync it manually before continuing. Confirm the same frontend
   and API services, `/live` as the health check and no Render database in the
   configuration. A deploy triggered before the secret is updated may fail startup.
4. Open **map-capitals-api → Environment**. Replace `DATABASE_URL` with the
   direct Neon URI with `sslmode=verify-full` and set or confirm a valid
   private `RESTCOUNTRIES_API_KEY` for the first import. Keep `CORS_ORIGINS`
   set to the frontend's exact HTTPS origin. Choose **Save, rebuild, and
   deploy** to build from the linked `main` branch. The **Save and deploy**
   option reuses the existing build and can start the old application with the
   new credentials. To target the recorded SHA explicitly,
   choose **Save only**, then **Manual Deploy → Deploy a specific commit**
   and select that SHA. Render disables automatic deploys when you use this
   Dashboard option, so restore **After CI Checks Pass** after verification.
   Later Blueprint syncs preserve the manually configured `DATABASE_URL`
   (`sync: false`). [Render environment save options](https://render.com/docs/configure-environment-variables)
   · [Render manual deploy options](https://render.com/docs/deploys#deploying-a-specific-commit)
5. In **Events**, verify the successful API deploy's SHA matches the recorded
   migration SHA or a later `main` commit containing it. Verify HTTPS
   `GET /live` returns 200 and **Settings → Health Checks** shows `/live`.
   Check **Logs** for successful first-time initialization in `seeded` mode.
   Complete the live checks below before deleting the old database.
6. After verification, confirm the current Blueprint omits `map-capitals-db`
   and no service or environment group still uses it. If the expired resource
   is still present, verify its name and that the data is disposable before
   deleting it in that database's Render Dashboard settings. Removing the
   YAML definition leaves the old resource intact. Future syncs of the
   updated Blueprint will not recreate it.

For a new deployment, create a Blueprint from `main` and the root
`render.yaml` in a Render Hobby workspace. Review its two services and Free API
plan before applying. Render prompts for `DATABASE_URL`, `RESTCOUNTRIES_API_KEY`,
`CORS_ORIGINS`, `VITE_API_BASE_URL` and `VITE_MAPBOX_TOKEN` during creation.
Use exact public HTTPS origins without a trailing slash. Use a public Mapbox
token with the required scopes and frontend URL restriction. Vite embeds its
settings in the static build, so rebuild the frontend if those values change.
Keep database and REST Countries credentials in the API environment, out of
Git, build assets, logs and screenshots.

## Startup and health

The API waits for PostgreSQL, takes an advisory transaction lock on first
initialization, fetches REST Countries data, and commits the schema, capitals,
metadata and completion marker together. A failed initialization rolls back.
The API opens its listener only after initialization succeeds. Later starts
load metadata from PostgreSQL without reimporting, and CRUD changes persist
across restarts. The key can be removed after a successful import and kept
privately for a future empty database.

Render probes `GET /live` every few seconds without querying PostgreSQL.
Use `GET /health` on demand to check database availability. An outage can
return 500 from `/health` while Render sees a live API. This allows temporary
database interruptions to recover without a Render restart and lets Neon
suspend during idle periods. Avoid scheduled pings and database polling.

The pg pool discards broken idle connections so subsequent requests can
reconnect. The per-connection timeout remains two seconds, with bounded retries
during startup. Individual requests can fail during an outage or slow
reconnect. The two-second timeout needs validation against a suspended Neon
compute. Measure the first capital request in the warm-API check below before
considering a change.

## Free-tier usage

As of 8 December 2026, Neon documents 100 projects, 10 branches per project,
100 CU-hours and 5 GB of public transfer per project per month, and 1 GB of
PostgreSQL storage per project with a 20 GB total storage cap. At 0.25 CU,
100 CU-hours covers 400 active hours if this is the only compute in the project.
The idle window before suspension counts as active time. Compute or public
transfer exhaustion can suspend compute until the next billing period. Monitor
project usage and recheck [Neon's published limits](https://neon.com/docs/introduction/plans).

- **Render compute.** The workspace shares 750 Free instance hours per calendar
  month across its running Free web services. At exhaustion, Render suspends
  those services until the next month. The Free API normally spins down after
  15 minutes without inbound traffic and can take about a minute to wake.
  [Render Free limits](https://render.com/docs/free)
- **Render bandwidth and builds.** A Hobby workspace currently includes 5 GB
  of outbound bandwidth and 500 Starter pipeline minutes per month, shared
  across services. Both the static site and API use these allowances. With a
  payment method, Render can bill for overages. Without one, bandwidth
  exhaustion suspends Free services and pipeline exhaustion pauses new builds
  until the next month. Existing builds can still serve when only the pipeline
  allowance is exhausted. A pipeline spend limit applies to builds.
  [Render bandwidth](https://render.com/docs/outbound-bandwidth) · [Render build pipeline](https://render.com/docs/build-pipeline)
- **Service-initiated traffic.** Render can separately suspend a Free web
  service for unusually high public outbound traffic, including connections to
  external databases such as Neon and requests to REST Countries. Render does
  not publish a numeric threshold. Review **Billing → Monthly Included Usage**
  and the API's **Metrics → Outbound Bandwidth** in Render. Check compute,
  transfer and storage usage in the Neon Console.
  [Render Free limits](https://render.com/docs/free) · [Render service metrics](https://render.com/docs/service-metrics) · [Neon plan limits](https://neon.com/docs/introduction/plans)
- **Mapbox.** Mapbox GL JS counts web map loads against its own usage and
  billing limits. Check the Mapbox account's **Statistics** page separately.
  [Mapbox GL JS pricing](https://docs.mapbox.com/mapbox-gl-js/guides/pricing/) · [Mapbox usage statistics](https://docs.mapbox.com/accounts/guides/statistics/)

## Browser configuration and safety

Without `VITE_API_BASE_URL`, all calls retain the existing relative paths for
Vite's development proxy and the Nginx Compose proxy. With it, GET, POST, PUT,
DELETE and reset all use the same configured base. No external rewrite/proxy is
needed on the Static Site. HTTPS API access avoids browser mixed-content errors.

`CORS_ORIGINS` permits only exact configured HTTP(S) origins, JSON preflights and
the existing methods. Production without an allowlist grants no cross-origin
access; local same-origin Docker calls continue working. Development retains its
existing permissive default. Adding a custom frontend domain requires updating
this allowlist, Mapbox restrictions and rebuilding any changed Vite settings.
CORS is **not authentication**; direct API clients can still send requests.

`PUBLIC_DEMO=true` enables two shared per-instance one-minute budgets:

- 60 attempted POST/PUT/DELETE capital writes, across all write routes.
- 3 attempted resets, independent of the capital-write budget.

Rejected/invalid attempts also consume their budget. GET/HEAD/OPTIONS and health
remain available. A blocked write returns 429 with `Retry-After` and the UI asks
the visitor to wait a minute; it does not retry an uncertain write automatically.
Budgets deliberately apply to **all visitors together**, reset on a process
restart, and are not a distributed/per-user fairness or DDoS guarantee. A visitor
can exhaust the shared allowance temporarily. This is a small disposable demo,
not an authenticated multi-tenant service.

Fastify keeps `trustProxy: false`. The budgets use two constant keys rather than
`X-Forwarded-For`, `Forwarded` or a guessed Render proxy-hop count, so a forged IP
header cannot create a fresh quota or grow an IP-key cache. Bodies are limited to
16 KiB, names/countries to 200 characters, and receiving a request has a 15-second
deadline. Existing JSON schemas, parameterized SQL, query/transaction limits,
reset serialization and safe errors remain in place. Health failures do not
return database diagnostics or credentials.

## Live acceptance checks

1. **Warm Render API and warm Neon.** Verify HTTPS `/live` and `/health`
   return 200. Verify `/capital` returns the
   imported list and the deployed frontend displays markers and country facts.
   Check the frontend uses the public HTTPS API origin and the API's CORS
   allowlist matches the static site's exact origin.
2. Create and edit a uniquely named disposable capital. Restart the API, verify
   the edit persists, and check startup mode is `loaded`. Delete the record.
   Use **Reset to default** only when discarding shared demo edits is acceptable.
   The demo is public and anonymous, and reset applies to all visitors. Public
   writes and resets have separate shared request limits.
3. **Warm Render API and suspended Neon.** After a successful capital request,
   wait more than five minutes without database-backed requests or browser
   polling. Confirm Neon is suspended in its console. Check `/live` once to
   confirm Render is still warm. Send one `GET /capital` as the first
   database-backed request, without calling `/health` first. Confirm Neon
   wakes and that this first request returns 200 with capitals. Record its
   duration and any timeout. A successful retry alone leaves this check open.
4. **Both Render and Neon suspended.** Leave both services idle for more than
   15 minutes without probing either. Confirm their idle states in the
   dashboards, then open the frontend and verify that capitals load after both
   services wake. If the initial request fails, verify the frontend retry
   recovers and record the initial failure.
5. **Temporary database connection failure.** During an observed transient
   interruption with the API already running, verify `/live` still returns
   200 and `/health` reports the database failure. Once connectivity returns,
   verify `/health` and a fresh `GET /capital` return 200 without restarting
   the API. Record this check as pending if no interruption is observed.

## Troubleshooting

- If the API fails startup, check Deploys and Logs, Neon compute status, the
  direct host and `sslmode=verify-full`, schema permissions and the REST
  Countries key. Fix the issue and redeploy to retry initialization.
- If the frontend fails to fetch, check the exact `CORS_ORIGINS` and the built
  `VITE_API_BASE_URL`. Rebuild after changing Vite settings. For missing maps
  or flags, check Mapbox token restrictions and CDN requests.
- If a public write returns 429, wait for the advertised retry window.
- If the static build fails, check Node/npm, the workspace root and
  `frontend/dist` as the publish directory.

Local Docker Compose and CI use separate PostgreSQL databases. Local PostgreSQL
tests validate schema, transactions and persistence. The production connection,
REST Countries import and Neon idle wake-up require the owner cutover checks.
The public JSON Schema validates Blueprint structure offline. An authenticated
owner can also run `render blueprints validate render.yaml` for workspace checks.

## Historical Render deployment validation

On 28 October 2026, using Node 24.22.1 and npm 11.19.1:

- Root `npm ci`, `npm run check`, `npm test` with an isolated PostgreSQL 16
  `TEST_DATABASE_URL`, and `git diff --check` passed: **175 tests, no skips**.
- `render.yaml` passed the official published Render JSON Schema (Draft 2020-12),
  parsed as YAML and validated locally with AJV. No Render API/account validation
  or provisioning was performed.
- Both existing Dockerfiles built. The API image bootstrapped a completely empty
  managed-style DB without Compose SQL mounts, using the real REST Countries v5
  API (3 pages, 248 capitals). Recreating the API without a REST key loaded stored
  metadata and preserved a write. Docker port 10000, real CORS, 413/400, 429 with
  forged IP headers and DB-backed health were exercised over HTTP.
- The existing Compose configuration built/started in a separate project, using
  a RAM DB mount instead of any developer volume. Nginx HTTP/health, CRUD/reset,
  metadata, browser Mapbox/flags and retention across API restart passed.
  `npm run dev` also served data through its Vite proxy against the test DB.
- The static production-build smoke passed at 1440/390/320px with a separate real
  Docker API origin, real PostgreSQL, Mapbox and flags, country facts, CRUD/reset,
  controlled slow GET and failed GET/retry. Existing loading/mobile-navigation/
  flags browser suites also passed with their mocked capital requests.
- Frontend assets contained no private REST Countries key or database URL.
  `npm audit --omit=dev` reported zero findings; full audit retains the existing
  Vite high/esbuild moderate advisories. The existing large-bundle warning remains.

These local results predate the Neon migration.

## Official references

- [Render Blueprint specification](https://render.com/docs/blueprint-spec)
- [Render HTTP health checks](https://render.com/docs/health-checks)
- [Neon TLS and channel binding](https://neon.com/docs/connect/connect-securely)
- [pg TLS and channel binding](https://node-postgres.com/features/ssl)
