# T-Mobile `**004*` Conditional Call Forwarding — Silent-Failure Analysis

A technical writeup investigating why T-Mobile's combined conditional call forwarding code (`**004*`) reports cosmetic success on the iPhone dialer but fails to actually register all three forwarding rules on certain accounts.

**Read it here:** https://rkazda.github.io/tmobile-ccf-analysis/

Covers:

- What `**004*` actually is at the GSM/3GPP protocol level
- The two distinct failure modes — **Pattern A** (MMTel/HSS supplementary-service entitlement gap) and **Pattern B** (network-side rejection of the combined transaction even when all three legs are entitled)
- How to diagnose which pattern a given line has
- Per-pattern fix paths — Engineering-tier escalation and SIM-swap for Pattern A; per-leg triple workaround for Pattern B
- Implications for any app that relies on conditional call forwarding for onboarding

Sources include public ETSI/3GPP specifications, T-Mobile community forum reports, and personal account testing (including a fresh AT&T-to-T-Mobile port-in observed in April 2026).
