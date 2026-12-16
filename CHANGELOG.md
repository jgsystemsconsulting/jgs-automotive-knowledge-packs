<!--
Copyright (c) 2026 JG Systems Consulting Ltd.: MIT License (see LICENSE).
SPDX-License-Identifier: MIT
-->

# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.1]: 2026-12-16

### Fixed

- Companion site no longer requests four `fonts/*.woff2` files that were never shipped (8 console 404s). Dead `@font-face` rules removed from the brand-token block; text falls back to the system mono and sans stacks.

## [0.2.0]: 2026-12-16

### Added

- GitHub Pages companion site live at https://jgsystemsconsulting.github.io/jgs-automotive-knowledge-packs/ (source `main` /docs). Canonical, og, and Twitter metas now resolve.
- docs/assets/og-default.png (1200x630) so shared links render a preview image.

### Changed

- install.py TRUSTED_HOSTS style tidy (76020ce).
- .gitignore excludes superpowers pipeline artifacts (15c9d99).
- Copy install prompt button on the companion site index (652bfd7).
- Slug-checker documentation line (e11c522).

### Notes

- Includes v0.1.0 (initial public release): the nhtsa-vehicle knowledge pack, automotive-signpost and functional-safety-signpost, and the /auto orchestrator. No separate v0.1.0 GitHub Release is backfilled; the v0.1.0 tag stays the historical ref.

## [0.1.0]: 2026-09-24

### Added

- Initial public release: nhtsa-vehicle knowledge pack (3 NHTSA/CFR sources),
  automotive-signpost, functional-safety-signpost, and /auto orchestrator.
