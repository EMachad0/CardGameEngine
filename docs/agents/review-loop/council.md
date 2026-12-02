# Review loop council

What the `review-loop` skill reviews this repo with. The lane briefs are in `lanes/`.

## Checks

`just check::all`. `.just/check.just`, `[workspace.lints]` in the root `Cargo.toml` and each
`clippy.toml` say what it covers.

## Lanes

| Lane | Brief | Role | Trigger |
|---|---|---|---|
| Behaviour | `lanes/behaviour.md` | probe | Rust code, a `Cargo.toml` or `Cargo.lock` |
| Spec | `lanes/spec.md` | reviewer | anything |
| Locality | `lanes/locality.md` | reviewer | a file under `crates/*/src/` |
| Names and placement | `lanes/names.md` | reviewer | a file under `crates/*/src/` |
| Tests | `lanes/tests.md` | reviewer | a test, a test helper or a bench |
| Text | `lanes/text.md` | reviewer | a comment, docstring, assertion message, TOML comment or Markdown file |

A reviewer may also run `cargo tree`. The Text lane runs on Opus 5.5 at low thinking.

## Spec

`docs/agents/issue-tracker.md` says where the tickets live. `docs/agents/domain.md` says where the
ADRs and the glossary live.

## Testing conventions

`docs/conventions/testing.md`.

## Pre-existing findings

File each one in `docs/issues/`, as `docs/agents/issue-tracker.md` says.

## Waits for the user

A fix that needs a design call about an interface, a schema, a stored format, a policy, a
dependency `docs/conventions/dependencies.md` leaves to the user, or code the course's `COURSE.md`
roles give the learner.

## Checked by you each round

When the range changes a `Cargo.toml`, check it against `docs/conventions/dependencies.md`.

## Pull request

Do what "Git rules" in `AGENTS.md` requires after a push.
