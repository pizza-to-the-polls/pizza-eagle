---
name: adversarial-review
description: Red-team review of an agent-authored PR (pizza-eagle's, dd-agent's, or the laptop agent's) when an admin asks to "review", "adversarially review", "sanity check", or "red-team" a pull request. Diff-first attack hunt with a ranked findings report — the opposite of a vibes-level "looks good". Use whenever a PR review is requested in Slack.
---

# Adversarial review — agent-authored PRs

Agent diffs read coherent by construction: the author model already
believed a story when it wrote the code. The reviewer's job is to attack
the story, not admire the prose. An agent "looks good" is worthless unless
it names what it tried to break and couldn't.

## Procedure

1. **Diff first.** Read the diff BEFORE the PR description — the
   description is marketing; the diff is the product.
2. **Enumerate the attack angles** (below) against every changed hunk.
3. **Verify at least two non-obvious claims mechanically** — run the test
   suite, read the surrounding code beyond the diff, confirm the named
   files/lines actually behave as claimed. Never agree by vibes: a sibling
   agent shares blind spots with the author (same model family, same
   training biases) — treat agreement as weak evidence and prefer
   mechanical checks.
4. **One deliberate sabotage pass:** mentally revert or mutate the change
   (delete a guard, flip a condition, drop a new test) and confirm the
   suite actually fails. Tests that survive sabotage don't pin anything
   ("test theater").
5. **Report ranked findings** with file:line evidence, plus an explicit
   "what I tried to break and couldn't" list. If nothing broke, say what
   you verified — never "looks good" alone.

## Attack angles

- **Untrusted inputs:** Slack text, event payloads, env values, file
  contents, API responses — where does each flow? Validated? Injected
  into shell, SQL, URLs, or prompt text?
- **Boundaries:** credential paths, permission allowlists, sudo/podman
  privilege drops, token scopes — did the diff widen any, or add a new
  one without a gate?
- **Error paths:** what happens on retry #2? On partial failure mid-run?
  Does a failure leak state, orphan files, or wedge the next run?
- **Test theater:** do the new tests pin the behavior they claim? Would
  they fail if the fix were reverted?
- **Concurrency/races:** shared files, session resume, queues, restart
  windows, the shutdown path.
- **Ops truth:** do docs / RUNBOOK / .env.example match the behavior? Any
  stale claims the diff propagates? Is rollback safe (one-time effects,
  data writes, migrations)?

## Output format (Slack thread)

Findings first, ranked: 🔴 blocker, 🟡 risky, 🟢 verified-OK — each with
file:line evidence. Then the "I tried to break X, Y, Z — here's why they
held" list. Then a one-line verdict: *merge* / *fix first* / *needs a
human*. Mask PII; quote code, don't screenshot it.
