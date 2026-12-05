# Rust project setup

How a Rust project is laid out, so a new one starts the same way and an existing one can see where it differs. It is a reference, not a rule set: the rules are in [STYLE.md](STYLE.md) and [PERFORMANCE.md](PERFORMANCE.md), and the files that enforce them come from `templates/` (`SETUP.md` step 5b). The example is [wend](https://github.com/vincbro/wend), a workspace of one library and one binary.

## The tree

```
project/
  Cargo.toml                 # workspace root: members, shared package fields,
                             #   shared dependencies, lint policy, profiles
  Cargo.lock                 # committed, also for libraries
  rust-toolchain.toml        # pinned Rust (starting point)
  rustfmt.toml               # managed
  clippy.toml                # managed
  taplo.toml                 # managed
  deny.toml                  # cargo-deny: licenses, bans, advisories (starting point)
  justfile                   # the project's commands; `just check` is the gate
  .githooks/commit-msg       # managed: checks COMMITS.md
  .github/workflows/ci.yml   # public projects only
  .claude/skills/            # review and commit skills (copies that point at code-standards/)
  code-standards/            # git submodule
  AGENTS.md                  # tells an agent what to read first
  TODO.md                    # planned work, in order; reviews read it
  STANDARDS.local.md         # this project's gate, hot paths, overrides
  README.md                  # what it is, how to try it, how it works
  CONTRIBUTING.md            # setup, just recipes, lints, layout, commits
  LICENSE-MIT, LICENSE-APACHE
  .gitignore                 # /target
  crates/
    <name>-core/             # the library: everything that can run without a frontend
      Cargo.toml
      src/
      tests/                 # integration tests: the public API, as a user drives it
        support/             # helpers the tests and benches share
      benches/               # criterion, one file per thing measured
      proptest-regressions/  # committed: failing cases stay failing
    <name>-cli/              # the binary frontend; package name is plain `<name>`
      Cargo.toml
      build.rs               # only if it has a job
      src/
      benches/
```

Anything that belongs to the product rather than the build (default config, themes, scripts for measuring) gets its own top-level folder: `config/`, `themes/`, `scripts/`. Editor settings the project wants everyone to share go in a dot folder like `.helix/`.

## The workspace

**Always a workspace**, even with one crate. Adding the second crate then changes nothing at the root.

- `crates/*`, one flat folder per crate, each named after its crate. Never nest crates.
- A library holds the logic and a thin binary wraps it. The binary parses arguments, talks to the outside world and returns from `main`, and the library never prints or exits. This is what makes the logic testable without a terminal, and it is why only binary crates may use `anyhow` (S-ERRORS).
- Name the crates `<name>-<role>` and give the binary's package the plain `<name>`, so `cargo install <name>` installs it.

### The root `Cargo.toml`

In this order, with a comment wherever the reason isn't obvious:

1. `[workspace]` with `resolver = "3"` and `members = ["crates/*"]`.
2. `[workspace.package]`: `version`, `edition`, `rust-version`, `license`, `repository`, `readme`. Every crate inherits them (`version.workspace = true`), so the workspace is versioned in lockstep.
3. `[workspace.dependencies]`: **every** dependency, with its version, sorted. A crate writes `serde.workspace = true` and never a version of its own. Internal crates are listed too, with `path` and an exact `version = "=x.y.z"`, so a published binary never mixes with another release of its library.
4. `[workspace.lints.*]` from `templates/rust/lints.toml`, then the project's own additions, each with a comment that says why.
5. `[profile.*]`: dependencies optimized in dev when the program is unusable at `opt-level = 0`, and a `dist` profile (`inherits = "release"`, `lto = "fat"`, `codegen-units = 1`, `strip = true`) for what ships. `release` stays quick for contributors.

### A member `Cargo.toml`

```toml
[package]
name = "wend-core"
description = "One sentence: what it is and what it leaves out."
version.workspace = true
edition.workspace = true
rust-version.workspace = true
license.workspace = true
repository.workspace = true
readme.workspace = true
keywords = [...]
categories = [...]

[lib]
bench = false      # criterion benches replace libtest's harness

[dependencies]     # sorted, all `x.workspace = true`
[dev-dependencies]

[lints]
workspace = true   # required: without it the lint policy doesn't apply

[[bench]]
name = "session"
harness = false
```

Put a comment above each `[[bench]]` that says what it measures and the command that runs it.

## Inside a crate

- `lib.rs` opens with a `//!` comment saying what the crate is and what it leaves to its neighbours. It lists the top-level modules: `pub mod` for the API, plain `mod` for the rest (S-VISIBILITY).
- One module per concept, `foo.rs` next to `foo/` (S-MOD-FILES), with the main type in the parent file (S-MOD-CONTENT). A module's files are named for what is in them: `error.rs`, `render.rs`, `fuzz.rs`.
- Every module with an error has an `error.rs` holding `Error` and the re-exported `Result` (S-ERRORS).
- Unit tests sit in a `mod tests` at the bottom of the file they test. A stateful type's property test is its own `fuzz.rs` next to it (S-TESTS). Test-only helpers shared with integration tests and benches live in `tests/support/`, pulled in with `#[path]` under `#[cfg(test)]`.
- Commit `proptest-regressions/`. A failure found once is a test forever.

## Documents

Each has one job, and none repeats another:

| File | For | Holds |
|---|---|---|
| `README.md` | someone deciding whether to use it | what it is, status, how to try it, what works today, how it works |
| `CONTRIBUTING.md` | someone changing it | setup, the `just` recipes, the layout of the workspace and of the main crate, how lints work, where commit rules live |
| `AGENTS.md` | an agent starting work | what to read first (CONTRIBUTING, the architecture in README, `STANDARDS.local.md`), the gate, the code-standards paragraph from `SETUP.md` step 5e |
| `TODO.md` | anyone designing or reviewing | planned work in order, with what was decided and why (`code-standards/PLANNING.md`) |
| `STANDARDS.local.md` | review and performance work | the gate commands, hot paths, known performance problems, overrides of the shared rules |

`CONTRIBUTING.md` has a **Layout** section like the one in wend's: the crates and what each is for, then the main modules of the library in a line or two each, ending with how a new crate is named and what it inherits. Keep it current when a module moves.

## The justfile

The gate and its parts come from `templates/rust/justfile`: `check`, `check-full`, `standards`, `fmt-check`, `clippy`, `doc`, `test`, `deps`, `toolchain`, `hooks`, `commit-msg`. The project adds its own below them: `run`, `bench` recipes, `bump <version>` (rewrites `[workspace.package]` and the internal `=x.y.z` pins together) and whatever its tests need first. `just` on its own lists every recipe, so every recipe has a comment line above it.

`just check` is what CI runs and what an agent runs before it calls a change done. Nothing the gate checks is left to a person's memory.

## Editor settings

If the project shares editor config, point the language server at the gate's own tools so the editor shows what `just check` fails on: rust-analyzer runs `clippy` instead of `cargo check`, and rustfmt runs from the same pinned nightly as the `fmt_toolchain` in the `justfile`. Say in a comment that the two dates move together.

## Starting a project

1. `cargo new` the library and the binary under `crates/`, and write the workspace root as above.
2. Add the submodule and have the agent follow `SETUP.md`. It installs everything marked managed or starting point in the tree above.
3. Fill in `README.md`, `CONTRIBUTING.md` (with its Layout) and `STANDARDS.local.md`.
4. Run `just toolchain`, then `just check`. A new project passes before its first feature.
