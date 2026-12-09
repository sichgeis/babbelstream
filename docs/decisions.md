# Decisions

Current-state architectural and product guardrails explicitly decided by the maintainer.

**Inclusion bar:** Add an entry only for a deliberate choice where someone reading the code and tests could otherwise reasonably guess wrong, re-litigate the trade-off, or try to "fix" an intentional constraint. Keep entries to 2–4 lines, reflect current state only (rewrite or remove when a decision changes — never append), link to the enforcing source files, and cite the GitHub issue or PR when relevant. Never restate implementation details that are already clear from the code, workflows, or schemas.

- **Native macOS draft-only helper (never auto-send).**
  BabbelStream stays a native Swift/AppKit/SwiftUI menu-bar utility using clipboard + synthetic `Cmd+V` into the focused app—never a Slack bot/API integration, browser extension, or Electron app, and it never posts Enter. Do not add Slack APIs or auto-send paths; enforced in [TextInsertion.swift](../Sources/BabbelStreamCore/TextInsertion.swift) and [AppState.swift](../Sources/BabbelStreamApp/AppState.swift).

- **Executable `BabbelStreamChecks` instead of `swift test`.**
  The local Command Line Tools environment does not expose runnable XCTest or Swift Testing through SwiftPM, so behavior checks live in the executable `BabbelStreamChecks` target run via `task check`. Do not add a misleading empty `swift test` target until the toolchain supports it cleanly; see [Package.swift](../Package.swift) and [Taskfile.yml](../Taskfile.yml).

- **Isolated, network-denied subprocesses for local inference.**
  Optional on-device speech (`NativeSpeech` / FluidAudio) and cleanup (`NativeCleanup` / llama.cpp) run as bounded one-shot child processes under OS network denial with suppressed upstream logs—never as resident HTTP servers. Only Parakeet and Qwen3.5-4B are enabled; Qwen3-ASR and Granite remain intentionally deferred; see [LocalSpeechRuntime.swift](../Sources/BabbelStreamCore/LocalSpeechRuntime.swift) and [LocalCleanupRuntime.swift](../Sources/BabbelStreamCore/LocalCleanupRuntime.swift).

- **Explicit Keychain origin approval and recovery ownership.**
  API keys live exclusively in macOS Keychain and changing a provider origin invalidates prior key approval so a key is never silently reused at a new host. Stopped audio uses a `.m4a.stopped.json` ownership marker until safely adopted under `Application Support/BabbelStream/Recovery`; never log transcripts, drafts, audio, clipboard content, or keys. Enforced in [SecretStore.swift](../Sources/BabbelStreamCore/SecretStore.swift), [ProviderOrigin.swift](../Sources/BabbelStreamCore/ProviderOrigin.swift), and [StoppedAudioOwnership.swift](../Sources/BabbelStreamCore/StoppedAudioOwnership.swift).

- **Non-notarized ad-hoc Homebrew pilot and narrow manual-helper quarantine exception.**
  Public pilot releases on GitHub Releases and `sichgeis/homebrew-tap` use clean, tagged, ad-hoc-signed DMGs (exactly two assets: `.dmg` and `.dmg.sha256`), while `BUILD_MODE=distribution` remains strictly fail-closed for Developer ID signing. Only [prepare-downloaded-install.sh](../scripts/prepare-downloaded-install.sh) may strip `com.apple.quarantine` on its verified staged app copy (and merge explicit non-secret provider flags while the app is closed) after exact interactive consent—never add cask hooks, TCC resets, or silent Keychain access.
