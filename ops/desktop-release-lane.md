# Desktop release lane (CREDBot Desktop / Electron)

Direct Instabox + mac-mini release orchestration — **no GitHub Actions**,
by design. Landed in credlist `main` via
[PR #70](https://github.com/solvys-technologies/credlist/pull/70)
(merged 2026-12-09). Operator spec: `desktop/UPDATER.md`; orchestrator:
`desktop/scripts/release-direct.sh`.

## How it works

- `build-linux --ref REF --channel dev --out DIR` — disposable instabox
  compiles the Linux/dev build (template `agent-browser`, free-plan 4 vCPU
  / 8 GB default; override `--template`/`--org`/`INSTABOX_*`). Explicit
  lifecycle: create → `cp` source tarball → exec extract → background
  build → wait → pull artifacts → delete box. (`instabox run --push` caps
  uploads at 32 MiB; the repo tarball is ~57 MiB, so `run` can't carry it.)
- `build-mac --ref REF --channel beta|stable --out DIR` — sources ship to
  the mac mini over SSH (`tifos@mac-mini`, key
  `~/.ssh/cred_testflight_mac_ed25519`); `desktop/scripts/mac-build.sh`
  builds, signs (Developer ID Application `C2K6F4NY73`) and notarizes
  (`notarytool` via the ASC key) there; artifacts stream back.
- `release --channel dev|beta|stable --ref REF [--dry-run]` — build → scan
  → publish via `release-publish.mjs`. `dev` publishes the live dev
  pointer; `beta`/`stable` always run stage-only (candidates only).
- `promote --version V --channel CH --approved-by LOGIN` — **the gated
  act**. `--approved-by` must match BOTH `DESKTOP_RELEASE_APPROVERS` and
  the local approver file (`$RELEASE_APPROVER_FILE`, default
  `~/.config/credlist-desktop/release-approver`, mode 600). Procedural
  attestation, enforced inside `release-publish.mjs` for any caller.

## Distribution (R2 + edge routes)

- Bucket `solvers-edge-staging-artifacts` (code default in
  `release-publish.mjs`; `R2_BUCKET` overrides). Layout:
  `desktop/channels/{stable|beta|dev}/manifest.json`,
  `desktop/channels/{ch}/candidates/{version}.json`,
  `desktop/releases/{version}/{platform}/{artifact}.{zip,dmg}`,
  `desktop/releases/{version}/release-descriptor.json`.
- Public edge routes on worker `solvers-edge-staging`
  (`solvers-edge-staging.sam-e7a.workers.dev`), implemented in
  `packages/solvers-edge/src/desktop/routes.ts`:
  `GET /v1/desktop/{channel}/manifest.json` (60 s cache) and
  `GET /v1/desktop/files/releases/{version}/{platform}/{file}`
  (immutable, range-capable).
- Canonical base URL is `https://bots.solvys.io` — a Cloudflare zone
  route `bots.solvys.io/v1/desktop/* → solvers-edge-staging` (created
  2026-12-09) carries the traffic. `UPDATE_BASE_URL` defaults to it.
  The Vercel `/api/*` proxy has a 15 s timeout and must NOT be used for
  artifact downloads.
- Channels: `stable` (team default), `beta` (early), `dev` (agents/
  staging — synthetic manifests only until Sam approves real publishes).
- Update client is custom (no electron-updater); strict semver from
  `desktop/package.json`; never downgrades.

## Operating it

- First real `release --channel dev` is operator-gated per UPDATER.md
  (synthetic-only until approved).
- Env needed for publish/promote: `CLOUDFLARE_API_TOKEN`,
  `CLOUDFLARE_ACCOUNT_ID` (wrangler also used for R2 object ops).
- Build boxes and remote build dirs are cleaned on every exit path unless
  `--keep-box` / `--keep-remote`.
- Other scripts in `desktop/scripts/`: `build.mjs`, `instabox-build.sh`,
  `pack-linux-unpacked.sh`.

## Do NOT

- No GitHub Actions, anywhere in this lane (removed on purpose — PR #70).
- Never overwrite/delete objects under `releases/` — immutable; keep last
  3 per platform per channel. Channel manifests are the only mutable
  pointer.
- Agents do not run `promote` for beta/stable — human approver gate.
- Do not route artifact downloads through the Vercel frontend proxy.
- macOS signing only works if the mini's login keychain is unlocked —
  cold-SSH builds fall back to ad-hoc (see ops/mac-mini.md gotchas).

Verified 2026-12-14 against credlist `main`: script names/locations,
command surface and env defaults from `release-direct.sh` header, R2
bucket default + base URL from `release-publish.mjs`, channel/route
semantics from `UPDATER.md`, PR #70 merge date.
