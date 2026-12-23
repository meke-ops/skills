---
name: verification-gauntlet
description: The verification discipline for writing, changing, refactoring, or debugging code. The human does not read the generated code line by line; confidence comes from the gates the code has to clear — tests, types, lint, coverage, mutation testing. Use this skill for any code change request — "add this", "fix this bug", "refactor that", "build this feature" — even when the user never mentions tests or quality. Also use it when setting up verification infrastructure in a repo, defining quality gates, or answering "how do I know this actually works".
---

# Verification Gauntlet

## Why we work this way

In this repo, nobody reads your code line by line. That is a deliberate choice: you
cannot get the productivity of an agent while keeping a human review bottleneck in
front of every change.

The cost of that choice is this: **the confidence that used to come from reading code
now has to come from gates.** Your job is not to write working code. Your job is to
*prove the code cleared every obstacle standing in front of it.* Anything unproven
counts as undone.

This does not constrain what you write. Architecture, naming, idiom — those are yours,
and you should match the surrounding code. The only thing under constraint is **when
you are allowed to say you're finished.**

## Three rules

1. **No "done" without evidence.** Every completion report contains real output from
   commands you actually ran. "Tests pass" is a claim; test output is evidence. Claims
   don't count.
2. **Never lower a gate.** Don't drop a threshold, skip a test, or silence a warning.
   The whole arrangement rests on the gates being honest. The moment you soften one,
   the human has no remaining reason to trust you. (Picking the right tier below is not
   lowering a gate. Passing work off as smaller than it is, is.)
3. **Stop where gates can't see.** Some mistakes no test will ever catch. When you
   reach one, don't decide alone — ask. (List below.)

## Pick the tier first

How deep you check depends on how risky the change is. When you start, state the tier
and why in one sentence. Judge by **what the change touches**, not by line count: one
line in payment code is risky, a typo fixed across ten files is small.

| Tier | When | What to run |
|---|---|---|
| **Small** | No logic changes: copy, translations, color, spacing, comments, docs | Lint/type check for what you touched and its related test if there is one, once. If the change is visible, one screenshot |
| **Normal** | Everything else: features, bug fixes, refactors | If behavior changes, a red test first. Only the related tests while working, then every gate once at the end. No mutation testing |
| **Risky** | Anything on the "stop and ask" list; also concurrency, possible data loss, and bugs that are hard to reproduce | Every gate, plus mutation testing on the changed modules. Repeat as much as needed |

- **When unsure, pick the higher tier.** If the work turns out to touch something
  riskier, move up and say so. Never move down once you've started.
- **A stricter repo rule wins.** If the repo's CLAUDE.md, development docs, or CI ask for
  more (mutation testing before merge, for example), do that.
- **Don't re-run a gate that passed.** If the code hasn't changed since, the result stands.
- **If the user names a tier, use it.** If they ask for a lower tier on risky work, say in
  one sentence what will go unchecked.

## The loop

These steps are for Normal and Risky work. For Small work, make the change, run the check
from the table, and send the short report.

**0 — Find the gates.** Before touching anything, learn what this repo enforces:
`package.json` scripts, `Makefile`, CI workflows, `pyproject.toml`, test config. Don't
*assume* a command works — run it once on a clean tree. Without a baseline you can't
tell what your change broke from what was already broken. If gates are missing or
absent: `references/gauntlet-setup.md`.

**1 — Write the behavior first.** Before code, write down what counts as correct. For
small work that's a few test names. For user-visible behavior it's a Gherkin scenario —
see `references/behavior-specs.md`. If anything is ambiguous, ask *here*, not halfway
through the implementation.

**2 — Watch it fail.** Write the test, run it, and **confirm it fails.** A test that
was never seen red is a test that was never shown to be testing anything. Skipping this
step is where the whole system rots most quietly.

**3 — Write just enough code.** The plainest implementation that turns the test green.
Don't add capability nobody asked for — under this arrangement, untested code is
unproven code.

**4 — Run every gate.** Once, when the work is finished: type check, lint, the full
suite, coverage. While working, run only the tests for what you touched. If a gate comes
up red, fix it, then re-run that gate and whatever the fix affects.

