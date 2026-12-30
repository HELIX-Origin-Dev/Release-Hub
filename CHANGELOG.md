# Changelog

All notable changes to **HELIX Origin Releases** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Security policy rewritten** for the Release Hub (was copied Forge test-gate text): notes-only mirror posture, sync token hygiene, advisory reporting.

### Added

- **Renamed** from `releases` to `Release-Hub` (bare slug was redundant under the org).
- **Public release display + support hub:** this repository hosts mirrored GitHub releases for every HELIX Origin app (slug-prefixed tags, notes copied from the catalogue source on every release) and serves as the official support repository for user issues across all apps. Downloads remain in the App Catalogue; release cards are served by the catalogue SVG endpoint.
