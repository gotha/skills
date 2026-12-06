# skills

Agent skills I use with [Claude Code](https://claude.com/claude-code) and
other coding agents.

Each directory under `skills/` is one skill: a `SKILL.md` holding the
instructions, plus whatever supporting files it needs.

Work in progress. Things land here once I notice I've explained them to an
agent more than twice.

## Installing

The recommended way is the [`skills` CLI](https://github.com/vercel-labs/skills).
Nothing to install first — `npx` fetches it on demand.

```sh
# see what's in here
npx skills add gotha/skills --list

# install one skill into the current project
npx skills add gotha/skills --skill feature-build

# install everything
npx skills add gotha/skills --all

# install globally instead, so it's available in every project
npx skills add gotha/skills --skill feature-build -g
```

By default this installs for whichever agents it detects. Target one
explicitly with `-a`:

```sh
npx skills add gotha/skills --skill feature-build -a claude-code
```

It writes a `skills-lock.json` in your project, which is worth committing —
your teammates then restore the same versions with `npx skills experimental_install`.

Nothing here depends on that tooling, though. If you'd rather not use it,
copy the directory you want into `.claude/skills/` in a project, or into
`~/.claude/skills/` to have it everywhere. That works just as well.

## Skills

### [`feature-build`](skills/feature-build/)

Builds a [Spec Kit](https://github.com/github/spec-kit) feature to
completion instead of stopping partway.

`/speckit-implement` deliberately stops at user-story checkpoints, so
finishing a feature means noticing it stopped and telling it to continue,
over and over. This skill removes that: it pre-flights the spec and refuses
to start while clarifications are unresolved, then loops implement → verify →
commit one phase at a time, and finishes with `/speckit-converge` to catch
work the checkboxes claimed was done.

Run it unattended with `/loop /feature-build`.

Requires a Spec Kit project. It discovers your project's own test command
from CI config or task runner rather than assuming a language.

---

By [gotha](https://github.com/gotha).
