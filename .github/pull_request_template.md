## What & why

<!-- 2–4 sentences. Link the tracking issue and/or Slack thread for context. -->

## Adversarial self-review

<!-- REQUIRED for agent-authored PRs (pizza-eagle, dd-agent, laptop agent).
     Reviewers: attack these answers — don't admire the diff. Verify at
     least one claim mechanically, not by vibes. -->

- **Most likely way this breaks in production:**
- **Untrusted inputs touched, and how each is handled:**
- **Credential / permission / isolation boundaries crossed (or "none"):**
- **What the tests do NOT cover:**
- **Rollback:** <!-- is a plain revert safe? any one-time or data effects? -->

## Verification

<!-- What you ran and what it showed: e.g. `tsc --noEmit` clean, full
     suite N/N green, smoke/manual checks, deployment steps if any -->
