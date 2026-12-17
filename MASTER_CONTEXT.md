# Kharcha – Master Context

Idea tier: T2 · Sophistication: S2 (moderate consumer app; platform-policy and finance-adjacent risk) · Last updated: 2026-12-17

## Product vision
Kharcha is a personal expense manager that turns bank and payment SMS alerts into an organised, easy-to-classify transaction list, with manual entry as a first-class alternative and a dashboard that is easy to read. [stated by owner]

## Core value proposition (working statement, PROPOSED)
"Classify your spending in seconds, with nothing leaving your phone." Two parts: (1) speed and ease of classification, (2) verifiable on-device privacy.

## Target audience
- Owner decision: no target user profile defined yet. [stated]
- Working hypothesis (not validated, PROPOSED): Android users in India who already receive bank/UPI SMS alerts and are uneasy about sharing SMS or bank logins with cloud-based apps.

## Business objectives
- Publish on Google Play first, App Store second. [stated]
- Eventually earn revenue through ads or pricing. [stated; model undecided, see PLAN.md]
- MVP at minimal cost. [stated]

## Current status (2026-12-17)
- Pre-development. No code, no validated user evidence, no declared Play Console SMS permission yet.
- Framework undecided: React Native vs Flutter. [stated]
- GitHub repo: owner says one is "linked", but no URL was supplied in the session. Files were generated locally and not pushed (see sessions/2026-12-17-session-01.md).

## Owner-stated constraints (APPROVED)
1. No authentication / login.
2. All data stored on the phone only; no cloud database, no backend servers.
3. MVP: minimal cost, no profiling, no "database call", no networking.
4. Dashboard tab (charts, accounts, money) + Transactions tab (edit, delete, swipe left/right to classify into predefined groups).
5. Manual transaction add and delete.
6. First-launch / SMS-permission screen explains that all data stays local.

## Interpretations I made of the constraints (CONFIRM, see Open Questions)
- "No database call" = no remote database. An on-device database (e.g. SQLite) is assumed acceptable.
- "No profiling" = no user accounts/demographic profile and no behavioural analytics or ad profiling. On-device auto-classification from the user's own corrections is assumed acceptable.
- "No networking" = the app declares no INTERNET permission in the MVP. This conflicts with ads (see DECISIONS D-011).

## Key risks (detail in MARKET_RESEARCH.md and COMPLIANCE.md)
1. Google Play restricts SMS permissions; an expense tracker that is not the default SMS app depends on a temporary, reviewed exception.
2. Privacy-first on-device SMS trackers are already numerous; privacy alone is not a moat.
3. "No networking" blocks ads, telemetry and remote parser updates.
4. iOS cannot read SMS directly.

## Open questions
See the end of PRODUCT_REQUIREMENTS.md and sessions/2026-12-17-session-01.md.
