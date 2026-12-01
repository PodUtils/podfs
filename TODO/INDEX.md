# Index

Each entry of the work record for podfs, one row each, sorted by id.
The entry is in the area file that its row links. It closes there, with
its Prove run and the result written.

`TODO/PROGRESS.md` has the only work order. `TODO/RULES.md` gives the
rules of the record. `TODO/issues.md` maps each GitHub issue to its
entries.

`cargo todo set` and `cargo todo counts` derive the counts from the rows.
`cargo todo check` makes sure that the counts, the rows and the entries
agree.

## Values

**Priority.**

- **P0**: correctness fails, data is lost, or the process stops.
- **P1**: core design, workspace bootstrap, release gate, or a rule requirement.
- **P2**: worth doing; nothing is wrong without it.
- **P3**: worth recording, so that nobody must find it again.

**Effort.** S is less than one day. M is some days. L is one week. There
is no XL: make two entries.

**Status.** `open`, `partial`, `blocked` or `done` (`TODO/RULES.md`).

**Milestone.** `M0` to `M3`, as in `TODO/ROADMAP.md`: M0 Bootstrap and design, M1 Rootfs/archive/OCI tools, M2 Sandbox mounts and CAS views, M3 QA and beta release.

**Category.** `defect`, `feature`, `measurement`, `release`, `chore`,
`research` or `docs`.

## Entries

**5 entries: 5 open, 0 partial, 0 blocked, 0 done.**

| Priority | open | partial | blocked | done | total |
| --- | --- | --- | --- | --- | --- |
| P0 | 0 | 0 | 0 | 0 | 0 |
| P1 | 5 | 0 | 0 | 0 | 5 |
| P2 | 0 | 0 | 0 | 0 | 0 |
| P3 | 0 | 0 | 0 | 0 | 0 |
| **All** | 5 | 0 | 0 | 0 | 5 |

| ID | Priority | Effort | Milestone | Category | Status | Item |
| --- | --- | --- | --- | --- | --- | --- |
| [T-001](bootstrap.md) | P1 | M | M0 | chore | open | Bootstrap Rust workspace, static musl CI, podfs-todo, pod-manual, pod-lab, installer and publish.yml |
| [T-002](design.md) | P1 | M | M0 | docs | open | Write architecture, capability fallback matrix and CLI specification for podfs |
| [T-003](design.md) | P1 | M | M1 | feature | open | Implement bounded rootfs, archive extraction and OCI layer tools |
| [T-004](design.md) | P1 | L | M2 | feature | open | Implement sandbox mount fallbacks and content-addressed views |
| [T-005](bootstrap.md) | P1 | M | M3 | release | open | Run pod-lab constrained-host profiles, blind QA bundle pass, Sigstore signing and ghcr.io beta release |
