# T-Mobile `**004*` Conditional Call Forwarding — Silent-Failure Analysis

A technical writeup investigating why T-Mobile's combined conditional call forwarding code (`**004*`) reports cosmetic success on the iPhone dialer but fails to actually register all three forwarding rules on certain accounts.

**Read it here:** https://rkazda.github.io/tmobile-ccf-analysis/

Covers:

- What `**004*` actually is at the GSM/3GPP protocol level
- Why some T-Mobile accounts work and others don't (MMTel/HSS supplementary-service entitlement gaps)
- How to diagnose which forwarding leg is failing on a specific line
- Two paths to actually get it fixed — Engineering-tier escalation and SIM-swap workaround
- Implications for any app that relies on conditional call forwarding for onboarding

Sources include public ETSI/3GPP specifications, T-Mobile community forum reports, and personal account testing.
