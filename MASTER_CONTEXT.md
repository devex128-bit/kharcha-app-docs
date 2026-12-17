# Kharcha – Master Context

Idea tier: T2 · Sophistication: S2 (moderate consumer app; platform-policy and finance-adjacent risk) · Last updated: 2026-12-17 (session 2)

## Product vision
Kharcha is a personal expense manager that turns bank and payment SMS alerts into an organised, easy-to-classify transaction list, with manual entry as a first-class alternative and a dashboard that is easy to read. [stated by owner]

## Core value proposition (working statement, PROPOSED)
"Classify your spending in seconds, with nothing leaving your phone." Two parts: (1) speed and ease of classification, (2) verifiable on-device privacy.

## Target audience
- Owner decision: no target user profile defined yet. [stated]
- Working hypothesis (not validated, PROPOSED): Android users in India who already receive bank/UPI SMS alerts and are uneasy about sharing SMS or bank logins with cloud-based apps.

## Business objectives
- Publish on Google Play first, App Store second. [stated]
- Revenue: **one-time paid app purchase, no ads** [OWNER, D-011].
- Support all Indian banks, credit cards and online transactions; show total money per account from SMS data. [OWNER]
- MVP at minimal cost. [stated]

## Current status (2026-12-17)
- Pre-development. No code, no validated user evidence, no Play SMS declaration yet.
- Owner plan: build the MVP first, apply for the Play SMS exception later [D-008]. Play requires the declaration at the first upload of any bundle with SMS permission, so it must be prepared before any Play upload.
- Framework undecided; depends on architecture design brainstorming (next session). [OWNER]
- GitHub repo: https://github.com/devex128-bit/kharcha-app-docs. Claude has no credentials to push; owner must commit the files (see sessions).

## Owner-stated constraints (APPROVED)
1. No authentication / login.
2. All data stored on the phone only; no cloud database, no backend servers.
3. MVP: minimal cost, no profiling, no "database call", no networking.
4. Dashboard tab (charts, accounts, money) + Transactions tab (edit, delete, swipe left/right to classify into predefined groups).
5. Manual transaction add and delete.
6. First-launch / SMS-permission screen explains that all data stays local.

## Resolved interpretations (confirmed 2026-12-17)
- "No database call" = no remote database; on-device database is allowed.
- "No profiling" = no user accounts, no analytics; only parsing of SMS data.
- Extracted fields only, stored encrypted; no raw SMS body.
- No hard minimum Android version.

## Key risks (detail in MARKET_RESEARCH.md and COMPLIANCE.md)
1. Google Play restricts SMS permissions; a non-default SMS app depends on a temporary, reviewed exception, and the declaration is triggered by the first Play upload (even test tracks) with SMS permission.
2. Privacy-first on-device SMS trackers are already numerous; privacy alone is not a moat.
3. Paid upfront with no trial or reviews at launch; a free app cannot later become paid.
4. iOS cannot read SMS directly.

## Open questions
See PRODUCT_REQUIREMENTS.md section 7.
