# Design

Whether the code is in the right place and easy to read, in any language (the examples are Rust). The `design` skill checks it. Each rule has a permanent id (`D-…`), a question to ask, an example and, where it matters, when *not* to apply it. These are judgement, not lint: a finding names a concrete alternative.

## The one test

**What would have to change if this decision changed?** One place is good. Several places that must be edited together mean the decision has no owner.

---

## Ownership

### D-OWNER: Each piece of knowledge has one owner

**Ask:** which module needs to know this? Who else knows it anyway?

An owner holds the data, the rules that keep it consistent and the code that reacts when it changes. If one module holds the data and another keeps it up to date, neither owns it.

```rust
// Bad: the app owns the table's scroll state and works out what is visible
struct App {
    table: Table,
    scroll: usize,
    last_selected: Option<usize>,
}

impl App {
    fn on_select(&mut self, row: usize) {
        if row >= self.scroll + self.table.height() {
            self.scroll = row + 1 - self.table.height();
        }
        self.last_selected = Some(row);
    }
}

// Good: the app says what happened, the table decides what that means
impl App {
    fn on_select(&mut self, row: usize) {
        self.table.select(row);
    }
}
```

The sign: a struct with fields that only exist to keep another struct's state right.

**Not when:** the knowledge really is about two things at once. Then the owner is whoever holds both, and it asks each for facts without reaching into them.

### D-DIRECTION: The general doesn't know the specific

**Ask:** could a second caller use this module without it naming the first?

```rust
// Bad: the progress bar knows it is used for downloads
fn set_download(&mut self, response: &http::Response);

// Good: it takes what it draws, and the caller translates
fn set_progress(&mut self, done: u64, total: u64);
```

Signs of the wrong direction: a lower module importing a higher one, a name from the caller's world in a general type (`is_for_checkout`), or a `match` on who is calling.

**Not when:** there is only one caller and the module is clearly part of it. Don't invent generality (D-NOW).

### D-LEAK: A caller doesn't repeat the callee's rules

**Ask:** what must the caller know or do, in order, for this to work?

```rust
// Bad: every caller has to remember the protocol
batch.clear();
batch.push(first);
batch.push(second);
batch.seal();        // forget this and nothing is sent
sender.mark_ready(); // forget this and it is sent late

// Good: one call, and the type does the rest
sender.send(&[first, second]);
```

A required call order, a "remember to also…" comment and two fields that must be set together are all leaks.

### D-DEEP: A module hides more than it exposes

**Ask:** is the interface much simpler than what is behind it?

Ousterhout: "interface should be much simpler than the implementation". The warning sign is a pass-through:

```rust
// Shallow: a layer of methods like this does nothing
pub fn find(&self, id: UserId) -> Option<&User> {
    self.store.find(id)
}
```

**Not when:** the forwarding keeps the inner part private so the wrapper can hold an invariant. Often the right answer here is "this is fine".

### D-TOGETHER: Cut by what is known, not by when it runs

**Ask:** do these files split the work by *step* while all knowing the same format?

```text
Bad:   read.rs  validate.rs  apply.rs          (all three know every config field)
Good:  config/network.rs  config/logging.rs    (each reads, validates and applies its own)
```

### D-BOUNDARY: The project's architecture wins

**Ask:** does this cross a line the project has drawn?

A project states its boundaries in its README or `STANDARDS.local.md`: "the library never does I/O", "only `storage` knows the schema". Crossing one is a finding however tidy the code is. Judge against the stated architecture, not the surrounding code, which may itself be wrong.

---

## Data

### D-STATES: Make the wrong state impossible to write

**Ask:** which combinations of these fields make no sense?

```rust
// Bad: four combinations, two are nonsense
struct Connection { is_open: bool, socket: Option<TcpStream> }

// Good
enum Connection { Closed, Open(TcpStream) }
```

### D-PARSE: Check once, then carry the proof in the type

**Ask:** is the same condition checked in more than one place?

```rust
// Bad: every user of the string has to wonder
fn is_valid_email(text: &str) -> bool;
fn invite(email: &str);

// Good: an Email can only be made by parsing
struct Email(Box<str>);
impl Email {
    fn parse(text: &str) -> Result<Self>;
}
fn invite(email: &Email);
```

