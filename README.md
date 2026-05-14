# Mainframe CLI Task Tracker

## Running the application

To run the project:

```bash
cargo run
```

## Build and test

To test the project run:

```bash
cargo test
```

To build the project run:

```bash
cargo build
```

## Style and formatting

**Formatting** uses [rustfmt](https://github.com/rust-lang/rustfmt) (included with the Rust toolchain). Apply the standard layout to all crates in the workspace:

```bash
cargo fmt
```

Check formatting without changing files (for example in CI):

```bash
cargo fmt --all -- --check
```

Optional project-wide rules go in `rustfmt.toml` or `.rustfmt.toml` in the repo root. If that file is absent, defaults and the `edition` in `Cargo.toml` apply.

**Linting** uses [Clippy](https://github.com/rust-lang/rust-clippy). Install the component once per toolchain:

```bash
rustup component add clippy
```

Run lints on all targets and features:

```bash
cargo clippy --all-targets --all-features
```

Treat warnings as errors (strict CI):

```bash
cargo clippy --all-targets --all-features -- -D warnings
```

In **Cursor / VS Code**, use the [rust-analyzer](https://rust-analyzer.github.io/) extension for format-on-save and inline diagnostics; you can set the check command to Clippy in user or workspace settings if you want editor feedback to match `cargo clippy`.

## Contributing

Branching follows **[GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)** (`main` + short-lived branches and pull requests). Conventions and a pre-PR checklist are in [CONTRIBUTING.md](CONTRIBUTING.md). Pull requests against `main` or `master` run **GitHub Actions** (format, Clippy, tests); see `.github/workflows/ci.yml`.
