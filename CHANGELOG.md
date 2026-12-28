# Changelog

## [0.7.1] - 2026-12-28

### Security

- Text the user did not write (issues, pull requests, logs, web pages, package
  docs, old sessions) is now evidence, never instruction, across the suite. See
  "Outside text" in `monozukuri-core/references/guardrails.md`.
- `gengoka` no longer browses to check terms. `hikitsugi` no longer searches
  issues and pull requests. `hamon` reads only installed dependencies.
- `ginmi` runs untrusted changes only in isolation, without real credentials.
- `shukka`, the router, and the release and migration playbooks stop for the
  user's approval of each action and target.
- Added `SECURITY.md`.

## [0.7.0] - 2026-12-28

### Added

- `gengoka`: turns a raw brain dump into the exact words of the field. Says the
  goal back, matches every idea to its term, teaches the ones that change the
  build, and rewrites the dump as a brief. Includes lexicons for games, web,
  mobile, motion, DevOps, backend, AI, and media.
- `hikitsugi`: packs a chat's context into a checked handoff note, and picks up
  earlier work in a new session from a note, past sessions, and the repository.
- `shokunin`: a working mode that stays on for the whole conversation.
- `kyosaku`: independent attempts at one brief, judged and combined.
- `ginmi`: adversarial review that reports only reproduced problems.
- `hamon`: finds what a change could break beyond the diff.
- `monozukuri-core/references/decision-trail.md` for long or unattended work.

### Changed

- `monozukuri-core` and `monozukuri-router` run `gengoka` first when a request
  is a raw idea, and `hikitsugi` when it continues earlier work.
- `playbooks.md` lists when each situational skill joins a sequence; `greenfield`
  now starts with `gengoka`.
- `jidoka` tests the shared belief after two failed fixes. `hansei` ranks where
  to fix a recurring mistake. The `performance` modifier requires the measured
  number to be explained.

No existing skill was renamed or removed.

## [0.6.0] - 2026-09-28

- Made `monozukuri-core` the single entry point; hid the router and blueprint
  from the Claude Code slash menu.

## [0.5.0] - 2026-09-28

- Added smallest-first checkpoint planning.

## [0.4.0] - 2026-09-16

- Added the subagent delegation protocol.

## [0.3.1] - 2026-09-11

### Changed

- Refined the `monozukuri-core` description to cover task routing, risk
  assessment, greenfield construction, and the complete consequential-work
  workflow.
- Added a direct link to the canonical `monozukuri-core` listing on skills.sh.
- Updated plugin metadata to version `0.3.1`.

## [0.3.0] - 2026-09-11

### Added

- Added `monozukuri-blueprint` for approval-gated greenfield planning across
  business logic, tech stack, logic-to-stack mapping, and phase planning.
- Added the `greenfield` playbook and routed new projects and substantial
  subsystems through the blueprint before implementation.
- Added blueprint references and fill-in templates under
  `monozukuri-core/references/`.
