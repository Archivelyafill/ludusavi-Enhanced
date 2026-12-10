## What

Closes #

## Type

- [ ] Trigger
- [ ] Store / dedup
- [ ] Sync target
- [ ] Encryption
- [ ] Restore
- [ ] Manifest
- [ ] UI / CLI / build

## Storage invariants

- [ ] Restore staged → verified → swapped
- [ ] Dedup keyed on content hash, not path
- [ ] Failed sync cannot roll back the local backup
- [ ] Scheduler action cancellable within 2 s

## Checks

- [ ] `cargo fmt --check && cargo clippy -- -D warnings && cargo test` pass
- [ ] Synthetic save-tree test added when store/restore touched
- [ ] Changelog entry under *Unreleased*
- [ ] Tried on a real library (state which games)
