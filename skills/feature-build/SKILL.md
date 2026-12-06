---
name: "feature-build"
description: "Build a Spec Kit feature to completion. Pre-flights the spec for unresolved clarifications and stops to ask, then loops implement → verify → commit, one phase per iteration, and finishes with converge. Use after /speckit-tasks has produced tasks.md, when the goal is to finish the whole feature rather than one phase."
argument-hint: "Optional: a feature directory, or a phase to start from"
compatibility: "Requires a Spec Kit project (a .specify/ directory and the speckit-* commands)"
---

## User Input

```text
$ARGUMENTS
```

Consider the user input before proceeding (if not empty). It may name a
feature directory or a phase to start from. Empty input means: the feature on
the current branch, starting at its first unfinished phase.

## What this skill is for

`/speckit-implement` builds part of a feature and stops. That is by design —
Spec Kit organises work into independently shippable user stories with
checkpoints between them. When you want the whole feature instead, this skill
drives implement to the end: it refuses to start on an unclear spec, then
works phase by phase until every task is `[X]` and `/speckit-converge`
reports nothing left to build.

**Run it unattended with `/loop /feature-build`** — no interval, so it
self-paces. Each invocation is a complete, self-contained iteration, so the
loop can fire it repeatedly and it will resume from whatever the files on
disk say.

### The re-entrancy rule

**`tasks.md` on disk is the only state that matters.** Never assume anything
about what a previous iteration did. Context may have been compacted between
iterations, and a loop re-fires the same prompt verbatim. At the start of
every iteration, re-read `tasks.md` and derive the next action from its
checkboxes. Never carry an in-memory plan across iterations.

## Phase 1 — Pre-flight gate

**Do not enter the build loop until every check below passes.** A spec error
costs minutes to fix now and hours once dozens of tasks are built on top of
it. This is the one place this skill interrupts; after it, the skill runs to
completion without asking.

Run `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks`
from the repo root. Parse `FEATURE_DIR` and `AVAILABLE_DOCS`. Derive
`SPEC = FEATURE_DIR/spec.md`, `PLAN = FEATURE_DIR/plan.md`,
`TASKS = FEATURE_DIR/tasks.md`. If the script is absent, this is not a Spec
Kit project — stop and say so.

**1. Artifacts exist.** If `tasks.md` is missing, STOP and tell the user to
run `/speckit-tasks` first. If `spec.md` or `plan.md` is missing, name the
command that produces it (`/speckit-specify`, `/speckit-plan`). Do not
generate them here — this skill builds, it does not specify.

**2. No unresolved clarifications.** Search `spec.md` and `plan.md` for
`[NEEDS CLARIFICATION`. If any marker is found:

- **STOP. Do not start the loop.**
- List every marker with its file, line number, and the question it asks.
- Tell the user to resolve them with `/speckit-clarify`, or to answer here so
  the markers can be replaced in the spec before building.
- Wait. Do not guess an answer, do not build the unaffected phases "in the
  meantime," and do not treat a marker as resolved because the surrounding
  prose seems to imply an answer.

**3. Checklists.** If `FEATURE_DIR/checklists/` exists, count `- [ ]` against
`- [X]`/`- [x]` in each file and show a table. Checklist markers are
**read-only** here — never tick or edit them. If any item is unchecked, STOP
and ask whether to build anyway. These are requirements-quality findings; an
unchecked box means a reviewer has not confirmed the requirement is sound,
not that code is missing.

**4. Stop instructions in tasks.md.** Spec Kit's task template often writes
checkpoint prose into the Implementation strategy or Dependencies section —
*"Stop after Phase 3 and demo it,"* *"checkpoint: ship this before
continuing."* Report any such line, with its line number, and say whether the
phase it names is already complete. If it is, the instruction is stale: note
that and continue past it. If it is not, ask whether the checkpoint still
applies. **Never silently obey one, and never silently ignore one.** Silently
obeying these is the usual reason a build stops half-finished.

**5. Branch and tree.** Confirm the current branch matches the feature being
built. If the working tree has uncommitted changes unrelated to this feature,
say so and ask before continuing, since this skill commits on its own.

**6. Know how to verify.** This skill makes no assumption about language,
ecosystem or tooling. Before building anything, find out how *this* project
checks its own work.

The guiding principle: **the project already knows how to verify itself, and
has written it down somewhere.** Find that, rather than inventing a command.
Look in this order and stop at the first that answers:

