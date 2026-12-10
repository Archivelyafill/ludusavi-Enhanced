# Contributing

The most useful PRs here are **manifest paths for undetected games** and **trigger edge cases**.

## Manifest entries

Open the *Game not detected* template, paste the save path pattern as it appears under `%USERPROFILE%`, and say whether it is Steam, GOG, Epic or standalone. Entries are forwarded upstream after a local test.

## Code

1. Branch from `main` (`feat/…`, `fix/…`).
2. `cargo fmt --check && cargo clippy -- -D warnings && cargo test` must pass.
3. One topic per PR, no formatting-only diffs.
4. Any change to the store or restore path needs a test with a synthetic save tree.

## Non-negotiables

* Restore is staged → verified → swapped. Never in-place overwrite.
* Dedup keys are content hashes; never trust a path alone.
* A failed sync must never block or roll back the local backup.
* Scheduler actions must be cancellable within 2 s.

## Commits

`store: …` · `trigger: …` · `sync: …` · `restore: …` · `manifest: …` · `ui: …`

## Licence

MIT.
