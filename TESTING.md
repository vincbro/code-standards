# Tests

**When** to add a test and **what makes it good**, in any language (the examples are Rust). A language's own rules say where tests live (in Rust, `S-TESTS` and `S-INVARIANTS`). The `design` skill checks this file. Each rule has a permanent id (`TEST-…`).

## When to add a test

| Change | Test |
|---|---|
| A bug fix | Yes, first. See it fail without the fix |
| New behavior a user or caller can see | Yes, through the public API |
| A rule with edge cases (parsing, ranges, arithmetic) | Yes, unit tests for the edges |
| A new stateful type | Yes, a fuzz test (`S-INVARIANTS`) |
| A refactor with no behavior change | No new test. The old ones pass **unchanged** |
| Wiring the compiler already checks | No |
| A private helper | No, test it through what uses it |

## Rules

### TEST-BEHAVIOR: Assert what a user or caller sees

```rust
// Bad: breaks when the cache is replaced, passes when the answer is wrong
assert_eq!(client.cache.len(), 1);

// Good
assert_eq!(client.fetch(id)?.name, "Ada");
```

A test that has to change during a pure refactor is testing the implementation.

### TEST-SOURCE: The expected value comes from the spec

From the person, the documentation or the plan. Never copied from what the code printed.

### TEST-SEEN-FAILING: A test that never failed proves nothing

Run it without the fix, or break the code on purpose once.

### TEST-CHEAP: A new case costs one line

Put the setup and the call in one `check` helper. The API can then change in one place.

```rust
#[track_caller]
fn check(input: &str, expected: &[&str]) {
    assert_eq!(split_args(input), expected, "arguments of {input:?}");
}

#[test]
fn quotes_keep_a_space_inside_one_argument() {
    check(r#"cp "a b" c"#, &["cp", "a b", "c"]);
}
```

### TEST-PLAIN: No logic in a test

```rust
// Bad: repeats the code under test, bug and all
assert_eq!(url, format!("{base}/albums"));

// Good: the doubled slash is visible
assert_eq!(url, "http://host//albums");
```

Some repetition between tests is fine if each reads alone.

### TEST-ONE: One behavior each, named for it

`empty_cart_cannot_check_out`, not `test_checkout`. A name that needs "and" is usually two tests.

### TEST-REAL: Real parts before fakes

Fake only what is slow or outside the program (network, clock, another service). Check the resulting state, not which methods were called.

### TEST-FAST: No sleeps, no real time

Take time and I/O as inputs, so a test can make any order of events.

```rust
// Bad
fn is_expired(&self) -> bool;                // reads the clock
// Good
fn is_expired(&self, now: Instant) -> bool;
```

### TEST-ORACLE: Compare with something independent

A plain model (a `Vec` for a custom collection), a round trip (print then parse), or a second implementation (the slow obvious one against the fast one).

## Never

- Weaken, delete, ignore or regenerate a test to get green, without first proving that what it now accepts isn't a bug.
- Count coverage as proof. It shows code ran, not that anything was checked.
