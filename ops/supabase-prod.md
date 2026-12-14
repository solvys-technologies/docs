# Supabase production

Production project: **`mxuwageobyibcqsucnqa`** — NANO compute tier.

## What it is

The production Supabase backing the CRED services (cred-pipeline /
credlist). Treat it as live production data at all times.

## Known limits (measured)

- **NANO compute has no burst write concurrency.** Measured ceiling: do
  not design ingestion/backfill jobs that assume parallel writes will
  scale; batch and serialize instead.
- Compute tier is the bottleneck for write-heavy pipeline work.

## Operating it

- Management API scripts exist at
  `/data/workspace/devin-ops/supabase_mgmt_query.py` on the devops
  instabox (token-backed; never print tokens).
- Project ref `mxuwageobyibcqsucnqa` is also the REST/edge host:
  `https://mxuwageobyibcqsucnqa.supabase.co`.

## Do NOT

- **Compute-tier changes and invoice decisions are owner-only.** Flag to
  Sam; do not upgrade/downgrade compute yourself.
- No destructive ops (drops, truncates, bulk deletes) without explicit
  per-action owner confirmation.
- Don't run mass parallel writes/backfills directly against prod — NANO
  can't absorb them; stage and serialize.
- Never expose service-role keys; anon vs service-role boundaries are
  enforced by the edge layer, not the client.

Note: last verified indirectly 2026-12-14 (project ref and tier from
owner-confirmed ops notes; not re-probed against the Supabase API this
pass).
