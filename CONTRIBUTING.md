# Contributing

## Branching: GitHub Flow

This repository uses **[GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)**.

1. **`main` is the source of truth** — It should always be in a state you are willing to ship or tag from (build and tests passing).
2. **Branch from `main`** — Create a short-lived branch for a single piece of work (feature, fix, or small refactor).
3. **Pull request** — Open a PR when the change is ready for review (or earlier as a draft if you want feedback). Keep PRs focused when you can.
4. **Merge to `main`** — After review and green CI, merge the PR (squash, merge, or rebase—pick one convention the team agrees on and stay consistent).
5. **Delete the merged branch** — Keeps the remote tidy.

We do **not** use git-flow: there is no long-lived `develop` branch, and we do not require `release/*` or `hotfix/*` branches unless a future release model explicitly needs them.

## Branch names

Use whatever is clear for your change. Examples: `jeremybelt/jib-9-cli-skeleton`, `fix/readme-typo`, `feat/task-list-command`. Tying the name to a Linear issue ID is optional but helpful.

## Before you open a PR

GitHub Actions runs **`.github/workflows/ci.yml`** on every pull request (and on pushes) to the default branch when that branch is named **`main`** or **`master`**.

Run the same checks locally before opening a PR:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

Fix formatting with `cargo fmt` if the check fails.
