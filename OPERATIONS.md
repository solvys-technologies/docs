# Solvys Operations Registry

Canonical index of operational infrastructure for the org. Read this before
touching release lanes, build machines, cloud sandboxes, or the production
database — the goal is that no session ever has to rediscover this layout.

These files are internal engineering docs (plain Markdown, not published to
the Mintlify site). When a fact below conflicts with something you find in
the wild, the repo source of truth wins — then fix this file.

Last full verification: **2026-12-14** (sources per lane below).

## Lanes

| Lane | File | One-liner |
|------|------|-----------|
| TestFlight / iOS+Mac Catalyst | [ops/testflight-lane.md](ops/testflight-lane.md) | Xcode Cloud builds on push to `main`; launchd poller on the Mac mini uploads IPAs to App Store Connect |
| Desktop DMG / Electron | [ops/desktop-release-lane.md](ops/desktop-release-lane.md) | `desktop/scripts/release-direct.sh` in credlist: instabox compiles, mac-mini signs+notarizes, artifacts land in R2 behind edge routes |
| pricedin-mac-mini | [ops/mac-mini.md](ops/mac-mini.md) | The org's Apple-silicon build/sign machine; reachable only via `tailscale ssh` |
| Instabox | [ops/instabox.md](ops/instabox.md) | Cloud Linux sandboxes — this box plus disposable build capacity |
| Supabase production | [ops/supabase-prod.md](ops/supabase-prod.md) | Project `mxuwageobyibcqsucnqa`, NANO compute — known ceiling, owner-tier decisions |

## Cross-cutting rules — read before doing anything

1. **No GitHub Actions for releases.** The desktop release workflows were
   removed (credlist PR #70, 2026-12-09). Release orchestration is direct:
   operator/agent → instabox + mac-mini → R2. Do not recreate GHA workflows.
2. **Never print secrets.** ASC `.p8` keys, `CLOUDFLARE_API_TOKEN`,
   1Password item values, `INSTABOX_API_KEY`, session cookies — report only
   whether a credential exists and where it lives.
3. **Money is owner-only.** Compute-tier changes, plan upgrades, invoice
   questions, new paid services: flag to Sam, never self-serve.
4. **`promote` is a human-gated act.** Beta/stable desktop channels only go
   live through the approver-allowlisted `promote` command. Agents do not
   self-approve.
5. **R2 `releases/` objects are immutable.** Never overwrite or delete a
   released artifact; keep the last 3 per platform per channel.
6. **On this instabox:** do not kill the `intentd` sitter or the
   `persist-browser` Chromium during cleanup (a sitter kill caused the
   2026-11-22 outage). Never touch `node_modules` in an active Intent
   workspace.
7. **On the mac mini:** codesigning requires an unlocked login keychain —
   cold SSH sessions cannot sign (`errSecInternalComponent`). `~/Desktop`
   and `~/Downloads` are TCC-protected for SSH.
8. **CRED pipeline stays powered on.** Per owner standing instruction
   (2026-12-12): never pause the pipeline for stabilization review unless
   the final review step flags a post.
9. **"Catch-up" / "backfill to WhatsApp"** is a standing owner trigger
   phrase meaning: ingest the accumulated listing backlog and disperse
   eligible listings to the WhatsApp group(s) — the mass-dispersion
   operation, not a status question.
10. **When work needs hands the owner would otherwise lend,** dispatch a
    Devin agent (`devin -p` from a scratch dir under
    `/data/workspace/devin-ops/`) instead of asking the owner — including
    account creation, credential storage in 1Password (vault "Agentic
    Keychain"), and environment diagnosis.

## Where credentials live (pointers, never values)

- App Store Connect API key `AuthKey_6V9FV784CN.p8`:
  `~/.appstoreconnect/private_keys/` on the mac mini.
- Mac-mini SSH key: `~/.ssh/cred_testflight_mac_ed25519` on the instabox
  devops box (used through `tailscale ssh`, see ops/mac-mini.md).
- Instabox API key for this box: `/data/workspace/devin-ops/instabox-api.key`
  (mode 600) or the `INSTABOX_API_KEY` env for the instabox MCP.
- 1Password: `op` CLI, vault **Agentic Keychain**; service-account token is
  loaded by login shells. Empty website entries mean: log in as Sam at
  Solvys via Google OAuth (owner standing instruction).
- Desktop release approver file:
  `~/.config/credlist-desktop/release-approver` (mode 600) on operator
  machines; allowlist env `DESKTOP_RELEASE_APPROVERS`.
