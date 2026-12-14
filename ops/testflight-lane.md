# TestFlight lane (CREDCoWork iOS + Mac Catalyst)

Ships the CREDCoWork app to TestFlight: Xcode Cloud compiles and signs, a
poller on the mac mini uploads the resulting IPAs to App Store Connect.
Mac Catalyst macOS `.pkg` goes through the same lane.

## How it works

1. **Xcode Cloud workflow `CREDCoWork TestFlight`** (configured in App Store
   Connect) compiles + signs on every push to `main` of
   `solvys-technologies/credlist`. The app source lives in `cowork-ios/`
   (`project.yml` is the xcodegen source of truth; the generated
   `CREDCoWork.xcodeproj` is committed so the project opens without
   XcodeGen). Requirements: Xcode 26+, iOS 26 deployment target, Swift 6,
   Apple team `C2K6F4NY73`.
2. **Upload poller on the mac mini.** launchd agent
   `com.solvys.xccloud-credcowork` runs
   `/usr/bin/python3 /Users/tifos/.solvys/credcowork-testflight/poller.py`
   every 300 s (`StartInterval=300`, `RunAtLoad=true`). The poller pulls
   finished Xcode Cloud builds via the App Store Connect API and uploads
   the IPA for TestFlight processing. Sibling scripts in the same dir:
   `uploader.py`, `asc.py`; logs at `launchd.out.log` / `launchd.err.log`.

## Where things live

- Mini handoff dir: `~/.solvys/credcowork-testflight/` on
  pricedin-mac-mini — scripts, IPA backlog (`credcowork-*.ipa`), logs.
- ASC API key: `~/.appstoreconnect/private_keys/AuthKey_6V9FV784CN.p8`
  on the mini (never print it).
- Repo: `cowork-ios/` — incl. `ExportOptions-TestFlight.plist`,
  `scripts/testflight-upload.sh`, `fastlane/` dir (note: fastlane is NOT
  installed on the mini; treat that dir as legacy/config).
- LaunchAgent plist: `~/Library/LaunchAgents/com.solvys.xccloud-credcowork.plist`.

## Operating it

- Check the poller: `tailscale ssh tifos@mac-mini 'launchctl list | grep xccloud;
  tail -20 ~/.solvys/credcowork-testflight/launchd.err.log'`
- Kick it manually: `launchctl kickstart gui/$(id -u)/com.solvys.xccloud-credcowork`
  (or just wait ≤5 min — it self-runs).
- Regenerate the project after editing `project.yml`: `xcodegen generate`
  (xcodegen is at `/opt/homebrew/bin/xcodegen` on the mini).
- Watch Xcode Cloud status in App Store Connect; the mini only handles the
  upload half, not the build half.

## Do NOT

- Do not install Xcode.app or fastlane on the mini "to make it easier" —
  the lane is deliberately Xcode-Cloud-only on the build side; the mini is
  a signer/uploader, not an iOS builder.
- Do not move or rename `~/.solvys/credcowork-testflight/` — the launchd
  plist hardcodes absolute paths.
- Do not print or copy the ASC `.p8` key.

Verified 2026-12-14: launchd agent loaded (pid seen), plist interval 300,
poller/uploader/asc.py + IPA backlog present, key file present,
Xcode.app absent, fastlane absent.
