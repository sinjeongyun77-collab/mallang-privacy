# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This repository hosts the **privacy policy** for the Android app "DoFirst" (Korean name: 말랑/말랑이). It contains a single file, `index.md`, written in Korean. There is no application source code, build system, package manifest, or test suite here — the repo exists solely to publish this policy document (e.g. via GitHub Pages) at a stable URL that satisfies Google Play's privacy policy requirement.

## Working with this repo

- The only content file is `index.md`. Edits to the privacy policy should be made directly there.
- Whenever the substantive content of the policy changes, update the "최종 수정일" (last modified date) line near the top of the file to the current date.
- Keep the document in Korean, matching the existing tone and structure (numbered sections separated by `---` horizontal rules).
- The policy describes an on-device-only data model: the app collects no directly identifiable personal information; app usage stats, camera frames (for on-device ML Kit pose detection), blocking settings, and in-app currency are all processed/stored locally on the device only; the sole external transmission is the advertising ID (AAID) sent to Google AdMob for rewarded ads. If app behavior changes (e.g. a new permission, a new SDK, or any new server-side data collection), reflect that accurately in the relevant section rather than leaving the document out of sync with reality — this file is a legal/compliance document, not just documentation.
- There are no build, lint, or test commands for this repository.
