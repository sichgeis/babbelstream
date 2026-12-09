# Working on BabbelStream

BabbelStream is a native macOS menu-bar dictation helper (Swift, SwiftUI, AppKit, plus optional pinned FluidAudio and llama.cpp local helpers) for dictating into Slack and other focused text fields.

## Start a task

Read [README.md](README.md) for orientation and [GOALS.md](GOALS.md) for what BabbelStream is for and how we weigh simplicity. Also read [docs/architecture.md](docs/architecture.md) for system boundaries, [docs/decisions.md](docs/decisions.md) for explicit guardrails, and [docs/operations.md](docs/operations.md) for packaging and releases. Use the GitHub issue, source code, and checks to establish intended behavior. Check `git status --short --branch` and preserve unrelated changes.

## Code, tests, and documentation

Most code changes do not need a documentation change; the source code and `BabbelStreamChecks` are the source of truth.

- **Goals:** [GOALS.md](GOALS.md) is the yardstick for changes and trade-offs. Change it only with the maintainer's explicit approval of the exact text.
- **Behavior changes:** Express intended behavior in code and focused `BabbelStreamChecks` cases. Prefer native macOS APIs (`AVFoundation`, `URLSession`, Security/Keychain, Accessibility) over new dependencies. Keep dictation coordination on the main actor with small, testable policies.
- **Optional docs (keep concise; never add empty placeholders):**
  - [docs/decisions.md](docs/decisions.md): Update only when the maintainer explicitly settles a non-obvious architectural or product guardrail where someone reading the code and tests could otherwise guess wrong, re-litigate the choice, or try to "fix" an intentional constraint (2–4 lines, current state only; link to enforcing source files and relevant issue/PR; rewrite or remove in place — never append).
  - [docs/architecture.md](docs/architecture.md): Update only when real system or security boundaries change.
  - [docs/operations.md](docs/operations.md): Update only when local development, packaging, signing, release, Homebrew, or manual-helper procedures change.
- **User guides:** Keep [README.md](README.md), [docs/getting-started.md](docs/getting-started.md), [docs/troubleshooting.md](docs/troubleshooting.md), and [CHANGELOG.md](CHANGELOG.md) accurate when user-facing install, setup, or recovery steps change.
- **No process ballast in Git:** Do not commit per-feature prose specs, `FEATURES.md`, field/method enumerations, narrated control flow, implementation plans, research notes, or run logs. GitHub issues and pull requests carry plans, progress, decisions, and sanitized evidence.
- **Inline comments:** Default to no comment. Write 1–4 lines only for a constraint, external quirk, or invariant the code cannot show.

## Issues, PRs, and releases

- **Issues:** Use GitHub issues for parked ideas, bugs, multi-step work, or open decisions. Small, clear one-shot changes do not need an issue. Close linked issues via `Closes #N`. Never reference Jira keys in this public repository.
- **Branches and PRs:** Work on a branch and open a pull request against `main` with a short summary of what changed, why, and what was verified (or skipped). Squash-merge keeps `main` linear.
- **End-to-end delivery:** This is a personal project; the maintainer does not normally review routine PRs line by line. When asked to deliver a change end-to-end, run an independent agent review (another model or a fresh pass), fix real findings, verify all local checks pass, and squash-merge to `main`. Stop at the PR when the maintainer asks for a PR only, holds a change back, or when a missing decision, breaking migration, or manual host step needs input.
- **Releases (explicit release-cut):** Changes merge to `main`, but building, installing `/Applications/BabbelStream.app`, tagging `v<VERSION>`, publishing GitHub Releases, updating `sichgeis/homebrew-tap`, or refreshing manual-helper pins wait for an explicit release-cut and human smoke-test approval. Do not rebuild or restart the running local app automatically after merge. Follow [docs/operations.md](docs/operations.md) for release cuts.

## Verify

Run `task check` before opening a pull request. This Command Line Tools environment does not expose runnable XCTest or Swift Testing through SwiftPM, so `BabbelStreamChecks` is the executable behavior suite. Never claim an unrun or unavailable check passed; note manual-only macOS checks (hotkey, microphone, Accessibility, real editor paste, signing) honestly.

Before every push, run:

```sh
python3 scripts/check-public-hygiene.py --history
```

Before every release, also scan the optimized executable with `--binary <executable>` (see [docs/operations.md](docs/operations.md)).

## Privacy, secrets, and public hygiene

- **Public repository:** This repository and `sichgeis/homebrew-tap` are public. Never include employer/customer names, internal hostnames, proxy URLs, internal service/repo names, ticket keys, Slack workspaces/channels, or personal/colleague names. Use `example.com` / `example.invalid` and neutral role wording ("the maintainer", "a pilot user").
- **Git identity:** Commits and annotated tags must use `sichgeis <25384988+sichgeis@users.noreply.github.com>`. Verify `git config user.name` and `git config user.email` before committing; stop if they differ.
- **Runtime privacy:** Never log transcript text, draft text, audio, clipboard content, provider bodies, API keys, or private file paths. Store API keys only in Keychain, never in files or `UserDefaults`. Use synthetic fixtures and fakes for automated checks — never real credentials, Keychain secrets, microphone input, or user archives without explicit authorization.
- **Stop and ask** before introducing telemetry, analytics, cloud sync, new external providers, new macOS permissions, or new data retention.
