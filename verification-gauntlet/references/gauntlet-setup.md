# Setting up the gates

Read this when a repo has no verification infrastructure, or when you're standing one
up from scratch.

## Contents

1. Measure before you install
2. Picking tools per language
3. Thresholds and ratcheting
4. Legacy code: characterization tests
5. Wiring CI
6. The one-command principle

---

## 1. Measure before you install

Never add a gate without measuring the current state first. Dropping an 85% coverage
threshold onto a repo with zero tests turns everything red on the first run, and the
first thing anyone does is switch the gate off. The system dies before it starts.

The order is:

1. Run what exists, save the output — that's your baseline.
2. Set the threshold **just below the current value.** The goal is to pass today and
   never regress tomorrow.
3. Wire the gate into CI.
4. Ratchet the threshold up over time.

The value of a gate isn't the number it displays. It's that it stops a regression the
moment one appears.

## 2. Picking tools per language

Prefer whatever is already installed. A new tool means new maintenance and a new
dependency — if what's there is adequate, leave it alone.

| | Tests | Types | Lint/Format | Coverage | Mutation |
|---|---|---|---|---|---|
| **TS/JS** | Vitest, Jest | `tsc --noEmit` | Biome, ESLint | v8/istanbul | **Stryker** |
| **Python** | pytest | mypy, pyright | Ruff | coverage.py | **mutmut**, cosmic-ray |
| **Swift** | Swift Testing, XCTest | compiler | SwiftLint, swift-format | `swift test --enable-code-coverage` | **muter** |
| **Go** | `go test` | compiler | golangci-lint | `-cover` | **gremlins** |
| **Rust** | `cargo test` | compiler | clippy, fmt | tarpaulin, llvm-cov | **cargo-mutants** |
| **Java/Kotlin** | JUnit 5 | compiler | ktlint, Spotless | JaCoCo | **PIT** |

Acceptance-test layer (Gherkin runners): Cucumber (JS/Java/Ruby), behave or pytest-bdd
(Python), Cucumberish/Quick (Swift), godog (Go).

**Mutation testing is slow.** Don't run it across the whole repo every time. In
practice: locally, only on the files or modules changed in this session; full-repo
sweeps belong in a nightly CI job.

## 3. Thresholds and ratcheting

Reasonable starting values — tune to the repo:

- **Coverage:** 80–90% on new and changed code. Diff coverage is the right way to
  measure this and gives a far better signal than a repo-wide number. For total
  coverage, use baseline minus one point.
- **Mutation score:** 70–80% on modules carrying business logic. Forcing this metric
  onto adapters, DTOs, or config is wasted time — exclude them, but **document in the
  config why each exclusion exists.**
- **Lint and types:** zero tolerance. No middle ground; warnings count as errors.
- **Flaky tests:** zero tolerance. An unstable test isn't a gate, it's noise, and it
  erodes trust in every other gate. Fix it or delete it.

**Ratcheting** means thresholds only ever move up. When coverage clears the baseline,
raise the threshold to meet it. Automating this is possible but manual works fine —
what matters is that it's one-directional.

## 4. Legacy code: characterization tests

If you need to change code that can't be tested, first build a net around it: a
**characterization test.** It doesn't assert the code is *correct*. It freezes what the
code *currently does*.

The method:

1. Call the existing function with realistic inputs and assert the output exactly as
   it comes out — without judging whether it's right.
2. Vary the inputs until you've fenced in the behavior envelope.
3. Now refactor. If a test goes red, you changed behavior.
4. *After* the refactor, if the behavior itself is wrong, handle that as separate work.

**Never combine those two jobs in one change.** Once behavior-preserving refactoring
and behavior-changing fixes are mixed, you can no longer tell which test is protecting
what, and the net stops being a net.

## 5. Wiring CI

Locally, gates are advice. In CI they're binding. A gate that isn't in CI is a gate
that eventually gets forgotten.

- Fast gates on every push: format, lint, types, unit tests.
- Slow gates on PR or nightly: integration, E2E, full-repo mutation.
- Red CI blocks the merge. No exceptions — if there's an override mechanism, there's
  no gate.

Pre-commit hooks are useful but don't count as gates; they're skippable with
`--no-verify`. Use them for fast feedback, not for assurance.

## 6. The one-command principle

Have a single command that runs every gate and does exactly what CI does:

```
make verify      # or: pnpm verify / just verify
```

Two benefits: the agent never has to guess which command to run, and the whole class of
"but it passed locally" problems disappears. The command should stop at the first red
and say plainly which gate fell.

Document that command and any repo-specific gotchas in CLAUDE.md — but only that. The
details of the gates belong in this file.
