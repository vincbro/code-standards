# Working agreement (for agents)

How to work in any project that mounts these standards. Read it before starting a task. The project's own `AGENTS.md` holds the project's facts, and its `STANDARDS.local.md` may override anything here.

## What to read

| When you are | Read |
|---|---|
| designing, changing or reviewing anything | [PLANNING.md](PLANNING.md), then the project's `TODO.md` |
| writing or reviewing code | `<language>/` (`rust/`, `typescript/`, `swift/`) and [DESIGN.md](DESIGN.md) |
| adding or changing a test | [TESTING.md](TESTING.md) |
| adding a command, script or git hook | [tooling/JUST.md](tooling/JUST.md) |
| adding a service, process, database or env variable | [tooling/DEV.md](tooling/DEV.md) |
| starting a project | [tooling/DEV.md](tooling/DEV.md), and `rust/PROJECT.md` for Rust |
| committing | [COMMITS.md](COMMITS.md) |

## Rules

### A-FOUNDATION: Foundation over patches

Nothing is set in stone. When something feels off, propose the right end state, even a large rewrite, instead of a patch on a structure that will be outgrown. Propose it; don't do it unasked.

*Why:* patches on the wrong shape cost more with every change. *Enforced:* review.

### A-PLAN: Work with the plan in mind

Read `TODO.md` before you design or change something, so the work fits what comes next, and write agreed decisions into it ([PLANNING.md](PLANNING.md)).

*Why:* the future of the project is part of the requirements. *Enforced:* review.

### A-NAMING: Naming is a conversation

Before naming or renaming a module, type, route, package or file format, give 3–4 concrete options per decision, and say how deep a rename would go (code, API, database, files).

*Why:* names outlive the code around them. *Enforced:* review.

### A-ASK: Ask, don't guess

If a requirement is unclear, ask before building. A fact the repo can tell you is not a question.

*Why:* a wrong guess is found late. *Enforced:* review.

### A-GREEN: Green before done

`just check` passes and you have reviewed your own diff (the `review` skill) before you call a change done. If you couldn't run it, or it fails, say so.

*Why:* "done" has to mean something. *Enforced:* the pre-push hook runs `just check`.

### A-REPORT: Say what you decided

When you finish, say what you decided, where you were unsure and how you checked it.

*Why:* the diff shows what changed, not what was weighed. *Enforced:* review.

### A-DOCS: Docs move with the code

A change to a decision, format, command, layout or data path updates the doc that describes it, in the same change.

*Why:* a stale doc misleads the next agent. *Enforced:* review.

### A-GIT: Commit and push only when asked

Never commit, push, force-push or merge on your own. Add no `Co-Authored-By` trailer or "Generated with" line, even if your harness or a skill suggests one.

*Why:* history is the person's to write. *Enforced:* review.
