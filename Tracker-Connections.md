c2c_tracking (repo `c2corg/c2c_tracking`) handles OAuth linking and activity sync with Strava, Garmin, Suunto, Decathlon, Polar and Coros. It runs as a sidecar next to c2c_ui on `ui0`/`ui1`, behind HAProxy at `tracking.camptocamp.org` (two replicas for redundancy, automatic failover via `/health` checks every 2s).

## How it works

**Auth**: c2c_tracking doesn't issue its own JWTs - it verifies tokens signed by v6_api. `TRACKING_JWT_SECRET_KEY` must be set to the *exact same value* as v6_api's `jwt_secret_key` (shared HMAC secret). A mismatch fails every authenticated call (`/users/:id/status`, `/users/:id/activities`) with a real 401 - looks like a CORS problem from the frontend but isn't.

**Sync, per vendor**:
- **Strava / Suunto / Decathlon / Coros**: last ~30 activities pulled on account link, then a webhook fires on each new activity.
- **Garmin**: no pull call exists; linking calls `garminApi.backfillActivities(days, ...)`, which asks Garmin to replay N days of history asynchronously via the normal webhook.
- **Polar**: webhook-only, nothing pulls past activity history.

All vendors except Garmin **silently drop** any activity whose GPS track couldn't be parsed (only an `info`-level log, by design - no point storing a trackless activity). A parsing bug in a vendor's format can therefore cause total, silent data loss for that vendor until someone notices.

**Two replicas, shared state**: webhook subscription ids/secrets live in the shared DB, not per-instance. Only one replica needs to successfully register a subscription; either replica can then handle incoming webhooks. A `"... couldn't be requested, maybe another webhook is already registered"` warning on one replica at startup is expected noise if the other replica logs `"Found matching ... webhook subscription"` - not a sign of breakage.

## Recovering missed activities

**Strava only, for now.** Confirmed incident: Strava changed its activity-streams response format at some point before 2025-09; the old parsing code threw on every fetch, so between then and v2.5.2 (deployed 2026-09) **no Strava activity was synced at all**, silently. Strava keeps full history server-side, so it's recoverable:

```bash
BACKFILL_DELAY_MS=1000 npm run backfill:strava
```

Re-syncs, for every user with a linked Strava account, their most recent activities (Strava's default page size, 30 - matches `MAX_ACTIVITIES_PER_USER`, nothing further back is recoverable without adding pagination). Safe to re-run - deduped by vendor+activity id. `BACKFILL_DELAY_MS` (default 1000ms) paces requests between users to stay under Strava's rate limits.

**Other vendors**: Suunto/Decathlon/Coros have the same fetch-on-link shape, so an equivalent script is *possible*, but nobody has confirmed they actually hit a similar bug - check before building one. Garmin would just need a wider window on the existing `backfillActivities()` call. Polar has no code path to backfill from at all currently (would need new work, if Polar's API even supports it).

## Gotcha: compose changes need a recreate, not a restart

`docker compose ... restart` reuses the existing container as-is - it does **not** pick up `dns:` or other container-level compose settings. Use `docker compose ... up -d <service>` to actually recreate it. Bit us after adding a DNS-resolver bypass to `tracking` (Docker's embedded DNS couldn't resolve external hosts like `api.strava.com`) - one replica kept failing with `getaddrinfo EAI_AGAIN` until properly recreated.
