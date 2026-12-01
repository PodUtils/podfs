Workspace setup, CI, static compilation checks, release automation and QA for podfs.

# T-001: Bootstrap Rust workspace, static musl CI, podfs-todo, pod-manual, pod-lab, installer and publish.yml

**Source:** Repository skeleton (2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

podfs has only the repository skeleton and work record. It needs a Rust edition 2024 workspace matching `PodUtils/podcrates` (`v0.86.0`+), a `podfs-todo` member calling `pod_todo::main()`, `pod-manual` CLI wiring, static musl CI checks, `deny.toml`, `rustfmt.toml`, `rust-toolchain.toml`, `pod-lab` profile hooks, a POSIX `sh` installer scaffold, and `publish.yml` with `crates-io = false`.

## Premise

Checked `PodUtils/podcrates` at `v0.86.0` (`22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`). Foundation crates exist in `podcrates`. No code exists in `podfs` as of 2026-12-01.

## Approach

Create Cargo workspace manifests, `podfs` binary crate, `podfs-todo` member with `.cargo/config.toml` alias, lint/fmt/deny/toolchain configs, CI gate workflow, `publish.yml` (`crates-io = false`), and POSIX installer scaffold.

## Prove

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
```

# T-005: Run pod-lab constrained-host profiles, blind QA bundle pass, Sigstore signing and ghcr.io beta release

**Source:** Repository skeleton (2026-12-01)
**Category:** release
**Milestone:** M3
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Before releasing `podfs`, the static binary, generated manual (`podfs man --no-pager`) and POSIX installer must pass `pod-lab` profiles (unprivileged, no userns, no FUSE, small `/tmp`) and blind QA, then publish signed `SHA256SUMS` (`SHA256SUMS.sigstore.json`) and `ghcr.io/podutils/podfs`.

## Premise

Release discipline rulings (`docs/decisions.md`) require constrained-host proof and blind QA. Not yet run because M0-M2 are open (T-001).

## Approach

Wire `release.yml` with `pod-release` verification, Sigstore signing on tag, and `ghcr.io/podutils/podfs` publishing. Execute `pod-lab` lanes and blind QA.

## Prove

```sh
cargo test --workspace --all-features
cargo todo check
```
