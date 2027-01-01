# CI audit — multiversx-wine-dapp

Last detected failure: build: delimiter=EOF

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (Rust)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
cargo run
```
