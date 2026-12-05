# Planning

`TODO.md` at the project root is where a project says where it is going. Agents plan from it and reviews judge against it. Each rule has a permanent id (`PLAN-…`).

### PLAN-FILE: One `TODO.md`, in order

A checklist in the order the work will be done. The top says what decides the order, and each item says why it sits where it does. Items have permanent numbers (`**3. Themes.**`), with letters for ones added in between (`0b`, `5c`), and steps nest under them. Template: `templates/TODO.md`.

*Why:* the order carries decisions, and a stable number can be cited. *Enforced:* review.

### PLAN-WRITE: Write it down when it is agreed

When you and the person agree on how something is to be built, write it under its item right away, without being asked. Add an item when none fits. Only agreed points go in: a proposal that wasn't answered doesn't.

*Why:* a decision left in a chat is lost to the next agent. *Enforced:* review.

### PLAN-COMPLETE: The work can start from the file alone

An item says what was decided, why, what was turned down and what is left for later. A decision that changes an item replaces the old text.

*Why:* without the why and the rejected options, they get argued again. *Enforced:* review.

### PLAN-DONE: Finished items stay, checked

Check a step off in the change that does it, and note what was done differently or left out. Don't delete it.

*Why:* a finished item still explains why the code looks the way it does. *Enforced:* review.

### PLAN-READ: Read the plan before judging or designing

Before designing, changing or reviewing code in any language, read `TODO.md` (and any other place `STANDARDS.local.md` names for plans): every item's title, then in full each item that touches the same code, data or behaviour, checked ones included. A long file doesn't have to be read whole.

*Why:* code that looks wrong today may be shaped for what comes next. *Enforced:* review.

### PLAN-DELIBERATE: A planned choice is not a problem

- Don't report, "fix" or simplify away something the plan chose, or a seam it needs later, even if it has one user today (`D-NOW`).
- Don't propose an alternative that would block or undo a planned item.
- Do report a change that makes a planned item harder, or contradicts what it decided, and name the item.
- The plan excuses a choice of design or style it actually explains. It doesn't excuse a bug, a panic or a failing gate, and a vague item excuses nothing.
- If the plan itself looks wrong, say so as a question about the item, separate from the findings.

*Why:* a review that only sees the present undoes preparation for the future. *Enforced:* review.
