# Contributing to DAWgy Studio Open Source

Thanks for taking the time to contribute. We keep every repository in `dawgy-studio` lean, deterministic, and well-tested.

## Standards

- **Rust / WASM crates (`dawgy-nam-wasm`, `dawgy-dsp-core`):**
  - Keep audio-thread `process` loops `#![no_std]`, zero-allocation, and free of panics or NaN/Inf propagation.
  - Verify both native tests and WebAssembly release builds before opening a PR:
    ```bash
    cargo test
    cargo clippy --all-targets
    cargo build --target wasm32-unknown-unknown --release
    ```
- **MCP & TypeScript tooling (`dawgy-mcp`):**
  - Keep schemas, examples, and docs synchronized with live `https://mcp.daw.gy` behavior.
  - Run `npm test` before submitting.

## Pull Requests

1. Open an issue first for large architectural changes or ABI breaks.
2. Keep commits focused and include regression tests for bug fixes.
3. By contributing, you agree that your contributions are licensed under the repository's MIT License.