Parse at the edges: arguments, files, the network, user input. **Not when:** it would add a type for one local check; a good `expect` message is enough.

### D-SPECIAL-CASE: Look for the shape where the special case disappears

This is the center of what people call taste. Torvalds: "rewrite it so that a special case goes away".

```rust
// Before: one string does two jobs, and a later line compares it to learn what happened
fn write_details(out: &mut String, details: &[&str]) {
    let mut between = " (";
    for detail in details {
        out.push_str(between);
        out.push_str(detail);
        between = ", ";
    }
    if between == ", " {
        out.push(')');
    }
}

// After: the one question is asked once
fn write_details(out: &mut String, details: &[&str]) {
    if details.is_empty() {
        return;
    }
    out.push_str(" (");
    out.push_str(&details.join(", "));
    out.push(')');
}
```

(On a hot path, write the parts into `out` instead of `join`, which allocates.)

Signs to look for: `is_first` flags, a guard for the empty case before a loop that already handles it, a sentinel value, a flag set in one branch and read in another.

---

## Reuse and size

### D-REUSE: Look before writing

**Ask:** does the standard library, a dependency or this codebase already do it? The finding names the function.

```rust
// Bad
let mut total = 0;
for item in &items { total += item.price; }

// Good
let total: u64 = items.iter().map(|item| item.price).sum();
```

### D-SHARE: Share decisions, not resemblance

**Ask:** if one copy changed, would the other *have* to?

- Yes: it is one decision, so give it one place now. A retry limit written in two clients is one decision.
- No: leave both. Two request builders that look alike today may not tomorrow. Wait for a second real use before extracting (Muratori: "make your code usable before you try to make it reusable").

The sign of a wrong abstraction is a shared function growing flags:

```rust
// Bad
fn render_report(rows: &[Row], is_summary: bool, skip_header: bool, for_email: bool);
```

Metz's fix is to go back: copy it into each caller, delete what each doesn't use, then see what is really shared.

### D-NOW: Solve the problem there is

**Ask:** what here has only one user, one value or no caller?

A trait with one implementation, a generic with one type, a config object for one setting, a "manager" around one function.

**Not when:** `TODO.md` plans the second user and this is the seam it needs (`PLAN-DELIBERATE`).

---

## Readability

### D-READ: A reader follows it without simulating it

**Ask:** what must be held in the head to know when this line runs and what it sees?

- Decide in one place, then do the work in straight lines.
- Declare a value close to its use.
- A name for a compound condition beats a comment on it.

```rust
// Before
if user.deleted_at.is_none() && (user.plan != Plan::Free || user.invites < 3) { … }

// After
let is_active = user.deleted_at.is_none();
let has_invites_left = user.plan != Plan::Free || user.invites < 3;
if is_active && has_invites_left { … }
```

### D-IFS-UP: The caller decides whether, the callee does

```rust
// Bad: the call looks like it always does something
fn flush(&mut self) {
    if self.pending.is_empty() { return; }
    …
}

// Good
if !self.pending.is_empty() {
    self.flush();
}
```

And in loops, decide once outside rather than on every item. **Not when:** every caller would need the same check. That is a rule of the callee, so it stays inside (D-LEAK).

### D-SPLIT: Extract for a name, not for length

**Ask:** can the piece be understood without reading where it was cut from?

If it needs most of the caller's state, takes flags, or is named `handle_rest` or `do_step_two`, keep it inline. A long function that reads top to bottom is fine. `S-FLAT` still limits depth.

### D-LOCAL: Effects are visible where they are caused

**Ask:** reading this call, can you tell what else changes?

htmx: behaviour should be obvious "by looking only at that unit of code". A setter that quietly sends a request, or a global flag read three modules away, fails this.

---

## What a good finding looks like

```text
src/app.rs:120  D-OWNER
  The app keeps the table's scroll position and updates it on every selection,
  but only the table knows its height and rows.
  → move `scroll` into `Table` and have `select` keep the row visible.
  Cost: one field and about 20 lines move; two callers change.
  Why not: if two tables must ever scroll together.
```

"No findings" is a good result. Don't report a preference that has no concrete cost today.
