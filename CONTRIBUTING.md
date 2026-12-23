# Contributing

Thanks for helping. Bug reports, ideas and pull requests are all welcome.

## Before you start

For anything bigger than a small fix, open an issue first so the approach can be agreed before you
spend time on it. The [playground](https://includeamin.github.io/openapi-aggregator/) is a quick
way to reproduce a merge problem and share it as a link.

## Development

```sh
cargo test                                   # Rust tests
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all

bash action/test.sh                          # GitHub Action installer and runner scripts
```

The web playground lives in `web/`:

```sh
cd web
npm ci
npm run wasm     # build the WASM engine (needs wasm-pack and the wasm32-unknown-unknown target)
npm test         # unit tests
npm run e2e      # Playwright smoke test
```

The merge logic is in `crates/openapi-aggregator-core` and must keep building for
`wasm32-unknown-unknown` (CI checks this), so keep file and network access in the CLI crate.

## Commit and pull request titles

Titles follow [Conventional Commits](https://www.conventionalcommits.org/), because **releases are
automatic and the title decides the version**:

| Title | Release |
|-------|---------|
| `feat: ...` | minor |
| `fix: ...`, `docs: ...`, `ci: ...`, anything else | patch |
| `feat!: ...` or a `BREAKING CHANGE` footer | major |

Every merge to `main` publishes a release, except changes that only update dependencies. Use the
title as the changelog entry: describe the change, not the file you edited.

## Pull requests

- Add or update tests for behaviour changes.
- Update the README when you change the CLI, the config format or the Action's inputs.
- Keep the change focused; unrelated cleanups belong in their own pull request.
- CI must pass: formatting, clippy, tests, the wasm32 build and the Action self-tests.

## Reporting security issues

Not here; see [SECURITY.md](SECURITY.md).
