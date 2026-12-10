# Changelog

All notable changes to **ludusavi — Enhanced**.
Format: Keep a Changelog · SemVer. Fork history starts at 0.26.0.

## [Unreleased]

### Added

### Changed

### Fixed

## [0.26.1] — 2026-12-07

### Added
- SFTP sync target (LAN-friendly, key auth or password).
- `--key rotate` re-encrypts existing slots under a fresh key, resumable.
- VSS fallback for open files in the scheduler path.

### Fixed
- Debounce could fold two different games into one backup when both quicksaved within 30 s.
- Store cap warning fired at 90 % of *free* space instead of store size.

### Changed
- Installer signed; nightly trigger now skips below 40 % battery by default.

## [Unreleased]

### Added

### Changed

### Fixed

## [0.26.0] — 2026-11-28

### Added
- Automatic triggers: game exit, quicksave watch, hourly idle, night, pre-mod-change hook.
- Encrypted targets (AES-256, DPAPI-sealed key) with per-target enable.
- Block-level dedup store with reflink support on NTFS.
- Sync targets: WebDAV, S3-compatible.
- Restore diff preview, hash verification, automatic rollback slot.
- Pinnable slots, numbered in the UI.
- Portable build with local key vault.
- CLI: `--sync status`, `--tag`, `--preview`.

### Changed
- History view replaces the old flat backup list.
- Rotation default 30 days, pins exempt.

### Fixed
- Restore could leave a partial file if the target folder was read-only.
- Tray menu duplicated itself after display sleep/wake.

## Upstream baseline (inherited)

* 0.25.0 — 2026-08-30 — manifest sync protocol v2.
* 0.24.1 — 2026-05-11 — custom game path fixes.
