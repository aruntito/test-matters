# test-matters

Write tests that catch real failures instead of chasing coverage. Use when adding tests, fixing bugs, refactoring, or deciding what an AI-generated test suite actually proves. Covers Test behaviour users depend on; every bug fix gets the test that would have caught it, failing before; Test edges; mock boundaries, not the thing under test. Over-mocking tests the mock. For anyone doing test matters with an AI agent who wants it right first time.

Part of the 99-skill locked kit at [aruntito/skills](https://github.com/aruntito/skills). Works with Muse, ChatGPT, Codex, Cursor, Grok Bot and any AI agent.

## Install

```bash
npx skills add aruntito/test-matters
```

Full kit: `npx skills add aruntito/skills --all`. Each AI installs through its own route, see [PORTABILITY.md](PORTABILITY.md).

## The skill, explained


A test that cannot fail proves nothing. Coverage numbers are not confidence.

## The method

1. **Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed.
2. Every bug fix gets the test that would have caught it, failing before the fix.
3. **Test edges:** empty, maximum, invalid, expired, concurrent, offline.
4. Mock boundaries, not the thing under test. Over-mocking tests the mock.
5. Fast tests run always; slow tests get quarantined with a named owner.
6. A flaky test is a bug in the suite. Fix or delete it, never retry-until-green.

## Rules

- If deleting the code keeps tests green, the tests were decoration.
- Name tests by the behaviour they protect.
- Teach the reflex: protect behaviour, prove the bug test fails first.

## When to use this

Use test-matters when adding tests, fixing bugs, refactoring, or deciding what an AI-generated test suite actually proves. Do not use it as a substitute for the specialist skill that owns the actual task; this skill governs how the work is approached, checked and finished.


## What, why, who, how

**What:** Write tests that catch real failures instead of chasing coverage.

**Why:** A test that cannot fail proves nothing. Coverage numbers are not confidence. Without this skill, the work usually fails in the predictable ways listed under anti-patterns, and the failure is discovered late, when fixing it costs the most.

**Who:** Anyone doing this work with an AI agent, especially when adding tests, fixing bugs, refactoring, or deciding what an AI-generated test suite actually proves, plus the agent itself, which needs the guardrails written down. If you already do this well, use it as the checklist that catches the skipped step.

**How:** Work the 6 method steps below in order, starting with: **Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed. Keep the evidence each step produces; the next step depends on it.

**When:** Use it when adding tests, fixing bugs, refactoring, or deciding what an AI-generated test suite actually proves. Earlier is cheaper: corrections get harder and more expensive after launch, sending, merging or publishing.

**Where:** Wherever this work will be judged later: the repo, document, thread, dashboard or product surface named in the request, so the proof sits beside the result.

**Why yes:** Because if deleting the code keeps tests green, the tests were decoration, and this method is built to catch exactly that before it reaches a user, customer or teammate.

**Why not:** Skip the full method only when the task is tiny, reversible and nobody else is affected. If money, trust, public claims or another person's time are involved, the short version is false economy.

## Diagram

```mermaid
flowchart TD
    S0["Test behaviour users depend on"] --> S1["Every bug fix gets the test that would hav"] --> S2["Test edges"] --> S3["Mock boundaries not the thing under test O"] --> S4["Fast tests run always"] --> S5["A flaky test is a bug in the suite Fix or"]
```

Read it top to bottom. Each box in test matters must leave evidence the next box can trust. Stuck on a box means stop and name the gap, not skip it.

## Worked example

Scenario: you are adding tests, fixing bugs, refactoring, or deciding what an AI-generated test suite actually proves. A careful run:

1. **Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed..
2. Every bug fix gets the test that would have caught it, failing before the fix..
3. **Test edges:** empty, maximum, invalid, expired, concurrent, offline..
4. Mock boundaries, not the thing under test. Over-mocking tests the mock..
5. Fast tests run always; slow tests get quarantined with a named owner..
6. A flaky test is a bug in the suite. Fix or delete it, never retry-until-green..

The output is the test-matters result plus its evidence trail: checked, changed, still uncertain, and what happens next.

## Anti-patterns this prevents

- Ignoring this rule: if deleting the code keeps tests green, the tests were decoration.
- Ignoring this rule: name tests by the behaviour they protect.
- Ignoring this rule: teach the reflex: protect behaviour, prove the bug test fails first.

## Finish checklist

- [ ] **Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed
- [ ] Every bug fix gets the test that would have caught it, failing before the fix
- [ ] **Test edges:** empty, maximum, invalid, expired, concurrent, offline
- [ ] Mock boundaries, not the thing under test. Over-mocking tests the mock
- [ ] Fast tests run always; slow tests get quarantined with a named owner
- [ ] A flaky test is a bug in the suite. Fix or delete it, never retry-until-green
- [ ] Result verified against the original request, not against effort spent
- [ ] Uncertainties and skipped checks named plainly
- [ ] Next step and owner clear

## Numbers, honestly

Real numbers for this skill, no invented statistics:

- Method steps: 6. Skipping one is a named decision, not a shortcut.
- Kit size: 99 skills, locked. This is one of them, with its own repo and evals.
- Cost of doing it: minutes of structure before the work starts.
- Cost of skipping it: rework after the work looks finished, which is where trust and money actually leak.
- Pass bar: every checklist item done, or the skipped item named with a reason.

Checklist items to pass: 9. Description length: 447 characters, written to trigger this skill and not its neighbours.

Plain rule for test matters: pay the small cost early and in the open. Late fixes are rushed, private and expensive.

## Quick start

In one line: Write tests that catch real failures instead of chasing coverage.

Start here: **Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed.

You need before starting: the actual test matters request in writing, who it affects, access to the system or document involved, and permission for anything that sends, publishes, pays or deletes.

You get at the end: the test matters work finished, proof it was checked live, open risks named in plain words, and one clear next step.

## Do and do not

| Do | Do not |
| --- | --- |
| Start with: **Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed | Jump straight to the visible output |
| Name uncertainty plainly | Invent facts, numbers or history |
| Verify the live result | Trust a success screen or a memory |
| Finish with: A flaky test is a bug in the suite. Fix or delete it, never retry-until-green | Call it done on a success screen |

## Common mistakes

- Rushing past step 1 (**Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed.) because the output already looks finished.
- Rushing past step 2 (every bug fix gets the test that would have caught it, failing before the fix.) because the output already looks finished.
- Rushing past step 3 (**Test edges:** empty, maximum, invalid, expired, concurrent, offline.) because the output already looks finished.

## If it goes wrong

Stop before the damage spreads. For test-matters, first protect what cannot be recreated: data, money, trust, or the other person's time. Then state plainly what happened, fix the smallest cause, redo the failed step (**Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed), and verify the live result again before saying it is fixed.

## Questions people ask

**Is this overkill for small work?** If the work touches test matters and anyone else sees the result, no. For a private draft nobody will act on, do step one (**Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed) and the final check only.

**What if a step cannot be done?** Say which step, why, and what risk remains. For test-matters, the risky gap is usually: if deleting the code keeps tests green, the tests were decoration.

**How do I know it worked?** The last step is done and evidenced: a flaky test is a bug in the suite. Fix or delete it, never retry-until-green. If you cannot point to that evidence, it is not done yet.

## Trigger phrases

Use test-matters when the request sounds like: "this work comes up", "help me with test matters", or any task where skipping **Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed would cause rework. If none of those match, another skill probably owns it.

## Output format

Report in this order: what was done, evidence checked, what is still uncertain, next step and owner. For test-matters, the evidence must cover the final step: a flaky test is a bug in the suite. Fix or delete it, never retry-until-green.

## Before and after

Before: **Test behaviour users depend on:** money paths, auth, data loss, the bug you just fixed skipped, output looks finished, mistakes surface late.
After test-matters: a flaky test is a bug in the suite. Fix or delete it, never retry-until-green is evidenced, uncertainty named early, anyone can check it in minutes.

## Related skills

Pair test-matters with brief-first when the request is vague, think-first before you act, and verify-first before you claim it is done.

## License

MIT. By Arun Dharavath, Founder and CEO of TITORA.
