# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.26.x | ✅ |
| 0.25.x (upstream) | upstream tracker |

## Reporting

Private advisory (*Security → Advisories*). Include version, target type, Windows build, and whether encryption was enabled for the affected target.

In scope: key handling and DPAPI sealing, sync credential storage, path traversal in restore, store corruption, symlink handling.

## Targets

Ack 72 h · assessment 7 days · high-severity fix 14 days.

## Key material

* Keys are generated locally, sealed with DPAPI under the current user, and never uploaded.
* Rotation writes under a new key and is resumable; the previous key is not retained after completion.
* Export is explicit and produces a file the user must store themselves.

## Build provenance

* Tag linked in release notes; `cargo build --release` on a clean VM (Windows 11 23H2, Rust 1.79 pinned in `rust-toolchain.toml`).
* Release artefacts copied from that VM; no CI write access to releases.
* `SHA256SUMS.txt` and the SHA-256 sums in every release note.
