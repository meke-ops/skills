# Behavior specifications

Read this when writing or changing user-visible behavior. Not needed for small internal
refactors.

## Contents

1. When to write Gherkin, when a test name is enough
2. Writing rules
3. Mapping scenarios to tests
4. What Gherkin can't express: a QA checklist
5. Where the spec lives

---

## 1. When to write Gherkin, when a test name is enough

Gherkin has exactly one job: **to establish a contract between you and the human that
can be verified without reading code.** Where nobody reads the code, this is the only
layer that can catch a misunderstood requirement — because every other gate asks "did
you build the thing right?" and none of them asks "did you build the right thing?"

Which gives you the practical rule:

- **Write Gherkin for:** user-visible behavior, business rules, state transitions,
  anything involving money or permissions, and any requirement open to more than one
  reading.
- **Skip it, a test name is enough for:** internal refactors, performance work, type
  fixes, helper functions, single technical behaviors.

Applying Gherkin to technical detail as a ritual is actively harmful — it becomes
unreadable, and an unread contract is not a contract.

## 2. Writing rules

**Write declaratively, not imperatively.** A scenario describes *what* happens, not
*what gets clicked*. Imperative scenarios break every time the UI moves and become
impossible to maintain.

```gherkin
# Bad — coupled to the interface, brittle
When the user types "a@b.com" into the email field
And types "1234" into the password field
And clicks the "Sign in" button

# Good — coupled to behavior
When the user signs in with valid credentials
```

**One behavior per scenario.** If there are three separate expectations chained with
`And`, there are three scenarios. The single-assertion rule is what lets a red test tell
you *which* behavior broke.

**Then is an observation, not an action.** `Then a record is inserted into the database`
is bad — that's an implementation detail. `Then the user can access their account` is
good.

**Avoid vague words.** "Fast", "appropriately", "correctly" void the contract; they
can't be tested. Give a number: `Then the response returns within 200 ms`.

**Collect edge cases with a `Scenario Outline`.** The same behavior across different
inputs doesn't deserve separate scenarios.

```gherkin
Scenario Outline: Invalid amounts are rejected
  When the user initiates a transfer of <amount>
  Then the transaction is rejected with "<reason>"

  Examples:
    | amount  | reason          |
    | 0       | zero amount     |
    | -50     | negative amount |
    | 1000001 | limit exceeded  |
```

## 3. Mapping scenarios to tests

Every scenario maps to at least one automated test. Two ways to do it:

- **A real Gherkin runner** (Cucumber, behave, pytest-bdd, godog) executes `.feature`
  files directly. Use this if an acceptance-test layer already exists.
- **As test names** — usually the right call when no runner exists. The scenario title
  becomes the test name, and Given/When/Then become the three blocks of the test body.

```
test("transfer with an invalid amount is rejected", () => {
  // Given — setup
  // When  — action
  // Then  — observation
})
```

The second way needs no new infrastructure and delivers the same contract value. Don't
add a Gherkin runner without asking the user first.

**Order matters:** the scenario is agreed, then the test is written, then the test is
seen red, then the code is written. A scenario produced after the code documents the
implementation rather than the requirement, and verifies nothing.

## 4. What Gherkin can't express

Scenarios cover the happy path and the failures you already thought of. Since nobody is
reading the code, walk through the list below before delivering — and put anything you
didn't cover into the "left to your judgement" section of the report:

- **Concurrency:** what if two requests arrive at once? Race conditions, double
  submission, idempotency keys.
- **Partial failure:** if step three fails, do steps one and two roll back?
- **Boundaries:** empty list, single element, very large input, Unicode, null, zero,
  negative.
- **Authorization:** can I perform this operation on someone else's resource?
- **Data leakage:** does an error message, log line, or response body carry internal
  detail or PII?
- **Backward compatibility:** can an old client still parse this response?
- **Time and locale:** DST, time zones, end of month, leap days.
- **Scale:** does this become an N+1 query at N times the data?

This isn't a "do all of it" instruction. Pick what applies to the work at hand and skip
the rest with a reason.

## 5. Where the spec lives

Specs must live next to the source. A spec kept in a separate documentation repo
inevitably drifts from the code. Practical placement: `features/`, or a `*.feature`
alongside the module it describes, or the test file itself.

A change to a spec is always a product decision. Don't update one quietly — call it out
in the report and get confirmation.
