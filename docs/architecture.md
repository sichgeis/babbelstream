# Architecture

BabbelStream is a native macOS 13+ menu-bar application with an optional macOS 14+ on-device inference boundary. This document maps real module, process, and security boundaries; source code and `BabbelStreamChecks` are the source of truth for behavior.

## Targets and Module Boundaries

- **Executable shell (`BabbelStreamLauncher`):** Thin entry point in [main.swift](../Sources/BabbelStreamLauncher/main.swift) launching [BabbelStreamApp.swift](../Sources/BabbelStreamApp/BabbelStreamApp.swift). Separating the launcher lets `BabbelStreamChecks` import `BabbelStreamApplication` with `@testable` without running a live app.
- **Application layer (`BabbelStreamApplication`):** [AppDelegate.swift](../Sources/BabbelStreamApp/AppDelegate.swift) composes stores, UI controllers, and the main-actor coordinator [AppState.swift](../Sources/BabbelStreamApp/AppState.swift). [AppRuntime.swift](../Sources/BabbelStreamApp/AppRuntime.swift) isolates diagnostic logging and temporary-directory discovery so checks run against in-memory/temp fixtures.
- **Core layer (`BabbelStreamCore`):** Independent of AppKit UI windows; owns policies, audio recording, hotkeys, Keychain access, provider HTTP clients, local-model runtimes, recovery/archive persistence, and clipboard paste.
- **Verification target (`BabbelStreamChecks`):** Executable fixture suite in [Sources/BabbelStreamChecks/main.swift](../Sources/BabbelStreamChecks/main.swift) covering policies, loopback HTTP transport, local helper contracts, recovery ownership, and fake-driven `AppState` workflows.

## Runtime and Security Boundaries

### 1. Input, Capture, and Delivery Boundary
- **Global hotkey & recording:** [HotkeyService.swift](../Sources/BabbelStreamCore/HotkeyService.swift) (Carbon) + [AudioRecording.swift](../Sources/BabbelStreamCore/AudioRecording.swift) (AVFoundation). Tap (< 0.5 s) latches hands-free recording; hold (≥ 0.5 s) runs push-to-talk.
- **Draft-only paste:** [TextInsertion.swift](../Sources/BabbelStreamCore/TextInsertion.swift) captures the frontmost target application at recording start, copies the final draft to `NSPasteboard`, verifies the target app is still frontmost and Accessibility is granted, and posts synthetic `Cmd+V` (never Enter). Focus changes or missing Accessibility fall back cleanly to copy-only.
- **Local paste test:** [LocalPasteTest.swift](../Sources/BabbelStreamApp/LocalPasteTest.swift) reuses the insertion service against only its own `NSTextView` without reading external editors, existing clipboard content, keys, or archives.

### 2. Credentials and Remote Provider Boundary
- **Secrets:** [SecretStore.swift](../Sources/BabbelStreamCore/SecretStore.swift) stores primary and personal-fallback API keys in separate macOS Keychain items. Non-secret `UserDefaults` markers avoid unnecessary Keychain reads at startup.
- **Origin approval:** [ProviderOrigin.swift](../Sources/BabbelStreamCore/ProviderOrigin.swift) binds saved key approval to the applied provider origin; changing the host invalidates approval until the user explicitly re-applies.
- **Remote transport & hedging:** [OpenAICompatibleProviders.swift](../Sources/BabbelStreamCore/OpenAICompatibleProviders.swift), [HedgedTranscription.swift](../Sources/BabbelStreamCore/HedgedTranscription.swift), and [PersonalOpenAIFallback.swift](../Sources/BabbelStreamCore/PersonalOpenAIFallback.swift) run against an immutable settings snapshot per dictation. Slow primary transcription may hedge with Mini after 10 s within a 75 s deadline; personal OpenAI fallback is opt-in and triggers only when every primary/hedge attempt qualifies.

### 3. On-Device Inference Boundary (macOS 14+, Apple Silicon)
- **Model management:** [LocalModels.swift](../Sources/BabbelStreamCore/LocalModels.swift) and [LocalModelCatalogData.swift](../Sources/BabbelStreamCore/LocalModelCatalogData.swift) download pinned Hugging Face assets only after user confirmation, verify size and SHA-256 in private staging, and activate atomically.
- **Sandboxed speech helper (`NativeSpeech`):** [NativeSpeech/Sources/BabbelStreamLocalSpeech/main.swift](../NativeSpeech/Sources/BabbelStreamLocalSpeech/main.swift), invoked by [LocalSpeechRuntime.swift](../Sources/BabbelStreamCore/LocalSpeechRuntime.swift), runs one-shot Parakeet inference via FluidAudio under OS-enforced network denial, suppresses upstream console logs, and returns bounded output over a private pipe.
- **Sandboxed cleanup helper (`NativeCleanup`):** [NativeCleanup/main.cpp](../NativeCleanup/main.cpp), invoked by [LocalCleanupRuntime.swift](../Sources/BabbelStreamCore/LocalCleanupRuntime.swift), runs one-shot static `llama.cpp` inference (Qwen3.5-4B) under OS network denial via private stdin/stdout, followed by deterministic dictionary spelling enforcement in [LocalCleanupDictionary.swift](../Sources/BabbelStreamCore/LocalCleanupDictionary.swift). Speech exits before cleanup starts; local mode bypasses Keychain reads and all cloud calls.

### 4. Local Persistence and Recovery Boundary
- **Stopped-audio ownership:** [StoppedAudioOwnership.swift](../Sources/BabbelStreamCore/StoppedAudioOwnership.swift) and [DictationRecovery.swift](../Sources/BabbelStreamCore/DictationRecovery.swift) write a user-only `.m4a.stopped.json` marker beside stopped audio until it is adopted into `Application Support/BabbelStream/Recovery` (excluded from backup where supported). Successful audio is deleted immediately; failed or canceled-after-stop audio remains locally until retried successfully or explicitly deleted.
- **Optional archive & dictionary:** [PersonalDictionary.swift](../Sources/BabbelStreamCore/PersonalDictionary.swift) stores explicit vocabulary hints as local JSON. [DictationArchive.swift](../Sources/BabbelStreamCore/DictationArchive.swift) is disabled by default; when enabled, it writes text-only daily JSONL files (never audio).

### 5. Packaging and Standalone Install Helper Boundary
- [scripts/prepare-downloaded-install.sh](../scripts/prepare-downloaded-install.sh) lives strictly outside the app runtime. It verifies a pinned GitHub Release DMG checksum, app signature, and CDHash (plus GitHub's latest-release redirect to refuse stale pins), requires exact interactive consent, and stages a shadow-mounted Finder installer with `com.apple.quarantine` removed only on that verified copy. Optional generic non-secret provider flags merge into preferences only while the app is closed, with backup/rollback and without touching Keychain.
