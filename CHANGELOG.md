# Changelog

All notable changes to Joe's PF2e Stuff are documented here. Versioning is date-based (`YYYY.MM.DD`).

## 2027.01.01

### Removed

- **Cleanup** - removed TimerAlarm.js as it is unused. The timer and script moved to [Joe's Foundry Stuff](https://github.com/thejoester/joes-foundry-stuff).

## 2026.12.02

### Fixed

- **Hero Points** - awarding Hero Points no longer gives points or Hero Action cards to minions such as animal companions in the Party.

## 2026.11.05

### Fixed

- **Recall Knowledge** now detects secret Recall Knowledge checks rolled through PF2e HUD for a single skill, so the GM outcome prompt appears for those rolls like it already did for the other roll methods.

## 2026.10.21

### Changed

- **README** Updated README to include details on Nimble Dodge feature.

## 2026.10.07

### Added

- **Hero Points** - new "Draw Hero Cards when awarding Hero Points" setting. When on, awarding Hero Points also draws Hero Actions (cards) via PF2e Toolbelt; turn it off to award Hero Points without drawing cards. The setting only appears when PF2e Toolbelt is active.

## 2026.10.01

### Changed

- **Error Logger** has moved to Joe's Foundry Stuff so it works in any system, not just PF2e. If you want player error logging, enable it there.
- **Hero Points** - awarding Hero Points now shows a random image pulled from a configurable folder (the new Hero Point Image Folder setting) instead of a fixed built-in list. The image only appears when "Send Image when adding Hero Points" is on, and only when awarding (the old auto-popup on hero point chat messages was removed).

### Removed

- The bundled compendiums (Actors, Items, Journals, Adventures) have been removed. This module is now scripts and quality-of-life features only.

## 2026.08.20

### Changed
- **Nimble Dodge: Prompt me** — the per-player opt-out is now a dropdown (Enabled / Disabled) instead of a "Disable prompt" checkbox, so it's clear which state asks you and which doesn't. It's also now a per-user setting (was per-browser), so the choice follows a player across devices. Players who had the old checkbox enabled stay opted out.

## 2026.08.13

### Added
- **Nimble Dodge: Disable prompt** Added a client-side setting (default off): lets a player opt out of ever being prompted for Nimble Dodge; their attacks resolve without asking.
- **pf2e-reaction integration** (`nimble-dodge.js`): when the `pf2e-reaction` module is active, the prompt is skipped for a target that has no reaction left this round. Reads the target combatant's reaction flags and fails open (still prompts) if the module is inactive or its flags can't be read.

## 2026.08.09

### Added
- **Nimble Dodge prompt** (`nimble-dodge.js`): before an attack roll resolves, prompts an eligible target's owner (or the GM) to spend the Nimble Dodge reaction for a +2 circumstance bonus to AC against that attack. Checks feat ownership, in-combat, not encumbered, and once-per-round use; applies the boosted AC to the in-flight roll and reverts the toggle afterward. Requires libWrapper.
  - **Nimble Dodge Prompt** setting (world, default on) to enable/disable the feature live.
  - **Nimble Dodge: GM Only** setting (world, default off): when enabled, only the GM is prompted, never the target's owner.
- `lib-wrapper` declared as a required module relationship in `module.json`.

## 2026.07.24

### Fixed
- **Timer Alarm** — end-of-timer sound now uses `foundry.audio.AudioHelper.play` instead of the removed bare `AudioHelper` global, fixing `AudioHelper is not defined` on v13+.

## 2026.07.18

### Added
- **Hide Effects Panel** setting (per-client, default on) — toggles the effects-panel override CSS live, no reload needed. Controls both the icon-hiding and the panel repositioning.

## 2026.07.17

### Added
- GitHub release pipeline (source-controlled compendium packs compiled in CI).
- Started with release date versioning theme
- `README.md`.

### Removed
- Non-functional Audio Auto Mix feature.
