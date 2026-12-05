# Justfiles

`just` is the one way into a project, in every language. Each rule has a permanent id (`J-…`).

### J-ENTRY: Every command goes through `just`

Anything a person or agent runs twice is a recipe: dev, check, tests, migrations, codegen, deploy. Docs name `just` recipes, not the commands behind them.

*Why:* `just` then lists everything the project can do. *Enforced:* review.

### J-WRAP: `just` wraps the language's own tools

Where a language has its own script runner, the script lives there and the recipe calls it: `check:` runs `bun run check`. Don't copy a script's body into the justfile. Where there is none (cargo, shell, docker), the command lives in the recipe. A script and its recipe share a name.

*Why:* CI and editors can call the scripts directly, and nothing is written twice. *Enforced:* review.

### J-NAMES: The same names in every project

| Recipe | Does |
|---|---|
| `default` | lists the recipes |
| `setup` | everything a fresh clone needs: toolchains, dependencies, submodules, hooks |
| `dev` | runs everything for local work ([DEV.md](DEV.md)) |
| `check` | the gate. It never changes a file |
| `fmt` | formats |
| `fix` | applies automatic lint fixes, then formats |
| `test` | runs the tests |
| `build` | builds |

Leave out one that has nothing to do; never use its name for something else.

*Why:* an agent can work in a repo it has never seen. *Enforced:* review.

### J-DEFAULT: `default` is the first recipe

```just
# List available recipes
default:
    @just --list
```

*Why:* a bare `just` runs the first recipe, so anything above `default` starts by accident. *Enforced:* review.

### J-COMMENT: A comment line above every recipe

Say what it does, and give an example when it takes arguments: `# Create a migration: just db migration "add users"`. `just --list` shows only the line directly above, so make that line complete.

*Why:* the list is the project's command reference. *Enforced:* review.

### J-SAFE: Arguments are quoted and destructive recipes confirm

Start the file with `set shell := ["bash", "-uc"]`. Pass arguments as `{{ quote(name) }}`. A multi-line script is a `#!/usr/bin/env bash` recipe with `set -euo pipefail`. A recipe that deletes data or publishes carries `[confirm("…")]` or an equivalent stop.

*Why:* unquoted arguments split, unset variables expand to nothing, and a failed line must stop the script. *Enforced:* review.

### J-MODULES: An area with several recipes is a module

`mod db 'just/db'` gives `just db up`. The module lives in `just/<area>/justfile`, sets `working-directory` to where its commands run and has its own `default`. Comment the `mod` line with its recipes. Helpers nobody calls by hand start with `_`.

*Why:* the root list stays readable. *Enforced:* review.

### J-GATE: `check` is the whole gate

`check` depends on one small recipe per step, so a failure names what failed. Whatever CI or the pre-push hook checks is in it, and they call it instead of repeating it.

*Why:* passing locally means passing everywhere. *Enforced:* `templates/githooks/pre-push`.
