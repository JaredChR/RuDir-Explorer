# Agent instructions

## Project and architecture

RuDir Explorer is a planned Windows/Linux file explorer and Rust learning project. No feature is implemented yet. Work in small, reviewable increments. Public documentation and commits use English; the application targets English and Spanish. These instructions do not depend on private planning or local skills.

Build a Cargo workspace with `rudir-core` shared by separate CLI and Iced GUI applications. Keep filesystem operations off the UI thread. Use bounded workers and queues, request IDs and cancellation to discard stale results. Preserve native paths (`PathBuf`/`OsString`); display strings are not filesystem identities. The CLI initially covers listing, metadata, sorting, traversal and then search.

## Safety and recovery

Initially guarantee ordinary files and directories on local and USB volumes only. Reject links or special attributes when correct preservation cannot be established. Never remove a source from a cross-volume move before the destination is verified and persisted to the extent supported by the platform. Stage copies in temporary files, verify before publication, record transitions before destructive actions, and reconcile after restart; SQLite transactions do not make filesystem changes atomic. Detect external changes before resuming or undoing; do not overwrite later work. Cancellation and recovery must be repeatable. Default backup retention is 7 days and 5 GiB; if insufficient, ask to increase the limit or cancel, preserving pending work. Test destructive behavior only in isolated temporary environments.

Use one active write operation initially and bounded independent reads. Investigate Windows, X11 and Wayland clipboard and bidirectional drag-and-drop early; 0.1 depends on demonstrated integration. Document filesystem and hardware durability limits rather than promising absolute crash safety.

## Dependencies and validation

Use stable Rust, edition 2024, Iced 0.14, Tokio, SQLite via rusqlite, BLAKE3 and Fluent as planned baselines, subject to compatibility and license review before adoption. Pin the toolchain and review dependency versions and licenses when creating the workspace; commit `Cargo.lock`. Avoid unnecessary dependencies. Keep native integration behind adapters.

Once a workspace exists run `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`, and `cargo build --workspace`. Add meaningful isolated tests for behavior and failure paths; report manual Windows 11 and Ubuntu 24.04 GNOME X11/Wayland evidence when relevant. Compilation alone does not prove native integration. Measure performance in release builds under comparable cold and warm cache conditions; do not claim unmeasured improvements.

## Git and done

Use short branches and small Conventional Commits in English. Review staged files before each local commit. Do not push or merge; those actions belong to the maintainer. Never add local planning, `.agents/`, skill lockfiles, credentials, logs, test data, backups or build artifacts. Preserve unrelated user changes. A task is done when acceptance criteria, relevant checks, platform limitations and user-visible documentation are addressed and results are reported. State unavailable checks explicitly.

## Starting and closing a change

**When you start**, read `docs/ESTADO.md` and review only what relates to the task and
what changed since the last reviewed commit (`git log <commit>..HEAD`). Do not
audit the whole project unless the owner asks or the documentation no longer matches
the code. If the file does not exist, create a short one with verified facts only.

**When you finish**, before calling the task closed:

1. Update `docs/ESTADO.md`, one page at most: architecture, version, risks, pending work
   and last reviewed commit. Record the `main` commit the change started from and the
   PR number, because the branch hash may disappear when merging.
2. If there was an important decision, write a short note in `docs/decisiones/` with the reason and what
   was discarded.
3. Explain in the PR, or in the commit if there is no PR, the cause, the solution and
   the tests you ran with their results. Link the issue if there is one.
4. Change this file only if the way to run, test or publish changed, or if you found a
   trap another agent should know about.
5. If you have the `jcr` MCP and the project has an entry there, update its next step
   and log. Mark a task as done only if the owner confirms it. If the MCP is not
   available, say so in the final summary.

`docs/` is ignored by Git here, so these files stay on the owner's computer. Never
force-add them. These rules do not authorize pushing, merging or publishing.

This repository is public: keep personal data, private paths, credentials and
unfixed security flaws out of these files. Report those flaws to the owner in
private.
