Architecture, rootfs/archive tools and sandbox filesystem operations for podfs.

# T-002: Write architecture, capability fallback matrix and CLI specification for podfs

**Source:** Repository skeleton (2026-12-01)
**Category:** docs
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Define the subcommand surface, safety invariants (symlink escape, hardlink bounds, inode/byte quotas, whiteout semantics), host capability ladder using `pod-hostprobe`, and crate boundaries with `PodUtils/podcrates`.

## Premise

`PodUtils/podcrates` `v0.86.0` ships `pod-rootfs`, `pod-extract`, `pod-oci`, `pod-gzip`, `pod-confine` and `pod-hostprobe`. `pod-fuse`, `pod-cas` and `pod-view` are reserved names for shared crates. No design doc exists in `podfs` as of 2026-12-01.

## Approach

Write docs/design.md specifying subcommands, exit codes, capability probes, fallback strategies when FUSE or user namespaces are absent, and COORD asks for any shared crate extensions needed from `podcrates`.

## Prove

```sh
cargo todo check
```

# T-003: Implement bounded rootfs, archive extraction and OCI layer tools

**Source:** Repository skeleton (2026-12-01)
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Provide unprivileged CLI commands to inspect, diff, verify and unpack archives and OCI image layers into sandbox directories while enforcing path normalization, whiteout handling and byte/file-count caps.

## Premise

Depends on T-001 and T-002. Underlying extraction and OCI primitives exist in `pod-rootfs`, `pod-extract`, `pod-oci` and `pod-gzip`.

## Approach

Wrap `podcrates` crates behind pluggable filesystem traits, enforce strict traversal and quota checks, and add table-driven adversarial archive tests (path escape, symlink chains, bomb limits, permission edge cases).

## Prove

```sh
cargo test --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

# T-004: Implement sandbox mount fallbacks and content-addressed views

**Source:** Repository skeleton (2026-12-01)
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

Restricted hosts often lack FUSE, overlayfs or user namespaces. podfs must probe host capabilities via `pod-hostprobe` and provide consistent sandbox views and content-addressed file sync across available tiers.

## Premise

Depends on T-003. Generic FUSE, CAS and virtual view logic belongs in `PodUtils/podcrates` (`pod-fuse`, `pod-cas`, `pod-view`) under the Shared code ruling (2026-11-17).

## Approach

Coordinate shared crate APIs with `podcrates` via COORD `(to podcrates)`, implement the tier selector over `pod-hostprobe`, and verify deterministic behavior across FUSE-enabled and fallback host modes.

## Prove

```sh
cargo test --workspace --all-features
```
