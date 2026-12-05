# Tooling review

The procedure for reviewing justfiles, process-compose and Compose files, git hooks and `package.json` scripts. The `standards` skill sends those files here.

**You never edit code.** When the `standards` skill invoked you, return the findings and the checklist and don't ask what to implement.

1. Read `code-standards/tooling/JUST.md`, `code-standards/tooling/DEV.md` and `STANDARDS.local.md` if it exists (it wins). The files are the source of truth.
   **Read the plan.** Before checking anything, read `TODO.md` as `code-standards/PLANNING.md` says (PLAN-READ). What it chose for planned work is not a finding, and a change that blocks a planned item is one (PLAN-DELIBERATE).
2. Check the files in scope against every `J-…` and `DEV-…` rule.
3. Also check what the change should have touched: a new process missing from `process-compose.yaml` (DEV-COMPOSE), a new variable missing from `.env.example` (DEV-ENV), a command written in a doc or workflow with no recipe (J-ENTRY).
4. Report each finding as `file:line  RULE-ID`, one line on what is wrong and one on the fix. Then every rule id with its result, and anything that looks wrong but no rule covers under "Not covered".
