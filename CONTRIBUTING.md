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
