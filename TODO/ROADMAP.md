# Roadmap

The milestones of the work record for podfs, in order. Open work is an
entry in `TODO/`: this page names entries by id under the milestone of
their row and has no open checkbox.

## M0: Bootstrap and design

Workspace, static musl CI, `podfs-todo`, `pod-manual`, `pod-lab`, POSIX installer scaffold, `publish.yml` (`crates-io = false`) and CLI/architecture spec (T-001, T-002).

## M1: Rootfs, archive and OCI tools

Unprivileged bounded extraction, inspection and OCI layer assembly over `pod-rootfs`, `pod-extract`, `pod-oci` and `pod-gzip` (T-003).

## M2: Sandbox mounts and CAS views

Capability-probed virtual mounts, overlay fallbacks and content-addressed transfer coordinated with `podcrates` (`pod-fuse`, `pod-cas`, `pod-view`) (T-004).

## M3: QA and beta release

`pod-lab` constrained-host verification, blind QA bundle pass, signed `SHA256SUMS` and `ghcr.io/podutils/podfs` beta release (T-005).
