# skills

Agent skills I use across my projects. Install any of them with one command.

```bash
npx skills add meke-ops/skills
```

That drops you into a picker — choose the skills you want and the agents to install them into (Claude Code, Cursor, Codex, OpenCode, and others).

```bash
# See what's in here without installing
npx skills add meke-ops/skills --list

# Install one specific skill
npx skills add meke-ops/skills --skill verification-gauntlet

# Install globally, for every project on this machine
npx skills add meke-ops/skills --skill verification-gauntlet -g -a claude-code -y
```

---

## verification-gauntlet

**Verification-gated development.** A programmer with sixty years at the keyboard described his method: he doesn't read the code his agents write at all. Instead he surrounds them with constraints — tests, Gherkin specs, QA procedures, quality metrics, mutation testing, coverage — and trusts the output because it had to survive all of them.

You cannot get the productivity of an agent while keeping a human review bottleneck in front of every change. But if nobody reads the code, the confidence that used to come from reading it has to come from somewhere. It comes from gates.

This skill makes the agent treat "done" as something it has to prove:

- **Evidence, not claims.** Every completion report carries real command output. "Tests pass" is a claim; test output is evidence.
- **Red before green.** A test never seen failing was never shown to test anything. Watching it fail is a required step.
- **Mutation testing, not just coverage.** A test with no assertions covers a file completely and kills nothing. The mutation score is what keeps coverage honest.
- **Gates never get lowered.** No dropped thresholds, no `.skip`, no `@ts-ignore`, no retries papering over a flaky test.
- **The test doesn't bend to the code.** If expected behavior genuinely changed, that's a product decision and it comes back to you.
- **Blind spots are named.** Migrations, authorization, payments, secrets, irreversible operations, architectural drift — green tests prove nothing here, so the agent stops and asks.

```
skills/verification-gauntlet/
├── SKILL.md                        the discipline, the loop, the report format
└── references/
    ├── gauntlet-setup.md           standing up gates: tools per language,
    │                               thresholds, ratcheting, CI, legacy code
    └── behavior-specs.md           Gherkin conventions, mapping specs to tests,
                                    the QA checklist for what specs can't express
```

Only `SKILL.md` enters context when the skill triggers — the references load on demand, so a typo fix doesn't pay for mutation-testing documentation.

### The report you get back

```
## What changed
Transfers below the minimum are now rejected before hitting the ledger.

## Gates
typecheck   ✅  tsc --noEmit → clean
lint        ✅  biome check → 0 errors
tests       ✅  142 passed / 0 failed  (7 new)
coverage    ✅  91.2%  (threshold 85%, was 90.4%)
mutation    ⚠️  78%  (threshold 75%) — 3 mutants survived

## Surviving mutants
transfer.ts:44 — boundary flip on `<=` survives; the equality case is
covered by the schema validator upstream, so behavior is unchanged.

## Left to your judgement
Concurrent transfers from the same account aren't covered — no idempotency
key exists yet, and adding one changes the public API contract.
```

### Tuning it

The thresholds aren't sacred. Starting values live in `references/gauntlet-setup.md` — 80–90% coverage on changed code, 70–80% mutation score on business logic. Adjust to your repo.

If you have a single command that runs every gate (`make verify`, `pnpm verify`), put it in your `CLAUDE.md`. The agent will find it, and the entire "but it passed locally" class of problems disappears.

### Caveats

Constraints catch what constraints are shaped to catch. This approach is strong on regressions and weak on things no test asserts: security posture, dependency choices, architecture quietly drifting somewhere you'd hate. The skill routes those categories back to you instead of pretending the gates cover them — but that routing is a judgement call the agent makes, and it's the part worth watching early.

Mutation testing is genuinely slow. The skill scopes it to changed modules for that reason; full-repo sweeps belong in nightly CI.

---

## License

MIT
