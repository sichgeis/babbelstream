# Operations

Runbook for local development, packaging, signing, public releases, Homebrew tap updates, manual install helper pinning, and rollback.

## Toolchain and Local Development

- **SDK selection:** [scripts/swift-project.sh](../scripts/swift-project.sh) selects the validated macOS 26.5 SDK locally (the CLT default macOS 27 SDK lacks required SwiftUI macros). Override only explicitly via `SDKROOT` or `BABBELSTREAM_SDK` and validate fully.
- **Local helpers:** Building `NativeCleanup` on Apple Silicon requires CMake 3.20+ (or `CMAKE=/path/to/cmake`).
- **Canonical checks:**
  ```sh
  task check
  ```
  Builds `BabbelStream`, runs `BabbelStreamChecks`, builds `NativeSpeech` and `NativeCleanup`, and runs release-tooling, installer-helper, and public-hygiene fixture tests.
- **Daily local install loop:**
  ```sh
  scripts/create-local-codesign-identity.sh   # once, for stable local permissions
  scripts/install-dev-app.sh                  # builds, packages DMG, stops running app, opens Finder drag window
  RESTART_ONLY=1 scripts/install-dev-app.sh   # relaunches /Applications/BabbelStream.app after dragging
  ```
  `install-dev-app.sh` never invokes `sudo`; Finder handles `/Applications` authorization.
- **Isolated visual preview (fixture-only, never touches production stores):**
  ```sh
  scripts/preview-layout.sh --settings --settings-tab=provider
  scripts/preview-layout.sh --teach-correction --minimum-window-size
  scripts/preview-layout.sh --personal-dictionary --minimum-window-size
  scripts/preview-layout.sh --dictation-archive --minimum-window-size
  ```
  Optional flags: `--preview-dark`, `--preview-high-contrast`, `--preview-incomplete`.

## Build Modes and Provenance

- `VERSION` holds the semantic version (`MAJOR.MINOR.PATCH`); `BUILD_NUMBER` holds the strictly increasing integer `CFBundleVersion`.
- Increment `BUILD_NUMBER` before every newly distributed build. Preflight compares `BUILD_NUMBER` against the latest reachable release tag (rebuilding an exact clean tagged commit with its own version/build is allowed).

| Mode | Command / Env | Config & Signing | Preconditions |
| --- | --- | --- | --- |
| `development` | `scripts/build-app.sh` / `scripts/package-dmg.sh` | Debug; local identity or ad-hoc | Local dev; may be dirty |
| `candidate` | `task app:candidate` (`BUILD_MODE=candidate`) | Release; ad-hoc by default (`DMG_LAYOUT=plain` default; set `DMG_LAYOUT=finder` for user-facing polished DMG) | Clean commit, increasing `BUILD_NUMBER`; no private signing-key lookup |
| `distribution` | `BUILD_MODE=distribution CODESIGN_IDENTITY="Developer ID Application: ..." scripts/package-dmg.sh` | Release; Developer ID + hardened runtime + secure timestamp | Clean commit/build; **fails closed** without explicit identity, never falls back |

Verify any built bundle with:
```sh
scripts/verify-app.sh <path/to/BabbelStream.app> <candidate|distribution>
```

For optional Apple notarization (requires explicit authorization and an existing Keychain notary profile; never pass credentials on the command line):
```sh
NOTARY_PROFILE="approved-notarytool-profile" scripts/notarize-dmg.sh "dist/BabbelStream-$(cat VERSION).dmg"
```

## Public Hygiene Preflight

Before **every push**:
```sh
python3 scripts/check-public-hygiene.py --history
```

Before **every release**, also scan the optimized executable (and inspect mounted DMG payload metadata):
```sh
python3 scripts/check-public-hygiene.py --history --binary <path/to/BabbelStream.app/Contents/MacOS/BabbelStream>
```
Store private forbidden terms only in untracked `.git/info/hygiene-denylist` (one literal per line).

## Cutting a Public Pilot Release

