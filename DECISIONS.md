# Kharcha – Decision Log

Last updated: 2026-12-17 (session 2). Nothing is silently overwritten; superseded wording is kept in "History". "Owner" = stated or confirmed by you.

## APPROVED
| ID | Decision | Context / reasoning | Consequences |
|---|---|---|---|
| D-001 | No authentication / login | Security, simplicity | No identity: no sync, no account-based support |
| D-002 | All data on device; no cloud DB, no backend | Security, minimal cost | Data loss if phone lost unless export exists (FR-13); no telemetry |
| D-003 | MVP: minimal cost, no profiling, no remote database, no networking. **Clarified 2026-12-17:** local on-device database is allowed (Q1); no user accounts or profile, only parsing of SMS data (Q2); no analytics | Owner's MVP rules | App declares no INTERNET permission (D-015) |
| D-004 | Publish on Play Store and App Store; **Android is first priority**, iOS later (see D-014) | Owner goal | Android-only MVP |
| D-005 | Dashboard + Transactions tabs; swipe gestures for easy classification or edit; manual add; first-launch local-data explanation | Owner UX | FR-02, FR-07 to FR-12. Which swipe does what is still open (Q3) |
| D-008 | **Build the MVP first; do not apply for the Play SMS exception yet.** (Revised 2026-12-17; see History) | Owner wants to prove the product before the policy process | **Flag:** Play requires the Permissions Declaration as soon as a bundle with SMS permission is uploaded, even to internal or closed test tracks, with review that can take several weeks. So the application cannot wait until after a Play launch. Until then test via sideloaded APK (or a build without SMS permission). See D-007, D-016 |
| D-009 | SMS parsing only; no workarounds (no notification listener, accessibility, etc.) | Policy forbids deriving SMS data other ways; owner confirmed | If Google refuses the exception, automation is lost, not worked around |
| D-010 | Extract only the required fields from financial SMS and store them **encrypted**; discard OTP, promo and personal SMS. Raw SMS body is not stored (the earlier "masked snippet" idea is dropped) | Privacy, policy, smaller breach impact | No "view original SMS" |
| D-011 | **No ads. One-time paid app purchase before install (paid app on Google Play).** | Owner monetization choice | See "D-011 notes" below |
| D-012 | No lending, credit or investment referral revenue (implied by D-011 "only one-time purchase"; **confirm**) | Trust wedge | Forgoes incumbents' main revenue |
| D-013 | No bank linking. Account totals ("total money in account") are calculated from SMS data | Owner | Balance accuracy depends on SMS content (D-018, FR-15) |
| D-014 | Android first; iOS deferred. In plain terms: iPhones do not allow any app to read SMS, so an iPhone version would need a different capture method; we decide that only after Android works | Owner: Android priority | No iOS work in MVP |
| D-015 | "No INTERNET permission" is a deliberate, verifiable feature | Trust | Any future online feature needs a new decision |
| D-019 | All non-functional requirements NFR-01 to NFR-09 accepted | Owner | Performance numbers are targets, not measured facts |

### D-011 notes (paid upfront)
- History: originally proposed as "Pro unlock via Play Billing"; owner chose an upfront-paid app on 2026-12-17. The "Pro gating" idea is removed from PLAN.md.
- A paid app needs no in-app billing, so it is compatible with a no-INTERNET app (my inference, not verified in a test).
- Google Play fact: once an app has been offered free it cannot be changed to paid; you would need a new package name. Decide before first publish. Source in COMPLIANCE.md.
- Requires a Play payments profile; India merchants must complete BillDesk verification; GST applies (prices include tax). See COMPLIANCE.md.
- Risks (hypotheses): no free trial, no reviews at launch, and low willingness to pay upfront for a finance tracker when competitors are free. Mitigation ideas in IDEAS_BACKLOG (promo codes, E-04).

## DEFERRED
| ID | Decision | Notes |
|---|---|---|
| D-007 | Pursue the Play "SMS-based money management" exception | Owner: not chasing now. Becomes mandatory the moment a bundle with SMS permission is uploaded to any Play track (D-008) |
| (iOS) | iOS capture method | Part of D-014 |

## UNDER_RESEARCH
| ID | Decision | Notes |
|---|---|---|
| D-006 | React Native vs Flutter | Owner: depends on architecture design brainstorming (next session topic). Both need native Kotlin for the SMS receiver |

## PROPOSED (needs owner confirmation)
| ID | Proposal | Reasoning |
|---|---|---|
| D-016 | Two build variants: `full` (SMS permission, sideload/own devices until declared) and `manual` (no SMS permission, safe for Play test tracks) | Lets you test on Play before the declaration is approved |
| D-017 | Bank coverage in tiers: generic parser + Review queue for unknown formats; named bank templates added by priority | "All Indian banks" cannot be verified at launch; see tension below |
| D-018 | Account balance = latest balance reported in SMS when present, else user-entered opening balance plus parsed transactions | Pure summation drifts without a starting point |

## REJECTED
| ID | Item | Reason |
|---|---|---|
| D-013 (part) | Bank / Account Aggregator linking | Owner |
| D-011 (part) | Ads, including a separate ad-supported lite app | Owner |

## History (superseded wording)
- D-008 originally (2026-12-17, session 1): "Apply for the Play SMS exception AND make the app fully usable without SMS permission." Owner revised the sequencing: MVP first, application later. The "usable without permission" part is kept as FR-03 (PROPOSED).

## Contradictions and tensions flagged
1. **MVP-first vs Play-first:** you can build and test the MVP freely, but any Play upload with SMS permission triggers the declaration review. Plan the declaration before the first Play upload.
2. **"All Indian banks" vs testable acceptance:** no parser launches with 100% coverage. Proposed D-017.
3. **Paid upfront vs growth:** no trial or reviews at launch, and the free-to-paid change is not allowed later.
4. **Q2 "only parsing" vs FR-11 "remember my choice":** FR-11 learns merchant→category rules on-device. Please confirm this is allowed.
5. **Earlier tensions** (no backend vs scalable revenue; no telemetry vs measuring validation; no remote parser updates) still stand.