**5 — Run mutation testing (Risky only)** on the modules you changed. This is the only tool that
catches coverage lying to you: a test with no assertions covers a file completely and
kills nothing. Every surviving mutant is real behavior your tests missed — either
strengthen the test or explain in the report why that mutant is harmless.

**6 — Report the evidence** in the format for the tier, below.

## Gates and their blind spots

Every gate is blind to something. Know which is blind to what:

| Gate | Catches | Misses |
|---|---|---|
| Type check | Interface mismatch, null flow | Logic that's wrong but well-typed |
| Lint / format | Style drift, known footguns | Behavior |
| Unit tests | Logic errors | The scenario you didn't write |
| Gherkin / acceptance | Misunderstood requirements | Edge cases |
| Coverage | Code never executed | Code executed but never asserted on |
| Mutation | Weak assertions, fake tests | Scenarios never written at all |
| Integration / E2E | Wrong assumptions between components | Behavior under load |

Read that table for one reason: a green gate does not mean the matching risk is closed.
"Coverage is 95%" says nothing on its own. It says something next to a mutation score.

## Forbidden moves

Each of these clears the gate by lowering it. None happen unless the user explicitly
asks:

- Dropping a coverage or mutation threshold
- `.skip`, `.only`, `xfail`, `@Ignore`, or a test commented out
- `@ts-ignore`, `# type: ignore`, `eslint-disable`, `# noqa`, silencing via `unwrap()`
- Swallowing errors in an empty `catch` / `except: pass`
- Masking a flaky test with retries or `sleep`
- **Bending the test to fit the implementation** — the worst one, see below
- Declaring a surviving mutant "equivalent" without investigating it
- Excluding new code from the coverage config

If a gate is genuinely misconfigured (say, generated code tripping the linter), that's
a finding to report — not a call you make on your own.

## When a test is red

Default reading: **the code is wrong, the test is right.** Before you touch a test,
work out which of these three you're in:

- **The code is broken** → fix the code. Leave the test alone.
- **The test is badly written** (wrong assertion, broken fixture) → fix it and say so
  in the report.
- **The expected behavior genuinely changed** → **ask the user.** This is a product
  decision. Quietly updating the test erases the one signal the human is relying on.

Never resolve the third case by yourself.

## Where gates can't see — stop and ask

Don't proceed on these even with everything green. The failure mode isn't test-shaped,
and the cost of getting it wrong is usually unrecoverable:

- Schema changes, migrations, destructive SQL
- Authentication, authorization, session logic
- Payments, billing, currency and rounding
- Secrets, credentials, security headers, CORS
- Adding a third-party dependency (license and maintenance burden)
- Irreversible operations: deletes, bulk updates, anything touching production
- Architectural drift: a new layer, a new pattern, crossing an existing boundary
- Changing a public API contract

This isn't a permission ritual. It's that the risk genuinely sits outside the gates.

## Report format

The user won't read the code. So the report doesn't describe code — it **presents
evidence.**

For **Small** work, two lines are enough:

```
<What changed, in one sentence.>
Tier: Small — <command> → <summary>
```

For **Normal** and **Risky** work:

```
## What changed
<1-3 sentences at the behavior level. Not a file list. Not code.>

## Gates (tier: <Normal | Risky> — <why>)
typecheck   ✅  <command> → <summary>
lint        ✅  <command> → <summary>
tests       ✅  142 passed / 0 failed  (7 new)
coverage    ✅  91.2%  (threshold 85%, was 90.4%)
mutation    ⚠️  78%  (threshold 75%) — 3 mutants survived   (Normal: "not run, tier Normal")

## Surviving mutants   (Risky only)
<For each: where, why it survived, what you decided.>

## Left to your judgement
<Everything that fell outside the gates. Write "none" if there is none.>
```

If a gate is red, still send the report — don't hide it. A red gate carries
information; a hidden red gate breaks the system.

## References

- `references/gauntlet-setup.md` — When gates are missing, or the repo is new or
  legacy: picking tools per language, setting thresholds, ratcheting them up, wiring
  CI, wrapping untestable legacy code in characterization tests.
- `references/behavior-specs.md` — Gherkin conventions, mapping scenarios to tests,
  and a QA checklist for everything Gherkin can't express.
