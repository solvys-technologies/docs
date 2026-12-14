# Instabox — cloud Linux sandboxes

The org's disposable/persistent Linux capacity. This devops box is itself
an instabox machine (`solvys-devops-16x`, id `m_agqz27fsuvzvk5plfngadha5ee`,
tailnet `instabox-solvys-devops-16x`). Managed via the `instabox` CLI
(`/usr/local/bin/instabox`) and the instabox MCP (scoped key in
`INSTABOX_API_KEY`).

## Orgs and sizes (verified 2026-12-14)

- **Builder workspace org** `org_72ba8ab4d57c4bdba85ee8f57272dbec`
  ("sam@solvys.io", role admin): sizes up to **16 vCPU / 32 GB** — use for
  heavy compiles. Pass `--org` / `INSTABOX_ORG` to `release-direct.sh`
  when the free plan is too small.
- **Free org**: 4 vCPU / 8 GB / 20 GB disk; templates limited to
  `agent-browser`, `android`, `omarchy`, `ci` (or snapshots).
- `instabox usage` shows counts/limits; `instabox create --vcpus N
  --mem-mib M` picks a size.

## This box (`solvys-devops-16x`)

- Root disk 16 GiB, `/data` persistent (was 16→83→120→160→**200 GB** via
  live `instabox resize --disk`; grow BEFORE deep cleanup when free < ~15
  GiB — owner directive, no need to ask; shrink requires a stop).
- Persistent work dir `/data/workspace`; standing-ops scratch under
  `/data/workspace/devin-ops/`.
- CLI session is expired here; authenticate ad-hoc with
  `export INSTABOX_API_KEY=$(cat /data/workspace/devin-ops/instabox-api.key)`.
- Keep-alive processes: the `intentd` sitter and `persist-browser`
  Chromium — **do not kill them** (sitter kill caused the 2026-11-22
  outage). Persistent browser profiles live in
  `/data/browser-profiles/`; `~/bin/persist-browser [name] [port]`.
- Docs: `~/MACHINE.md`; instabox MCP `get_machine_guide` / `how_to`.

## As build capacity

- `desktop/scripts/release-direct.sh build-linux` consumes instabox for
  credlist desktop dev builds (see desktop-release-lane.md): explicit
  create → push tarball → build → pull → delete lifecycle.
- `instabox run --push` caps uploads at 32 MiB compressed — too small for
  the credlist tarball (~57 MiB); use the explicit `cp`+`exec` flow.

## Do NOT

- Don't stop/suspend/delete the machine you run on unless explicitly
  asked (the MCP tools refuse without `allow_self`; delete always
  refuses).
- Don't leave `--keep-box` build boxes running — they bill quota.
- Don't touch `node_modules` inside active Intent workspaces; stale
  verification clones under `/data/tmp` are safe to delete (>1 day old).
- Disk-full history: pnpm hardlinks mean deleting `node_modules` frees
  little until `pnpm store prune`; see `~/MACHINE.md` safe-delete list.
- Never print the API key.
