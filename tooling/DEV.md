# Local development

How a project runs on a laptop. Each rule has a permanent id (`DEV-…`).

### DEV-ONE-COMMAND: `just setup`, then `just dev`

On a fresh clone those two commands give a working system: database up, migrations applied, apps running. No step is left to a README or to memory.

*Why:* an agent can run the project without being told how. *Enforced:* review.

### DEV-COMPOSE: Two or more processes run under process-compose

When local work needs more than one long-running process (API, worker, web, database, codegen watcher), `process-compose.yaml` lists them all and `just dev` is `process-compose -f process-compose.yaml up`. Always pass `-f`: process-compose otherwise picks up a `compose.yaml` beside it and fails. A new process gets an entry in the same change. With one process, `just dev` runs it directly.

*Why:* one terminal, one Ctrl-C, nothing forgotten. *Enforced:* review.

### DEV-HEALTH: Order comes from health, never from sleeps

- A service others need has a `readiness_probe`.
- A process that needs it says `depends_on` with `condition: process_healthy`.
- A one-off step such as migrations is its own process with `restart: "no"`, and what needs it waits for `process_completed_successfully`.
- A probe on something that compiles first gets a high `failure_threshold`, so a cold build isn't reported as a failure.

*Why:* a fixed order that only usually works fails on a cold start. *Enforced:* review. Example: `templates/process-compose.yaml`.

### DEV-RECIPES: Processes call recipes where one exists

`command: just db migrate`, not a second copy of the sqlx line.

*Why:* J-ENTRY: each command is written once. *Enforced:* review.

### DEV-SERVICES: Backing services run in Docker Compose

Databases and the like are services in `compose.yaml`, with a `healthcheck`, a named volume, and a port bound to `127.0.0.1` that is not the service's default, so two projects don't collide. Run it in the foreground under process-compose, so stopping `just dev` stops it.

*Why:* nothing to install by hand, and nothing exposed to the network. *Enforced:* review.

### DEV-ENV: It runs without a `.env`

Local settings have working defaults. Every variable is documented in `.env.example`. Secrets are never committed and have no default.

*Why:* DEV-ONE-COMMAND. *Enforced:* review.

### DEV-STACK: The default stack

For a new project, unless there is a reason, written in `STANDARDS.local.md`, to differ:

| Need | Use |
|---|---|
| JavaScript runtime and packages | Bun |
| Database | Postgres in Docker Compose |
| Web UI components | shadcn/ui. Look for a component before writing one |
| Commands | `just` ([JUST.md](JUST.md)) |
| Several dev processes | process-compose |

Don't move an existing project to these unasked.

*Why:* projects that look alike are cheaper to work in. *Enforced:* review.
