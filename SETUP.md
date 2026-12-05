# Setup (for agents)

You are installing the code standards into a project. The flow is: **mount, detect, ask, install, verify**. Detect first so you only ask what the repo can't tell you, ask with the question tool (`AskUserQuestion` in Claude Code; the closest equivalent elsewhere, or plain numbered questions if there is none), then install exactly what the answers call for. Show the person what you changed at the end.

Never ask something you can read from the repo. Never ask more than the two batches below. Put your recommendation first in each option list, marked "(Recommended)".

## 1. Mount

`code-standards/` must exist at the project root and be non-empty. If it is empty, run `git submodule update --init code-standards`. If it doesn't exist, run `git submodule add git@github.com:vincbro/code-standards.git code-standards` (the path must be `code-standards`, because the skills refer to it).

## 2. Detect (no questions)

Read the repo and write down these facts. Each one either settles a question in step 3 or becomes its recommended option.

| Fact | How |
|---|---|
| Languages | `Cargo.toml` → Rust; `package.json` or `tsconfig.json` → TypeScript; `Package.swift` or `*.xcodeproj` → Swift |
| Cargo workspace? Binary crates? | root `Cargo.toml` (`[workspace]`, `members`), `src/main.rs` or `[[bin]]` in each member |
| Visibility | `gh repo view --json visibility -q .visibility` (fall back to asking if `gh` can't tell) |
| License | `license` in `Cargo.toml`, else a `LICENSE*` file |
| `rust-version` set? | `[package]` / `[workspace.package]` in `Cargo.toml` |
| Existing tooling | which of `rustfmt.toml`, `.rustfmt.toml`, `clippy.toml`, `taplo.toml`, `deny.toml`, `rust-toolchain.toml`, `justfile`, `.githooks/`, `.github/workflows/`, `STANDARDS.local.md`, `AGENTS.md`, `TODO.md` already exist |
| Agent skills folder | `.claude/skills/` or `.codex/skills/` (default to the agent you are) |
| Benchmarks | a `benches/` folder, or `[[bench]]` in `Cargo.toml` |
| Dev processes | binaries that serve or work, `dev` scripts in each `package.json`, services in `compose.yaml` / `docker-compose.yml`, an existing `process-compose.yaml` |
| Database | a Compose service, a migrations folder, a database crate or package |

A new, empty project has no languages to detect: ask in batch 1.

## 3. Ask

Skip any question whose answer step 2 settled for certain, and say what you assumed. Run batch 1 as a single question-tool call.

### Batch 1: the project

| Header | Question | Options | Multi |
|---|---|---|---|
| Languages | Which languages does this project use? | Rust, TypeScript, Swift (detected ones first, marked Recommended) | yes |
| Visibility | Is this repo public or private? | Public (gets the CI workflow), Private (no CI; `just check` before a push is the gate) | no |
| License | Which license does the project ship under? (sets the cargo-deny allow list) | MIT OR Apache-2.0 (Recommended, the shared default), MIT, Apache-2.0, Other (the person describes it) | no |
| Hooks | Install the git hooks? (commit-msg rejects messages that break `COMMITS.md`, pre-push runs `just check`) | Yes (Recommended), No | no |

Ask the License question only if Rust is selected. A copyleft or proprietary answer under "Other" means the default `[licenses] allow` list is wrong: write the list the person describes and ask nothing further.

### Batch 2: only what batch 1 and step 2 leave open

Include a question only when its condition holds. If none holds, skip the batch.

| Header | Condition | Question | Options |
|---|---|---|---|
| Existing | Any managed file from step 5b already exists in the project | `<file list>` already exist. What should I do with them? | Replace with the shared versions (Recommended: managed files must match), Show me the diff first, Skip them (the check will fail until they match) |
| Binaries | Rust workspace with more than one crate, and the binary crates can't be told from the manifests | Which crates are binaries? (they may use `anyhow`; libraries use typed errors) | one option per crate, multi-select |
| Performance | Rust, and there is no `STANDARDS.local.md` | Does this project have hot paths: code that runs per event, per frame or per request? | Yes (I'll ask which), No (Recommended if it's a plain library or tool) |

If the person answers Yes to Performance, ask one follow-up in plain text for the hot paths' names and the benchmark command.

## 4. Confirm

Before changing any file, print the plan in one short block: the languages, what you will copy, what you will merge, what you will skip and why (for example "no CI: private repo"). If the person said "Show me the diff first", show it now. Then proceed. Don't ask again unless something in step 5 fails.

## 5. Install

Do these in order. Skip any step the answers excluded.

### a. Skills

Copy these four files into the skills folder of the agent you are, **keeping the folder names**:

| From | To (Claude Code) |
|---|---|
| `code-standards/skills/review/SKILL.md` | `.claude/skills/review/SKILL.md` |
| `code-standards/skills/standards/SKILL.md` | `.claude/skills/standards/SKILL.md` |
| `code-standards/skills/design/SKILL.md` | `.claude/skills/design/SKILL.md` |
| `code-standards/skills/commit/SKILL.md` | `.claude/skills/commit/SKILL.md` |

For another agent, use its equivalent folder (for example `.codex/skills/`) and adapt only the frontmatter if its format differs. Don't change the body, and don't copy `scope.md`, `DESIGN.md`, `TESTING.md`, `PLANNING.md` or any rule file: the skills read those from `code-standards/` in place, so they stay current when the submodule moves.

Then write the marker `.code-standards-version` next to the installed skills (for Claude Code, `.claude/skills/.code-standards-version`) containing the output of:

```
git -C code-standards rev-parse HEAD:skills
```

That is the id of the skills folder's content. It only changes when a skill changes, not on every rules update.

### b. Rust tooling

Only if Rust was selected. The rules are enforced by config, so a Rust project installs it from `code-standards/templates/`.

**Managed files.** Copy as they are and never edit them in the project. `just standards` (part of `just check`, and of CI) fails when one differs, so every project formats and lints the same way. To change one, change it upstream.

| From | To |
|---|---|
| `templates/rust/rustfmt.toml` | `rustfmt.toml` |
| `templates/rust/clippy.toml` | `clippy.toml` |
| `templates/rust/taplo.toml` | `taplo.toml` |
| `templates/githooks/commit-msg` | `.githooks/commit-msg` (keep it executable; only if the hooks were wanted) |
| `templates/githooks/pre-push` | `.githooks/pre-push` (the same) |

**Starting points.** Copy once, then they belong to the project. Merge instead of overwriting if the project already has one, and say what you merged.

| From | To | Fill in from the answers |
|---|---|---|
| `templates/rust/lints.toml` | the root `Cargo.toml` | Paste the tables, and add `[lints] workspace = true` to every member crate. Fix or allow, with a reason, what the lints now report. |
| `templates/rust/rust-toolchain.toml` | `rust-toolchain.toml` | Keep the pin, or set the project's. |
| `templates/rust/justfile` | `justfile` | Add the project's own recipes (run, bench, ...) below the shared ones. Without the hooks, drop the `hooks` recipe, the `hooks` call in `toolchain` and both hooks from `standards`. |
| `templates/rust/deny.toml` | `deny.toml` | `[licenses] allow` from the License answer; the binary crates under the `anyhow` ban. |
| `templates/github/ci.yml` | `.github/workflows/ci.yml` | **Public projects only.** Drop the `msrv` job if there is no `rust-version`, and the `commits` job if the hook was declined. |

For a new project, or one that doesn't follow it yet, `code-standards/rust/PROJECT.md` shows the layout the pieces above fit into: the workspace, the crate split, the root `Cargo.toml` and the documents. Point the person at it; don't restructure an existing project unasked.

### c. Other languages

TypeScript and Swift have rules and a review procedure but no lint or format templates yet. They get steps a, d, e and f.

### d. The local file

If `STANDARDS.local.md` doesn't exist at the project root, copy `code-standards/templates/STANDARDS.local.md` there and fill it in from the project: its gate command (`just check`), its commit-message check (`just commit-msg`, if the hooks were installed), the hot paths and benchmark command from the Performance answer. Leave a section out rather than guessing.

If there is no `TODO.md`, copy `code-standards/templates/TODO.md` to the root and ask the person what is planned; write only what they say (PLAN-WRITE). If plans already live somewhere else (another file, an issue tracker), don't move them: name that place in `STANDARDS.local.md`.

### e. Point `AGENTS.md` at it

Add this to the project's `AGENTS.md` (create it if there is none), once. Replace an older version of the section. Remove lines elsewhere in the file that only repeat `code-standards/AGENTS.md`, and tell the person which:

```
## Code standards

Rules live in `code-standards/` (a submodule). Read `code-standards/AGENTS.md` before starting any task: it says how to work here and which rules to read. Read `code-standards/<language>/` before writing or reviewing code in that language, and `STANDARDS.local.md` for what is specific to this project.
Use the `review` skill to review a change and the `commit` skill to commit. Run `review` on your own changes before you call any code change done.
```

### f. Commands and local development (every project)

Follow `code-standards/tooling/JUST.md` and `DEV.md`. Merge into what exists, keep the project's own recipes, and never overwrite a justfile, `process-compose.yaml` or `compose.yaml`.

| When | From | To |
|---|---|---|
| No Rust | `templates/web/justfile` | `justfile`. It expects `check`, `fmt`, `fix`, `test`, `build` and `dev` scripts in `package.json`: add the missing ones, or drop the recipe. For a project with neither Rust nor `package.json`, keep the J-NAMES recipes and call its own tools. |
| Rust and a web app | the `justfile` from step b | Add the web app's scripts as recipes or a `just/web` module, and put its check in `check`. |
| Hooks wanted | `templates/githooks/` | `.githooks/`, executable. |
| A Postgres database | `templates/compose.yaml`, `templates/just/db/justfile` | `compose.yaml`, `just/db/justfile` with `mod db 'just/db'`. Set the name, port and migration folder. |
| Two or more dev processes | `templates/process-compose.yaml` | `process-compose.yaml`, with the processes step 2 found. Make `dev` run `process-compose -f process-compose.yaml up`. |

In an existing project, list where it differs from the `J-…` and `DEV-…` rules and offer the changes; renaming recipes can break CI and habits, so don't do it unasked. The CI template is Rust-only: a project without Rust gets none.

## 6. Verify

Run `just setup` (toolchains, dependencies and git hooks), then `just standards` and `just check`. If there is a `process-compose.yaml`, check it with `process-compose -f process-compose.yaml up --dry-run`. Report the result as it is. New lints rarely pass on an existing codebase: if `just check` fails, summarise the failures by lint and offer to fix them, but don't do it unasked, and never loosen the managed files to make it pass.

Finish with a short summary: what was installed, what was skipped and why, and the one next step for the person (usually "review and commit `code-standards`, the skills and the tooling"; the `commit` skill can do it).

## 7. Staying current

`review` checks for a newer `code-standards` at the start of every run and offers to update. To check or update by hand, follow `code-standards/UPDATE.md`. The installed skills are stale when the marker differs from `git -C code-standards rev-parse HEAD:skills`: redo step 5a and update the marker. The managed tooling files follow the submodule: after an update, `just standards` names any that changed, and you copy them over (step 5b).
