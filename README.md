# BabbelStream

**Speak a draft. Keep your own words. Send it when you’re ready.**

A native macOS menu-bar app for dictating into Slack and other text fields.
German, English, and mixed technical speech, with optional cleanup for punctuation
and filler words. **BabbelStream never presses Enter or sends your message.**

[GOALS.md](GOALS.md) says what BabbelStream is for, what good looks like, and how we weigh simplicity against extra mechanisms.

## Install

**0.6.1 · Apple Silicon · macOS 13+ · Non-notarized pilot**

Remote dictation needs an approved OpenAI-compatible provider and your own API
key; provider charges may apply. Optional local models need macOS 14+ and no API
key. Microphone access enables recording; Accessibility enables automatic paste.

This pilot is ad-hoc signed, not notarized by Apple. Use **Privacy & Security →
Open Anyway** where permitted. Managed Macs may require IT approval.
[Release history →](CHANGELOG.md)

### Homebrew

```sh
brew install --cask sichgeis/tap/babbelstream
open /Applications/BabbelStream.app
```

Uses [our own tap](https://github.com/sichgeis/homebrew-tap); Homebrew must already
be installed. Switching from a manual installation? Quit the app and preserve a
backup first. [Installation guidance →](docs/getting-started.md)

### DMG

Download the [DMG](https://github.com/sichgeis/babbelstream/releases/download/v0.6.1/BabbelStream-0.6.1.dmg)
and [checksum](https://github.com/sichgeis/babbelstream/releases/download/v0.6.1/BabbelStream-0.6.1.dmg.sha256).
In their download folder, verify:

```sh
shasum -a 256 -c BabbelStream-0.6.1.dmg.sha256
```

Quit the old app, open the DMG, drag BabbelStream into Applications, and launch
that copy. Eject the image afterward. Source ZIP/tar archives are not installers.

### Optional manual installation helper (pilot)

The helper prepares the latest verified public release. If a newer
release appears before its verified pins are refreshed, it stops instead of
installing an older version. Try the same command again after the maintainer updates it.

**Notice:** This helper removes quarantine from a verified temporary app copy
only after your consent, bypassing its quarantine-based first-open check. It
provides no Apple or malware verification. Follow device policy; if blocked,
contact IT.

[Review the helper](https://github.com/sichgeis/babbelstream/blob/main/scripts/prepare-downloaded-install.sh),
then copy this command into Terminal. Use the same command for installation and
future updates. Quit BabbelStream first; no developer tools or Homebrew are needed.

```sh
/bin/bash -c 'set -e; babbelstream_helper="$(/usr/bin/mktemp -t babbelstream-helper)"; cleanup() { /bin/rm -f "$babbelstream_helper"; }; trap cleanup EXIT; /usr/bin/curl --fail --location --proto "=https" --proto-redir "=https" --tlsv1.2 --connect-timeout 20 --max-time 60 --output "$babbelstream_helper" https://raw.githubusercontent.com/sichgeis/babbelstream/main/scripts/prepare-downloaded-install.sh; /bin/bash "$babbelstream_helper" "$@"' babbelstream --update
```

1. The helper checks your installed version, then downloads and verifies its
   current supported release. If that exact release is installed, it stops there.
2. Read the notice and type **prepare** (any letter case), or press Return to cancel.
3. The illustrated installer window opens. Preserve your previous app as a
   rollback copy, then drag BabbelStream onto its Applications folder. Launch
   the installed copy yourself.
4. Check Diagnostics against the version/build/source printed in Terminal. Eject the installer
   with Command-E, then delete the temporary folder printed in Terminal.

The helper refuses Homebrew-managed installations. Ordinary Homebrew and DMG
installation preserve quarantine.

<details>
<summary>Helper options and verification</summary>

Each run downloads the current helper from `main` and deletes it on exit. You
are trusting the current code in this repository. The helper carries the expected
release version, checksum and app signature, and verifies them before asking for
consent. These checks confirm the expected artifact, not a trusted publisher.

The same command handles first installation and updates, and refuses downgrades.
Release maintainers refresh the helper’s release pins for each supported version;
your saved command stays the same. It does not run in the background or replace
the installed app automatically: you still consent and drag it in Finder.

From a checkout, run `bash scripts/prepare-downloaded-install.sh --download` or
`bash scripts/prepare-downloaded-install.sh --update`. Pass a downloaded DMG’s
path instead of `--download` to use a local file. Add `--verify-only` before the
mode to verify without changing quarantine or opening Finder.

Without provider options, only quarantine on the prepared app copy changes. The original DMG, installed
app, other metadata, global security settings, permissions, Keychain, and provider
settings stay untouched. Device policy may also block the script itself.

For a prefilled connection, append all four options to the command:
`--provider-url HTTPS_ORIGIN --model-routing ROUTING --transcription-model MODEL --cleanup-model MODEL`.
Routing is `standard-openai` or `litellm-openai-namespace`. The helper previews the
settings before the same consent prompt, disables personal fallback/direct mode,
and requires your own API key in the app afterward. Existing connection fields
are replaced only when these options are supplied. No API keys in shell commands.

[Helper boundaries and release pinning →](docs/operations.md#cutting-a-public-pilot-release)

</details>

## Set up once

1. Open **Set Up BabbelStream…** from the app’s menu.
2. Allow **Microphone** and **Accessibility**. Without Accessibility, copy the
   completed draft and paste it manually.
3. In **Provider Settings**, choose where transcription runs and click **Apply Settings**.

   | Choice | Setup |
   | --- | --- |
   | **On this Mac** | On Apple Silicon with macOS 14+, select **Parakeet Ultra**, confirm the 632 MB download and wait for preparation. Local transcription works offline without an API key. Optionally download and enable the 2.74 GB Qwen cleanup model. |
   | **Remote provider** | Enter your approved provider URL, model routing and your own API key. Review the saved audio and cleanup destinations. Provider charges may apply. |

4. Try the local paste test, then dictate harmless sample text into an unsent
   draft. The paste test replaces the clipboard; it uses no microphone or provider.

Leave the language hint empty for mixed German-English speech. For a LiteLLM
proxy using `openai/*`, select **LiteLLM (openai/ model prefix)** in Provider settings.
Remote cleanup defaults to GPT-6 Luna with reasoning off. If your proxy exposes
the namespaced model, use `openai/gpt-6-luna` in **Advanced → Cleanup model**.
[Full setup guide →](docs/getting-started.md)

## Dictate where you write

| Action | Result |
| --- | --- |
| Tap `Control + Option + Space` | Start hands-free; tap again to stop |
| Hold the shortcut for at least 0.5 seconds | Push-to-talk; release to stop |
| Press Escape while active | Cancel recording or processing |
| Switch to another app | Keep the draft available for copying instead of pasting there |

Delivery copies the draft to the clipboard and posts `Command + V` in the original
app. Review it before sending. **Copy Last Draft** recovers the session’s draft;
**Failed Recordings…** handles failed attempts; **Teach Correction…** adds vocabulary.

## Update

Finish active work and quit normally first. **Copy Last Draft** is session-only
and is lost on quit.

```sh
brew update
brew upgrade --cask sichgeis/tap/babbelstream
open /Applications/BabbelStream.app
```

For manual installations, use a newer DMG or the current helper’s `--update` mode.
Check Diagnostics afterward. macOS or Keychain may require approval again.
Settings, dictionary entries, and retained recordings carry forward. If you
installed manually, keep a rollback copy before switching to Homebrew.
[Rollback guidance →](docs/operations.md#rollback)

## Troubleshooting

### Dictation copies the draft but does not paste into Codex or another app

Check Accessibility and keep the original app focused.
[Paste and permission repair →](docs/troubleshooting.md#dictation-copies-the-draft-but-does-not-paste-into-codex-or-another-app)

### Homebrew says installed, but the app is missing

[Restore the app without deleting settings or keys →](docs/troubleshooting.md#homebrew-says-installed-but-the-app-is-missing)

### Keychain asks for your password after every restart

[Repair access for the current app →](docs/troubleshooting.md#keychain-asks-for-your-password-after-every-restart)

## Privacy by default

- Recording starts on request. Local transcription processes audio on this Mac. Remote transcription sends audio to the applied provider. Optional cleanup processes the transcript and dictionary hints at the selected cleanup destination.
- Successful audio is deleted. Failed or interrupted stopped recordings remain
  locally until recovery succeeds or you delete them.
- Drafts stay in session memory and the clipboard unless you enable the local
  archive. Other apps and clipboard managers may read clipboard text.
- Keys stay in macOS Keychain. Personal OpenAI fallback is off by default and
  requires separate consent, a key, and possible personal charges.
- No telemetry, cloud sync, Slack API integration, or auto-send.

Use only content and provider destinations your organization permits.
[Privacy and security boundaries →](docs/architecture.md#runtime-and-security-boundaries)

## Uninstall

Disable launch at login if enabled, then quit. For Homebrew installations, run
`brew uninstall --cask sichgeis/tap/babbelstream`; otherwise remove the Applications
bundle. Keys, settings, dictionary, failed recordings, and optional archives remain.
[Remove local data deliberately →](docs/getting-started.md#remove-local-data-deliberately)

## Local checks and build

```sh
task check
scripts/build-app.sh
```

Swift, SwiftUI, and AppKit, with pinned FluidAudio and llama.cpp native helpers
for optional local inference. `task check` builds the app and native helpers and
runs the fixture-based `BabbelStreamChecks` executable plus release-tooling,
installer, and public-hygiene checks (the local Command Line Tools environment
cannot run `swift test`). See [docs/operations.md](docs/operations.md) for local
install, signing, and release procedures.

## Documentation

The source code and `BabbelStreamChecks` are the source of truth; GitHub issues
and merged pull requests hold task specifications, plans, and evidence.

| Document | Owns |
| --- | --- |
| [GOALS.md](GOALS.md) | Purpose, lean trade-offs, and non-goals |
| [AGENTS.md](AGENTS.md) | Agent workflow, checks, public hygiene, and issue/PR/release rules (`CLAUDE.md` imports it via `@AGENTS.md`) |
| [docs/architecture.md](docs/architecture.md) | Module, subprocess, and security/privacy boundaries |
| [docs/decisions.md](docs/decisions.md) | Explicit, non-obvious guardrails (current state only) |
| [docs/operations.md](docs/operations.md) | Local dev, build/signing modes, GitHub Releases, Homebrew tap, helper pinning, and rollback |
| [docs/getting-started.md](docs/getting-started.md) | End-user installation, setup, provider choices, and data removal |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Accessibility paste, missing Homebrew app, and Keychain access repairs |
| [CHANGELOG.md](CHANGELOG.md) | User-visible changes by version |
