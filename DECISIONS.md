# Kharcha – Decision Log

Last updated: 2026-12-17. Newest first within each status group. Nothing is silently overwritten; superseded items stay with their history.

## APPROVED (stated by owner)
| ID | Date recorded | Decision | Context / reasoning | Consequences |
|---|---|---|---|---|
| D-001 | 2026-12-17 (stated earlier) | No authentication / login | Owner motive: security and simplicity | No user identity: no sync, no server-side entitlement, no account-based support |
| D-002 | 2026-12-17 (stated earlier) | All data on device only; no cloud DB, no backend | Security and minimal cost | Data lost if phone lost unless export exists (see FR-13); no telemetry |
| D-003 | 2026-12-17 | MVP constraints: minimal cost, no profiling, no database call, no networking | Owner's MVP rules | Interpretations in MASTER_CONTEXT; conflicts with ads (D-011) |
| D-004 | 2026-12-17 | Publish on Play Store and App Store; Play Store primary | Owner goal | Android first; iOS capture method differs (D-014) |
| D-005 | 2026-12-17 (stated earlier) | Dashboard + Transactions tabs; swipe classify; manual add; first-launch local-data explanation | Owner UX | See PRODUCT_REQUIREMENTS FR-02, FR-07 to FR-12 |

## UNDER_RESEARCH
| ID | Decision needed | Notes |
|---|---|---|
| D-006 | React Native vs Flutter | Owner undecided. Both need a native Android (Kotlin) component for the SMS receiver and background work. Recommendation deferred until the Phase 0 spike (PLAN.md). |
| D-007 | Whether Google Play will grant the "SMS-based money management" exception | Cannot be known until a Permissions Declaration is reviewed. See COMPLIANCE.md. |

## PROPOSED (needs owner confirmation)
| ID | Proposal | Alternatives considered | Reasoning | Consequences |
|---|---|---|---|---|
| D-008 | Apply for the Play "SMS-based money management" exception AND make the app fully usable without SMS permission | (a) Become default SMS app (heavy, unattractive); (b) skip SMS, manual only; (c) workarounds via notification listener | (a) is a different product; (b) drops your core idea; (c) violates the policy against deriving SMS data by other methods | Approval is uncertain; fallback paths required (share/paste, CSV import, manual) |
| D-009 | Never use notification listener / accessibility / other APIs to obtain SMS data | Workaround capture | Play policy bars alternative methods to derive SMS-attributed data | Reduces automation if exception is refused |
| D-010 | Persist only extracted fields (plus optional masked snippet); discard OTP, promo and personal SMS | Store full SMS | Policy (budgeting apps may not share non-financial SMS), privacy, smaller breach impact | "View original" is limited |
| D-011 | Monetise by paid features (one-time or subscription via Google Play Billing); no ads in MVP; ads only considered for a separate no-SMS variant, if ever | Ads in main app; freemium with ads; lending referrals | Ad SDKs need INTERNET and collect device data, contradicting D-003 and the privacy wedge; SMS data may not be sold or shared; lending referrals recreate what users distrust in incumbents | Slower, smaller revenue; consistent brand. Whether Play Billing is compatible with a no-INTERNET manifest is UNVERIFIED |
| D-012 | No lending, credit or investment referral features | Cross-sell like Money View/Axio | Trust wedge; avoids separate regulation | Forgoes the most common competitor revenue |
| D-013 | No Account Aggregator / bank linking in MVP | AA integration | Needs networking, partners and regulatory onboarding; outside constraints | Capture limited to SMS and manual |
| D-014 | iOS: defer to Phase 3; capture via a user-installed Shortcuts automation, otherwise manual | Wait for SMS API (none exists) | iOS apps cannot read SMS; competitors use Shortcuts; iOS is ~6–7.5% of India | iOS version is a different, smaller experience |
| D-015 | Verifiable "no INTERNET permission" as a trust feature | Promise-only privacy | Checkable by users and reviewers | Rules out any online feature without a new decision |

## REJECTED
None yet.

## DEFERRED
- Multi-language UI, bill reminders, budgets and others: see IDEAS_BACKLOG.md.

## Contradictions and tensions flagged (2026-12-17)
- **Ads vs "no networking / no profiling"**: cannot both be satisfied (D-011).
- **"Scalable product" vs "no backend/no accounts"**: scale then comes from install volume and entitlement via Google Play only; no data-driven revenue, no cross-device restore.
- **Remote parser updates vs "no networking"**: rule updates ship only through app updates.
- **Measuring validation vs "no telemetry"**: relies on Play Console, interviews and local diagnostics.
