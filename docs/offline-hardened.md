# Hardened Offline Build (`offline-hardened`)

Self-built, kernel-sandboxed, zero-network variant of [sw33tLie/macshot](https://github.com/sw33tLie/macshot) built on GitHub Actions with SLSA Build Provenance (`gh attestation verify`).

## What This Branch Changes (on top of upstream `v4.4.0`)

1. **`macshot/macshot.entitlements`**
   - Keeps `com.apple.security.app-sandbox = true`.
   - Removes `com.apple.security.network.client` and Sparkle mach-lookup exceptions so the macOS kernel sandbox blocks all outbound network connections.
2. **`macshot/Info.plist`**
   - Sets `SUEnableAutomaticChecks` to `false`.
   - CI also strips the `Google OAuth` entry from `CFBundleURLTypes`.
3. **`macshot/AppDelegate.swift`**
   - Initializes Sparkle with `startingUpdater: !BuildVariant.isOffline` and guards `checkForUpdates()` when offline.
4. **`macshot/Services/TranslationService.swift`**
   - Under `#if OFFLINE`, forces `.apple` (macOS 15+ on-device Translation) and disables fallback to `translate.googleapis.com`.
5. **`.github/workflows/build-offline.yml`**
   - Runs on GitHub's free public `macos-26` runner (~4–5 min) on pushes to `offline-hardened` (ignoring doc-only changes) or manual `workflow_dispatch`.
   - Builds only the `OFFLINE` variant, ad-hoc signs with the hardened entitlements, zips `macshot Offline.app`, and attaches SLSA provenance via `actions/attest-build-provenance@v2`.

## Verified Baseline (`v4.4.0`, commit `6370d0d23d`)

- **Audit summary:** Pure Swift/AppKit, no prebuilt `.dylib`/`.framework` blobs, no custom Xcode `shellScript` build phases, 3 SPM deps (`Sparkle`, `libwebp-Xcode`, `Swift-WebP`). Local Apple `Vision` OCR; video captions enforce `requiresOnDeviceRecognition = true`. `CGEvent.tapCreate` is only enabled on demand during scroll capture and recording keystroke overlay.
- **Settings note:** `macshot://` URL scheme defaults to enabled in `AppDelegate.swift` (can be turned off in Settings).
- **Build run:** `48232426577` (commit `668cdac`, 4m55s)
- **Artifact SHA-256:** `18c84eeea9912e8bd4bc202da245f2c1edf459e55594c836db8dfc905e151bc9`
- **Runtime check (macOS 15.8.3, after running OCR):** `0.0%` idle CPU, 1 process (18 threads), **0 network sockets** (`lsof -nP -a -i -p <PID>`), `255 MB` footprint (`163 MB` compressed, `159 MB` clean Apple Vision neural cache).

## Upgrading to a New Upstream Release

Prefer merging a tagged stable release (e.g. `v4.5.0`) rather than raw `main` so you only audit released code:

```bash
# 1. Make sure upstream remote exists and history is unshallowed (if cloned with --depth 1)
git remote add upstream https://github.com/sw33tLie/macshot.git 2>/dev/null || true
git fetch --unshallow upstream 2>/dev/null || git fetch upstream --tags

# 2. Audit upstream changes before merging
git diff v4.4.0..v4.5.0 -- macshot/macshot.entitlements macshot/Info.plist \
  macshot.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved \
  .github/workflows/build-release.yml
git log --oneline v4.4.0..v4.5.0

# 3. Merge the new tag into offline-hardened and push
git checkout offline-hardened
git merge v4.5.0
git push fork offline-hardened
```

### Heads-up for `v4.5.0+`

- **`macshotOCRService` XPC helper:** Upstream `main` moved Vision OCR into a separate XPC helper so the ~150–200 MB Apple neural cache can be reclaimed after OCR finishes. Verify `.github/workflows/build-offline.yml` signs any new `.xpc` bundle under `Contents/XPCServices/` and check its entitlements have no network access.
- **Renamed Xcode build flags:** Upstream `main` renamed `PRODUCT_NAME` / `PRODUCT_BUNDLE_IDENTIFIER` to `MACSHOT_PRODUCT_NAME` / `MACSHOT_BUNDLE_ID`. Check upstream's `.github/workflows/build-release.yml` when merging and update `.github/workflows/build-offline.yml` accordingly.

## Downloading, Verifying, and Installing

```bash
RUN_ID=$(gh run list --repo costasloop/macshot --branch offline-hardened --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN_ID" --repo costasloop/macshot --exit-status

rm -rf build-dist && mkdir -p build-dist
gh run download "$RUN_ID" --repo costasloop/macshot --name macshot-offline-hardened --dir build-dist

# Cryptographically verify the zip came from costasloop/macshot's workflow
gh attestation verify build-dist/macshot-offline-app.zip --repo costasloop/macshot

# Extract and verify signature + sandbox entitlements (confirm NO network.client)
ditto -x -k build-dist/macshot-offline-app.zip build-dist/
codesign --verify --deep --strict "build-dist/macshot Offline.app"
codesign -d --entitlements :- "build-dist/macshot Offline.app"

# Install
rm -rf "/Applications/macshot Offline.app"
cp -R "build-dist/macshot Offline.app" "/Applications/"
open "/Applications/macshot Offline.app"
```

## Optional: Keep Screen Recording Permission Across Upgrades

CI builds use ad-hoc signing (`codesign --sign -`), so replacing the app changes its CDHash and macOS TCC asks you to re-enable Screen Recording permission. To avoid re-granting on every upgrade without a paid Apple Developer account:

1. Open **Keychain Access** → *Certificate Assistant* → *Create a Certificate* → set **Certificate Type** to **Code Signing** (e.g. `Local MacShot Sign`).
2. Re-sign the extracted app locally before copying to `/Applications`:
   ```bash
   APP="build-dist/macshot Offline.app"
   CERT="Local MacShot Sign"
   find "$APP/Contents" \( -name "*.xpc" -o -name "*.app" -o -name "*.dylib" -o -name "*.framework" \) -print0 \
     | while IFS= read -r -d '' item; do codesign --force --sign "$CERT" "$item"; done
   [ -f "$APP/Contents/Frameworks/Sparkle.framework/Versions/B/Autoupdate" ] && \
     codesign --force --sign "$CERT" "$APP/Contents/Frameworks/Sparkle.framework/Versions/B/Autoupdate"
   codesign --force --sign "$CERT" --entitlements build-dist/macshot-offline.entitlements "$APP"
   codesign --verify --deep --strict "$APP"
   ```
