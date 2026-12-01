# Handoff

Fresh-session onboarding for `PodUtils/podfs` (as of 2026-12-01).

## Current state

Repository skeleton is in place (rules, watcher startup pinned to `PodUtils/podcrates` `v0.86.0`, issue sync workflow, documentation and work record). No Rust workspace or source code exists as of 2026-12-01 (T-001).

## Open GitHub issues

No GitHub issues are open as of 2026-12-01 (`TODO/issues.md`,
`TODO/github.txt`).

## First steps

1. Start the session and watchers per `docs/hosted-sessions.md`:

   ```sh
   sh scripts/session-start.sh
   . ./scripts/cloud-env.sh
   ```

   On Gemini / Antigravity Cloud, run
   `sh scripts/session-start.sh --no-watchers` and start two daemon tasks:
   `sh scripts/session-start.sh --run-watcher watch` and
   `sh scripts/session-start.sh --run-watcher runs`.
2. Read `AGENTS.md`, `TODO/PROGRESS.md` and `docs/decisions.md`.
3. Check `.work/watch.log` and `.work/runs.log` for incoming COORD
   messages or new issues.
4. Start with `T-001` (workspace bootstrap) and `T-002` (filesystem tool architecture and CLI specification) in `TODO/PROGRESS.md`.

## Relevant upstream crates (`PodUtils/podcrates` `v0.86.0`+)

* Available in `podcrates` `v0.86.0`: `pod-core`, `pod-rootfs`, `pod-extract`, `pod-oci`, `pod-gzip`, `pod-enter`, `pod-confine`, `pod-hostprobe`, `pod-manual`, `pod-lab`, `pod-todo`, `pod-release`, `pod-testkit`.
* Reserved in `podcrates` (coordinate via COORD `(to podcrates)` before implementing): `pod-fuse`, `pod-cas`, `pod-view`.

## Blockers and open questions

None. All M0 entries (`T-001`, `T-002`) are open and ready to start.
