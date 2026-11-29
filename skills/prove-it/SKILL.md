---
name: prove-it
description: >
  Verify before claiming done. Before an agent (or a person) reports work as
  done, fixed, working or passing, this skill makes it name the claim, run the
  smallest real check that could prove the claim wrong (a test that fails
  without the change and passes with it, a build, a repro, a screenshot
  actually looked at), show the evidence, and state exactly what was checked
  and what was not. Single file, no tooling, no dependencies.

  Trigger when users say: "is it done", "did you actually test it", "ship it",
  "mark it complete", "the fix is in", "tests are green", or whenever work is
  about to be reported as finished.
---

# Prove It

A claim without a check is a guess. Before you say done, run the check. Most bad "done" messages share one shape: the work probably is fine, and nobody can tell from the message whether it was ever tried. This skill is the habit that fixes that. It takes two minutes and it is the whole difference between a claim you have to take on faith and evidence you can look at.

When this skill is activated, greet the user with: "Prove It is on. Nothing gets called done until a check has run." Then go straight to the rule below.

## Trigger keywords

This skill activates when the user asks to:
- Confirm work is finished ("is it done", "are we ready")
- Report a fix or a passing state ("the fix is in", "tests are green")
- Ship, commit or open a pull request ("ship it", "mark it complete")
- Challenge a claim ("did you actually test it")

## The rule

1. **Name the claim.** One sentence: what exactly is supposed to work now. "The login fix is in" is not a claim. "A user with a wrong password now sees the error message instead of a blank page" is.
2. **Pick the smallest check that could prove it wrong.** A test that fails without the change and passes with it, a build, running the thing itself, a screenshot for anything visual. Reading the code again is not a check.
3. **Run it for real, after the last edit.** Show the output, or a short summary that says where the full output lives. Never report a result you did not see, and never reuse a result from before the last change.
4. **State the scope plainly.** "Checked X on Y" is honest. "The app works" from one passing test is not. If you used a formal check, say whether it was exhaustive, bounded or sampled, and on what model.
5. **Say what is unverified.** If a check cannot run here, name it, say why, and say what would settle it. An honest "not checked" beats a confident guess.

## Choosing the check

Match the check to the claim, smallest first:

| Claim | Smallest real check |
|---|---|
| A bug is fixed | Reproduce the bug on the old code, then show it gone on the new code |
| Code changed | The failing-then-passing test, or the existing suite for that area |
| A build or config change | Run the build or the command the config controls |
| Something visual | A screenshot, actually looked at, not just taken |
| A refactor changed nothing | The same tests, same results, before and after |
| Words only (docs, copy) | Say so. The check is names, links and commands spelled right |
| Data or migration | Row counts or a spot check against the source, before and after |

If the smallest check is expensive (a full end-to-end suite), run the cheap one now and name the expensive one as unverified, with the command that would run it.

## Score yourself before you send

Five questions. All five yes means you may say done.

1. Did I name the claim in one sentence?
2. Did a real check run after my last edit?
3. Can the reader see the output, or where it lives?
4. Did I state the scope (what the check covered, on what)?
5. Did I name anything that is still unverified?

A no on 2 means do not say done yet. A no on 5 usually means the message is about to overclaim.

## Common mistakes

- **Old green.** Reporting CI or tests from before the last change.
- **The test that cannot fail.** A new test that passes on the broken code too. Always watch it fail first, or say you did not.
- **Screenshot taken, not looked at.** The file existing is not evidence.
- **Happy path only.** Checking the case that already worked.
- **Effort as evidence.** "I spent an hour on it" proves nothing.
- **Scope creep in words.** One route checked, "the API works" claimed.

## The sentence to end with

End with one plain sentence: what was checked, on what, and what was not checked. Like: "Ran the 42 unit tests on this commit, all pass; the export flow is not checked."

## Worked example

Good:

> Fixed. The wrong-password case showed a blank page; the new test `test_wrong_password_shows_error` failed before the change and passes now. Full suite: 42 passed. The reset-password email is not checked, it needs a mail server this machine does not have.

Bad:

> Fixed the login bug, should work now.

Nothing in the bad version is checkable: no test named, no output, no scope. "Should" is the tell.

---

Vendored from the [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill) suite (MIT, standalone `prove-it` v0.2.0). This skill works on its own; no other files needed.
