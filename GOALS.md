# BabbelStream goals

## Overall goal

BabbelStream is a native macOS menu-bar dictation helper for Slack and other focused text fields. A tap of the global shortcut starts hands-free recording and holding it provides push-to-talk, supporting German, English, and mixed technical speech with optional on-device or remote cleanup.

Everyday success means dictating a clean, usable draft directly into the app you are already writing in—quickly, predictably, and without ever losing a recording or sending a message before you review it.

These goals are the yardstick for every change to BabbelStream.

**Predictable, draft-only dictation**
- Recording, transcription, cleanup, and paste follow explicit, visible state with clear cancellation and recovery.
- BabbelStream never presses Enter or auto-sends a draft, and never pastes into a different app after focus changes.
- Failed or interrupted stopped recordings stay recoverable locally until retried successfully or explicitly deleted.

**Private and explicit by default**
- Audio, transcripts, drafts, clipboard contents, API keys, and private paths are never logged.
- API keys live only in macOS Keychain, and provider destinations (on-device vs. remote) are explicit before audio or text leaves the Mac.
- Successful audio is deleted immediately; transcripts and drafts are not persisted unless the user explicitly enables the local archive.

**A lean BabbelStream**
- Staying lean is a means, not the goal. It serves reliability and low upkeep.
- BabbelStream does only what a local macOS dictation helper must do. We streamline it again and again and remove rules, states, options, or abstractions that prevent no failure we have seen or can name.
- With each change we weigh feature value, implementation effort, total complexity, and what we trade away. We accept simpler configuration or manual steps when BabbelStream gets clearly simpler. Not at any cost: draft-only safety (never auto-sending), explicit privacy and credential boundaries, and reliable recovery of stopped recordings.
- Complexity is counted whole: code, native helpers, configuration, macOS permission quirks, operational upkeep, and recovery when a step fails.

## Non-goals

- Not a Slack app, bot, browser extension, Electron app, or cloud/subscription service.
- No Slack API integration, background sync, telemetry, analytics, or automatic background self-updater.
- Not a general-purpose transcript archive or team-managed enterprise platform.
