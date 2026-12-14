# pricedin-mac-mini — the org's Apple build/sign machine

M4 Mac mini (arm64, macOS 27), hostname `pricedin-mac-mini.local`,
tailnet name `mac-mini`, tailnet IP `100.95.181.114`. Self-maintaining:
Amphetamine + `caffeinate` keep it awake; launchd agent
`io.solvys.mini-keep-awake` is loaded.

## Access — `tailscale ssh`, not plain ssh

From the instabox devops box:

```sh
tailscale ssh tifos@mac-mini '<command>'
```

using key `~/.ssh/cred_testflight_mac_ed25519`. Gotchas, verified
2026-12-11/14:

- **Direct TCP/22 to `100.95.181.114` is unreachable** — this box's
  tailscaled runs userspace-networking; only `tailscale ssh` (which
  injects a ProxyCommand through tailscaled) works. `tailscale ping`
  confirms reachability.
- `tailscale ssh` doesn't take `-o` flags. To get
  `BatchMode/accept-new/IdentitiesOnly` non-interactively, put an `ssh`
  wrapper earlier in `PATH` — a working one is at
  `/data/workspace/devin-ops/dmg-delivery-20261211/bin/ssh`:
  `PATH=that/dir:$PATH tailscale ssh tifos@mac-mini '...'`
- Non-interactive SSH PATH does NOT include `/opt/homebrew/bin` — node,
  pnpm, xcodegen look "missing" until you use a login shell or absolute
  paths.

## What's installed

- `/opt/homebrew/bin`: `node`, `pnpm`, `xcodegen` (plus `god`,
  `google-oauthlib-tool`)
- `op` (1Password CLI), `cargo` on PATH
- Xcode Command Line Tools (`xcode-select -p`)
- App Store Connect key `~/.appstoreconnect/private_keys/AuthKey_6V9FV784CN.p8`
- Build dirs: `~/goalpost-build`, `~/credbot-build`

## What's ABSENT (do not assume)

- **No Xcode.app** — it's CLT-only; iOS builds happen in Xcode Cloud.
- **No fastlane** (a `fastlane/` config dir exists in the repo; the tool
  is not installed).
- **No credlist checkout** — ship source over via tar/ssh or clone fresh.
- `go` not confirmed installed.

## Signing/notarization caveats (verified 2026-12-11)

- Keychain holds `Developer ID Application: Reginald Frederique
  (C2K6F4NY73)`, but `codesign` over a cold SSH session fails with
  `errSecInternalComponent` (keychain locked). Options: unlock the
  keychain in a GUI session / `security unlock-keychain`, or accept
  `CSC_IDENTITY_AUTO_DISCOVERY=false` + `notarize: false` ad-hoc builds
  (Gatekeeper bypass via right-click → Open).
- `~/Desktop` and `~/Downloads` are TCC-protected for SSH sessions —
  `ls` fails, but file writes succeed (verify with `stat`).

## Launchd agents (verified loaded 2026-12-14)

`com.solvys.xccloud-credcowork` (TestFlight poller, see
testflight-lane.md), `io.solvys.mini-keep-awake`,
`io.solvys.mini-exit-tailscale`, `io.solvys.goalpost-tailscale`,
`io.solvys.goalpost-cloudflare-codex-bridge`, `io.solvys.cloudflared-qm`,
`ai.solvys.timeline.axhelper`, `io.solvys.fintheon-operator-core`,
`sh.solvys.instabox-{16x,16xx,super}-tunnel`,
`application.io.solvys.credcowork.*` (app keepalive).

## Do NOT

- Don't reboot/stop it casually — it's the only macOS signer and the
  TestFlight uploader.
- Don't disable Amphetamine/caffeinate or the keep-awake agent; the box
  sleeps → every lane through it dies.
- Don't `kill` the launchd agents above when "cleaning up".
- Don't assume `~/Desktop` write failure means the FS is broken — it's
  TCC; writes actually work.
