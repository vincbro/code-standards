# code-standards

One place for the coding rules and the agent skills that enforce them, shared by every project through a git submodule so they can't drift apart.

## Layout

```
code-standards/
  AGENTS.md                  # A-… rules: how an agent works, and what to read when
  PLANNING.md                # PLAN-… rules: TODO.md, and judging code against it
  SETUP.md                   # agent-facing: detect, ask, install, verify
  UPDATE.md                  # agent-facing: check for and apply updates
  COMMITS.md                 # commit message format, any language
  DESIGN.md                  # D-… rules: ownership, data, reuse, readability
  TESTING.md                 # TEST-… rules: when to test and what is a good one
  scripts/check-update.sh    # read-only: is the project behind upstream?
  tooling/
    JUST.md                  # J-… rules: justfiles
    DEV.md                   # DEV-… rules: process-compose, services, default stack
    REVIEW.md                # how to review those files
  rust/
    PROJECT.md               # how a Rust project is laid out (the wend tree)
    REVIEW.md                # how to review Rust: style + performance
    STYLE.md                 # S-… rules
    PERFORMANCE.md           # P-… rules
  typescript/
    REVIEW.md                # how to review TypeScript
    STYLE.md                 # T-… rules
  swift/
    REVIEW.md                # how to review Swift
    STYLE.md                 # W-… rules
  skills/
    review/SKILL.md          # runs design and standards, one list
    review/scope.md          # what a review argument means
    standards/SKILL.md       # static router: files → language REVIEW.md, and the gate
    design/SKILL.md          # is the code in the right place and easy to read
    commit/SKILL.md          # review, fix, split, commit
  templates/
    STANDARDS.local.md       # per-project facts and overrides
    TODO.md                  # planned work (starting point)
    rust/                    # rustfmt, clippy, taplo (managed); lints, toolchain,
                             #   justfile, deny (starting points)
    web/justfile             # justfile for projects without Rust (starting point)
    just/db/justfile         # Postgres recipes (starting point)
    process-compose.yaml     # dev processes with health checks (starting point)
    compose.yaml             # local Postgres (starting point)
    githooks/                # commit-msg and pre-push hooks (managed)
    github/ci.yml            # CI workflow, starting point (public projects only)
```

## Use in a project

```
git submodule add git@github.com:vincbro/code-standards.git code-standards
```

Then ask your agent to follow `code-standards/SETUP.md`. It detects what the repo already shows, asks the rest in two short question batches (languages, public or private, license, commit hook, and only what is still open), prints its plan, then installs and runs `just check`. It copies the skills into its own skills folder (`.claude/skills/`, `.codex/skills/`, …). The copies hold no rules: they point at `code-standards/`, so bumping the submodule updates the rules everywhere. Only a change to a skill itself needs a re-copy. Every `review` checks for a newer version and offers to update (`UPDATE.md`); it never applies one on its own.

The rules are enforced by config, not goodwill. The agent copies the Rust tooling from `templates/` (`SETUP.md` step 5b): `rustfmt.toml`, `clippy.toml` and `taplo.toml` are *managed*, so every project formats and lints the same, and `just standards` (part of `just check` and CI) fails when a project's copy drifts. The lint table, toolchain pin, `justfile`, `deny.toml` and CI workflow are starting points the project then owns.

Project-specific facts (the gate command, hot paths, known problems, overrides) live in the project's `STANDARDS.local.md`, never in this repo.

## Add a language

1. Make `<language>/` with its rule files and a `REVIEW.md` that says how to check them and what to report. Follow `rust/REVIEW.md`.
2. Add one row to the table in `skills/standards/SKILL.md`.

The router holds no rules, so nothing else changes.

## Rules for the rules

- Every rule has a permanent id (`S-…`, `P-…`, `T-…`, `W-…`, `D-…`, `TEST-…`, `A-…`, `J-…`, `DEV-…`, `PLAN-…`), a reason and an *Enforced* line. Never renumber or reuse an id: reviews cite them.
- A rule that a tool can enforce gets its config in `templates/`, and its *Enforced* line names the setting. Changing a managed template changes every project at its next update.
- Nothing project-specific goes in here. Examples that name a real project's types are fine as illustrations.
