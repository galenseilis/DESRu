# Contributing to DESRu

Thanks for taking the time to contribute.

## Development setup

Requires a recent stable Rust toolchain (install it with
[rustup](https://rustup.rs/)).

```bash
git clone https://github.com/galenseilis/DESRu.git
cd DESRu
cargo build
```

## Building the documentation

The Mermaid state diagram in the crate docs is generated at build time and is
behind the optional `docs` feature. Plain `cargo build` does not require it.

```bash
cargo doc --no-deps --features docs
```

## Before opening a pull request

```bash
cargo fmt --check
cargo test
```

- Keep a pull request to one logical change.
- Add or update tests for behaviour changes.
- Update the documentation when you change public behaviour.
- Describe the problem and the fix in the pull request body, and link the issue
  it closes.

## Reporting bugs

Use the bug report template and include a small reproducer, the crate version,
and your `rustc --version` output. Questions and design ideas are welcome in the
issue tracker.