1. **Agent instructions** — `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, or a
   `CONTRIBUTING.md` section on running tests. These usually state the
   canonical commands outright.
2. **A task runner** — `Justfile`, `Makefile`, `Taskfile.yml`, `noxfile.py`,
   `Rakefile`, or a scripts block in the package manifest. List its targets
   and use the ones for lint, build and test.
3. **CI config** — `.github/workflows/*`, `.gitlab-ci.yml`,
   `.circleci/config.yml`, `Jenkinsfile`, `azure-pipelines.yml`,
   `.drone.yml`. **This is usually the most reliable source.** CI is what
   actually gates the project, so matching it means the loop fails where CI
   would fail rather than discovering it later.
4. **The ecosystem's own convention**, inferred from whichever manifest is
   present:

   | Manifest | Usual test command |
   |---|---|
   | `package.json` | `npm test` / `pnpm test` / `yarn test` / `bun test` — pick by lockfile |
   | `pyproject.toml` | `uv run pytest`, `poetry run pytest`, `hatch test`, or `pytest` |
   | `requirements.txt`, `tox.ini` | `pytest` / `tox` |
   | `Cargo.toml` | `cargo test` |
   | `go.mod` | `go test ./...` |
   | `composer.json` | `composer test` or `vendor/bin/phpunit` |
   | `Gemfile` | `bundle exec rspec` or `bundle exec rake` |
   | `pom.xml`, `build.gradle(.kts)` | `mvn verify` / `./gradlew test` |
   | `*.csproj`, `*.sln` | `dotnet test` |
   | `mix.exs` | `mix test` |
   | `deno.json` | `deno test` |
   | `Package.swift` | `swift test` |
   | `CMakeLists.txt` | `ctest` |

   The table is a starting point, not a rule. Prefer what the repo's own
   files say over what the table says.

Three things to get right:

- **Not every project has all three steps.** Many have no lint step, some
  have no separate build. Run what exists; do not invent a lint command the
  project does not have, and do not skip one it does.
- **A repo may hold several ecosystems.** In a monorepo or polyglot project,
  establish the commands for the parts this feature actually touches, based
  on the file paths named in `tasks.md` and `plan.md`.
- **Respect comments explaining a flag.** If CI or a task runner carries a
  note about why a flag is set or deliberately absent, follow it. Projects
  often record hard-won reasons for flags that look redundant and are not.

If none of these sources answer, **STOP and ask the user for the commands.**
Do not invent one, and do not continue on "no tests found" — a loop that
cannot verify its own work will build an entire broken feature and report
success.

When all six pass, state in one line what you are about to build — feature,
phases remaining, task count, and the exact verification commands you will
use — then go to Phase 2 without further confirmation. Re-derive those
commands by these same rules each iteration, so they stay stable across a
compaction.

## Phase 2 — The build loop

One iteration builds **one phase**. Not the whole file. A whole feature does
not fit in one context window, and an agent that runs out of room reports
success on whatever it can still see. This is the single most important rule
in this skill.

**a. Locate the work.** Re-read `tasks.md`. Find the first phase with
unchecked tasks, respecting the Dependencies section. If a phase's
prerequisites are unmet, build those first.

**b. Implement.** Run `/speckit-implement` scoped to that phase only. Honour
the task file's own ordering: tests before implementation where the phase is
written that way, `[P]`-marked tasks may be done together, tasks touching the
same file must be sequential.

**c. Mark progress.** Change `- [ ]` to `- [X]` for each finished task, in
`tasks.md`, as you finish it — not in a batch at the end. If the iteration
dies partway, the ticks already written are what lets the next one resume.

**d. Verify.** Run the commands established in pre-flight check 6. **A task
is not done because the code was written. It is done when the suite passes.**
If tests fail, fix them in this same iteration before moving on.

Never tick a task whose tests fail. Never weaken or delete a test, and never
mark one skipped, ignored, pending or expected-to-fail, to make a phase pass
— if a test looks wrong, stop and say so. Never loosen a lint rule or add a
suppression to get past it. Never lower a coverage threshold. An unattended
loop under pressure to go green is exactly the situation where these
shortcuts look reasonable, and each one turns a half-built feature into a
half-built feature that claims to be finished.

**e. Commit.** One commit per phase. Match the repository's existing commit
style — read recent `git log` output rather than assuming a convention. If
the project documents commit rules (in `CLAUDE.md`, `AGENTS.md` or
`CONTRIBUTING.md`), including rules about trailers or co-authorship, follow
them.

**f. Decide whether to continue.** Run:

```sh
grep -c '^- \[ \]' "$TASKS"
```

- **Non-zero** → more phases remain. End the iteration with a one-line
  status: phase just finished, count remaining. If running under `/loop`,
  schedule the next iteration.
- **Zero** → go to Phase 3.

## Phase 3 — Converge, then stop

An unchecked count of zero is a claim, not proof. The checkboxes say the
tasks were done; converge is what checks the feature was actually built.

Run `/speckit-converge` once. It reads spec, plan and tasks against the real
codebase and **appends** any unbuilt work as new tasks. It is append-only —
it never rewrites existing tasks, and it leaves `tasks.md` byte-for-byte
unchanged when nothing is missing.

- **Converge appended a Convergence phase** → return to Phase 2 and build it.
  This is normal, not a failure.
- **Converge reports clean and the unchecked count is still zero** → the
  feature is done. Stop the loop. Report: phases built, commits made, test
  status, and anything converge flagged that you deliberately did not act on.

Converge reads the whole codebase, so it is expensive. Run it when the count
reaches zero, not every iteration.

## Never

- **Never edit `spec.md` or `plan.md`.** They are the input. If the spec is
  wrong, stop and say so; do not build around it or quietly reinterpret it.
- **Never invent tasks.** Work only from `tasks.md`. Missing work gets added
  by `/speckit-converge`, which is traceable, not by improvisation here.
- **Never tick a checklist item.** Pre-flight reads them; nothing writes them.
- **Never mark a task `[X]` on unverified code.**
- **Never write Spec Kit breadcrumbs into source.** No `FR-00x` / `SC-00x`
  references, no "per the spec", no `specs/` paths in comments, docstrings,
  strings or identifiers. The spec documents keep that language; the code
  does not.
- **Never stop mid-feature without saying so.** If you genuinely cannot
  continue — a real blocker, an ambiguous requirement, a failing test you
  cannot honestly fix — stop the loop and state the blocker plainly. Do not
  report a partial build as a finished one, and do not let a loop keep firing
  against a problem it cannot solve.
