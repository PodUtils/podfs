# podfs

File system tools for restricted hosts and sandboxes. `podfs` provides static, unprivileged rootfs, archive, content-addressed sync and virtual mount utilities built on `PodUtils/podcrates`.

## Status

Skeleton: design and work record only (T-001, T-002). No binary or release exists as of 2026-12-01.

## Planned capabilities

* Inspect, verify and unpack tar/gzip/OCI layers and rootfs trees safely without root privileges, enforcing path-traversal, symlink and disk-quota bounds via `pod-rootfs`, `pod-extract`, `pod-oci` and `pod-gzip` (T-002, T-003).
* Probe host mount/namespace/FUSE capabilities via `pod-hostprobe` and select safe unprivileged overlay, bind or userspace fallbacks (T-004).
* Coordinate shared FUSE, CAS and virtual view crates (`pod-fuse`, `pod-cas`, `pod-view`) with `PodUtils/podcrates` via COORD issues (T-004).
* Ship one static musl binary, one generated manual (`podfs man --no-pager`), and one hermetic POSIX `sh` installer verified in `pod-lab` host classes (T-001, T-005).

## Relationship to PodUtils

* `PodUtils/podcrates`: provides `pod-core`, `pod-rootfs`, `pod-extract`, `pod-oci`, `pod-gzip`, `pod-enter`, `pod-confine`, `pod-hostprobe`, `pod-manual`, `pod-lab`, `pod-todo`, `pod-release` and `pod-testkit`; reserved future crates include `pod-fuse`, `pod-cas` and `pod-view`.
* `PodUtils/podvm`, `PodUtils/podswarm`, `PodUtils/podsnap`, `PodUtils/podrunner`: sibling tools sharing rootfs, archive and sandbox filesystem primitives.

## Documents

* [AGENTS.md](AGENTS.md) — Rules for every agent session.
* [docs/HANDOFF.md](docs/HANDOFF.md) — Fresh-session onboarding and current state.
* [docs/decisions.md](docs/decisions.md) — Owner rulings and project calls.
* [docs/hosted-sessions.md](docs/hosted-sessions.md) — Harness startup, watchers and worker roles.
* [docs/maintenance.md](docs/maintenance.md) — Issue triage, COORD protocol, workflow dispatch and release checklist.
* [TODO/PROGRESS.md](TODO/PROGRESS.md) — Work order, counts and questions for the owner.
* [TODO/ROADMAP.md](TODO/ROADMAP.md) — Milestones and exit criteria.
* [SECURITY.md](SECURITY.md) — Vulnerability reporting policy.

## License

`0BSD` ([LICENSE](LICENSE)).