All release steps require explicit maintainer approval and passing human smoke tests (real microphone, Accessibility, unsent Slack/editor paste, tap/hold hotkey, cancel/recovery).

1. **Finalize `main` and tag:**
   - Ensure `VERSION`, `BUILD_NUMBER`, and `CHANGELOG.md` are aligned on a clean commit on `main`.
   - Create an annotated tag `v<VERSION>` on that exact `main` commit using `sichgeis <25384988+sichgeis@users.noreply.github.com>`.
   - Push `main` and the tag after `python3 scripts/check-public-hygiene.py --history` passes.

2. **Package the canonical polished DMG from the clean tag:**
   ```sh
   BUILD_MODE=candidate DMG_LAYOUT=finder CODESIGN_IDENTITY=- DMG_CODESIGN_IDENTITY=- \
     DMG_NAME="BabbelStream-$(cat VERSION).dmg" scripts/package-dmg.sh
   ```
   Requires an unlocked desktop with Finder automation access. Run `scripts/verify-app.sh` and `--binary` hygiene scan on the packaged app. Ensure the `.dmg.sha256` file uses a portable filename (`BabbelStream-<VERSION>.dmg`, no local absolute path).

3. **Publish GitHub Release (exactly two uploaded assets):**
   - Upload **only** `BabbelStream-<VERSION>.dmg` and `BabbelStream-<VERSION>.dmg.sha256` (start as `--draft`, verify downloaded bytes match, then publish).
   - Never upload `-pretty`, `-r2`, plain candidates, or intermediate builds. Never overwrite published bytes or move a published tag; fix packaging bugs with a new version.

4. **Update `sichgeis/homebrew-tap`:**
   - Download the public release DMG anonymously and verify its SHA-256 matches.
   - Update `Casks/babbelstream.rb` (version, exact HTTPS URL, SHA-256; arm64, macOS minimum; app-only artifact; no hooks, `zap`, `latest`, or `sha256 :no_check`).
   - Run Homebrew style and strict audit (`brew audit --cask --strict ...`), then push to the tap's default branch.

5. **Refresh manual install helper pins on `main`:**
   - Update pinned version, build, source commit, DMG SHA-256, CDHash, and release URL in [scripts/prepare-downloaded-install.sh](../scripts/prepare-downloaded-install.sh) and its fixtures in [scripts/test-downloaded-install.py](../scripts/test-downloaded-install.py) and [scripts/test-installer-release.py](../scripts/test-installer-release.py).
   - Keep the README bootstrap command URL unchanged (`main/scripts/prepare-downloaded-install.sh`).
   - Run `task check`, `task installer:check-release`, and `bash scripts/prepare-downloaded-install.sh --verify-only --download` against the public payload.
   - Merge the pin refresh to `main` and re-verify the downloaded `main` helper.

## Rollback

- Stop advertising a broken release and ship a higher-version fix; never overwrite published release assets.
- For Homebrew users rolling back manually to a known-good DMG:
  ```sh
  brew pin --cask sichgeis/tap/babbelstream
  ```
  Quit BabbelStream, restore the known-good `/Applications/BabbelStream.app`, and verify its version/commit in Diagnostics (local settings, dictionary, recovery, and Keychain stay intact). Once a fixed release ships:
  ```sh
  brew unpin --cask sichgeis/tap/babbelstream
  brew update
  brew upgrade --cask sichgeis/tap/babbelstream
  ```

## Hard Never Rules

- **Never** push directly to `main`, create release tags, upload GitHub releases, or update `sichgeis/homebrew-tap` without explicit release authorization.
- **Never** replace published same-version release assets (`--clobber`) or force-push shared branches/tags.
- **Never** weaken `BUILD_MODE=distribution` to fall back to ad-hoc signing.
- **Never** add Homebrew cask hooks, `zap` stanzas, global Gatekeeper changes, TCC resets, or silent Keychain access.
- **Never** rebuild or restart the maintainer's running `/Applications/BabbelStream.app` automatically after a routine PR merge.
