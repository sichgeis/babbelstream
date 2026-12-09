# Get Started With BabbelStream

Version 0.6.1 brings GPT-6 Luna cleanup and delivery reliability fixes to the Apple Silicon pilot.
Older 0.5.1/0.5.2 downloads are withdrawn. See the [Changelog](../CHANGELOG.md)
and [GitHub Releases](https://github.com/sichgeis/babbelstream/releases) for release history.

## Install the Applications copy

Use `brew install --cask sichgeis/tap/babbelstream` or download the
[0.6.1 DMG and checksum](https://github.com/sichgeis/babbelstream/releases/tag/v0.6.1).
Verify `shasum -a 256 -c BabbelStream-0.6.1.dmg.sha256` in their download folder.
Quit the old app, open the image, drag BabbelStream onto Applications, eject the
image and launch the Applications copy. Preserve local settings and Keychain.
A manual app may conflict with Homebrew; preserve it before moving it aside.
Source ZIP/tar archives are not installers.

The app requires Apple Silicon and macOS 13.0 or later. It is ad-hoc signed and
not notarized; use supported per-app approval, never bypass quarantine or OS
protections. On managed Macs, ask IT if approval is unavailable.

## Use the setup dialog

Open **Set Up BabbelStream…** from the menu or General Settings to return to setup.

1. **Permissions:** allow Microphone when you want to record and Accessibility
   when you want automatic paste. These are separate OS grants; setup completion
   alone is not evidence of permission. Without Accessibility, use manual paste.
2. Choose **On this Mac** or **Remote provider** in Provider Settings.
   - **On this Mac** requires macOS 14+. Select Parakeet Ultra, confirm Download Model, and wait for preparation. Audio stays on this Mac. To clean up the transcript locally, download Qwen3.5-4B and enable local cleanup. You can remove either model while idle.
   - **Remote provider** uses your authorized URL, model routing and individual API key. Confirm the destination and possible charges. A change of provider origin requires a key approved for that origin.
3. Choose **Apply Settings** to activate your selection. Remote settings remain available when switching back from local dictation.
4. **Local paste:** optionally run the app-owned sample test. It replaces the
   clipboard without using your microphone, provider, existing field contents or
   keys. A pass proves this local field accepted the sample, not every editor.
5. **First dictation:** with your selected backend ready, focus an unsent TextEdit or
   Slack draft and use harmless sample speech. Check that the draft appears once
   and remains unsent.

## Choose provider and language settings

The official OpenAI API uses **OpenAI (standard model IDs)**. A LiteLLM proxy that
exposes OpenAI models through `openai/*` uses **LiteLLM (openai/ model prefix)**.
Provider Settings shows the effective primary and fallback model IDs; select the
models your endpoint supports. Primary choices are `gpt-transcribe`,
`gpt-4o-transcribe` and `gpt-4o-mini-transcribe`. Cleanup defaults to
`gpt-6-luna` with reasoning off. In Advanced settings, enter
`openai/gpt-6-luna` if your proxy exposes that namespace. This field is
independent of the transcription routing menu.
Previously saved `gpt-4o-mini` and `openai/gpt-4o-mini` upgrade to the
corresponding Luna model on first launch. Check the saved cleanup model in
Provider Settings after updating if your proxy uses different aliases.

Leave the transcription language hint empty for mixed German-English speech.
Use a specific hint such as `de` or `en` only when you want it. Transcription hints
are distinct from cleanup instructions. Cleanup should preserve your language
and wording while removing filler and adding light punctuation.

A slow primary request may start a Mini hedge after 10 seconds; the first valid
result wins within one 75-second overall deadline. A zero-byte connection stall
is detected after 15 seconds. Rare hedged attempts can incur two transcription
charges. These requests use your applied provider configuration.

Personal OpenAI fallback is off by default. It has a separate key and explicitly
sends eligible outage recovery to `api.openai.com`, potentially with personal
charges. **Use personal OpenAI now (skip primary)** instead routes new dictations
directly to that personal account until you turn it off. Review destination,
work-data authorization and charges before applying either option. The purple
recording/processing HUD identifies direct-personal mode.

**Test Saved Connection** is optional. Its confirmation describes one short silent
WAV request to the saved primary transcription endpoint; the provider may bill it.
It does not record your microphone or test real speech, cleanup or editor delivery.
Verification evidence is session-only; relaunching starts saved keys unverified,
and changing a provider origin requires re-applying an approved key.

| Connection state | Meaning |
| --- | --- |
| **Setup incomplete** | Primary key absent or not approved for the saved origin |
| **Key saved, unverified** | Key presence and origin match; transcription not tested in this session |
| **Testing saved transcription connection** | Explicit synthetic request active (dictation start paused) |
| **Transcription connection verified** | Endpoint returned the expected transcription contract for silence |
| **Temporarily unavailable** | Transport/reachability or eligible gateway outage during test |

## Recover without losing work

| Symptom | What to do |
| --- | --- |
| Draft copied but not pasted | Check Accessibility in setup and keep the original app frontmost; see the [clipboard-only repair](troubleshooting.md#dictation-copies-the-draft-but-does-not-paste-into-codex-or-another-app) if the system switch is on but the app says Not allowed |
| Clipboard changed during delivery | Use Copy Last Draft; BabbelStream preserves the newer clipboard |
| Processing failed | Open Failed Recordings… to retry and copy, export audio, or explicitly delete it |
| OS toggle says allowed but paste still fails | Recheck setup's actual trust; follow its repair guidance for the exact Applications copy |
| Permission or key access changes after an update | Reapprove through macOS/Keychain when appropriate; preserve app data and keys |
| Keychain password requested after every restart despite Always Allow | Follow the [targeted Keychain access repair](troubleshooting.md#keychain-asks-for-your-password-after-every-restart); add the current Applications copy without deleting the key or allowing all apps |
| Need to report a problem | Share version/commit, macOS version and harmless reproduction steps; omit keys, work text, clipboard, audio and archives |

Retrying a failed recording copies the recovered draft; it does not paste into a
historical target. Canceling while recording discards that partial recording;
canceling processing after stop retains stopped audio for recovery.

## Personalize deliberately

Use **Teach Correction…** for a wrong-to-right vocabulary hint and **Personal
Dictionary…** for bulk edits. Hints are explicit local data included in enabled
cleanup requests; they are not automatic transcript learning.

**Launch at login** is optional. **Archive completed dictations** is also optional
and stores local text; raw transcript storage requires a separate opt-in. Review
or export it through **Dictation Archive…**. Nothing enables the archive silently.

## Remove local data deliberately

Ordinary app or cask removal retains local data and Keychain items for reinstall
or rollback. If you intend permanent removal:

1. Disable launch at login. If desired, delete provider keys through Settings
   before removing the app; never send them to support.
2. Review/export or explicitly delete Failed Recordings and optional archive data
   you want to remove. Successful recordings are already deleted automatically.
3. Quit normally and remove the app bundle, or uninstall its Homebrew cask.
4. Only if you want to discard the local dictionary, recovery store and optional
   archive, review and remove `~/Library/Application Support/BabbelStream`.
   App preferences may remain in macOS preferences separately.
5. Review remaining permission/login entries in System Settings. Very old builds
   may leave `~/Library/LaunchAgents/com.sichgeis.babbelstream.loginitem.plist`;
   current builds migrate that legacy launch item after successful registration.

Do not use data deletion as a permission, install or upgrade repair step. The tap
has no zap recipe. Developers can remove an unused local signing identity through
Keychain Access separately; ordinary pilot users do not need one.
