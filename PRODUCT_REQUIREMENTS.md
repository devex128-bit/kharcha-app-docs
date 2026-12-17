# Kharcha – Product Requirements (MVP)

Tier T2 · S2 · Last updated: 2026-12-17
Status key: **[OWNER]** = stated by owner (APPROVED) · **[PROPOSED]** = my recommendation, needs your confirmation. Targets marked *(target)* are unvalidated proposals.

## 1. Problem
People who pay mostly by UPI/card get an SMS alert per payment, but spending stays unorganised. Existing automatic trackers ask for broad SMS access, often store data in the cloud and push loans. Users who dislike that fall back to manual entry. *(Hypothesis, no customer evidence yet.)*

## 2. MVP thin slice (one user, one job, end to end)
"A user installs Kharcha, grants SMS access once, sees their recent bank/UPI transactions appear, classifies each in a swipe, and sees where the month's money went." Everything below serves this.

## 3. Functional requirements

| ID | Requirement | Status | Acceptance criteria |
|---|---|---|---|
| FR-01 | No login or account of any kind | [OWNER] | Fresh install reaches the dashboard with no sign-in screen. |
| FR-02 | First-launch screen explains SMS use and that all data stays on the phone before the permission prompt | [OWNER] | Screen shown before the system permission dialog; states what is read, what is stored, what is never stored; has "Enter manually instead" path. |
| FR-03 | App stays fully usable if SMS permission is denied (policy requirement and good UX) | [PROPOSED] | With permission denied, user can add, edit, delete and classify manual transactions and see the dashboard. |
| FR-04 | Read incoming and (with consent) past bank/UPI/card SMS and extract: amount, debit/credit, date/time, account last-4, merchant or UPI handle, reference number | [PROPOSED] | On a labelled test corpus, amount and direction correct for ≥95% *(target)*; every miss is visible in the Review queue, never silently dropped. |
| FR-05 | Ignore non-financial SMS; never store OTPs, personal chats or promotional messages | [PROPOSED] | Test corpus of OTP/promo/personal SMS yields zero stored records; only extracted fields (and a masked snippet, see Q4) persist. |
| FR-06 | Merge duplicate alerts of one payment; do not double-count credit-card bill payment or self-transfers | [PROPOSED] | Defined duplicate test set yields one record per payment. |
| FR-07 | Transactions tab: list, edit, delete | [OWNER] | CRUD works offline; deletion is permanent after confirmation or undo window. |
| FR-08 | Swipe left/right on a transaction to classify into predefined groups | [OWNER] | Classifying one transaction takes one gesture plus at most one tap *(target)*. Gesture mapping for more than two groups is OPEN (Q3). |
| FR-09 | Manual add of a transaction | [OWNER] | Amount, date, direction, category, optional note; saved in ≤3 taps after amount entry *(target)*. |
| FR-10 | Review queue: transactions the parser is unsure about or that are unclassified | [PROPOSED] | Count shown on Transactions tab; clears as items are classified. |
| FR-11 | "Remember my choice" rule: same merchant auto-classified next time | [PROPOSED] | After one confirmation, the next transaction from that merchant is pre-classified. Runs on-device only. |
| FR-12 | Dashboard tab: spend by category, spend over time, per-account totals, income vs expense | [OWNER] (charts, accounts, money) | Totals equal the sum of listed transactions for the selected period (reconciliation test). |
| FR-13 | Export data to a file (CSV) and import it back | [PROPOSED] | Round-trip export/import yields identical records. Needed because local-only data is otherwise lost with the phone. |
| FR-14 | Parser diagnostics screen: how many SMS matched / unmatched, with a "share unmatched pattern (redacted)" action via the system share sheet | [PROPOSED] | No network used; redaction removes account numbers, names, phone numbers and replaces amounts before sharing. |

## 4. Non-functional requirements
- **NFR-01 No INTERNET permission in the MVP manifest** [OWNER constraint, interpretation to confirm]. Testable by inspecting the merged manifest in CI.
- **NFR-02 All data on device**; no third-party SDK that transmits data (no analytics, crash upload, ads). [OWNER]
- **NFR-03 Encrypted local database or at-rest protection** [PROPOSED]; optional biometric/app lock in backlog.
- **NFR-04 Works fully offline.** [OWNER-implied]
- **NFR-05 Compliance:** Play SMS declaration, Data Safety form, privacy policy, prominent disclosure. See COMPLIANCE.md.
- **NFR-06 Performance** *(target, unvalidated)*: cold start under 2 s on a mid-range Android device; importing 1,000 historical SMS under 30 s.
- **NFR-07 Accessibility:** large-text support, sufficient contrast, non-gesture alternative to swipe (a tap menu) [PROPOSED].
- **NFR-08 Currency/locale:** INR, Indian digit grouping (lakh/crore) [PROPOSED].
- **NFR-09 Minimum cost:** no servers; costs limited to developer account fees and any paid legal/design help [OWNER].

## 5. Non-goals (MVP)
- No accounts, sync, cloud backup, web app, or multi-device.
- No bank linking or Account Aggregator integration.
- No loans, credit scores, investments, insurance or any referral income.
- No ads in the MVP.
- No behavioural analytics or user profiling.
- No reading SMS via notification listeners, accessibility services or other workarounds.
- No iOS build in the MVP (iOS plan is in PLAN.md).
- No bill-splitting, receipts/OCR, budgets or shared wallets (see IDEAS_BACKLOG.md).

## 6. Success metrics (what can be measured without telemetry)
- North star *(target)*: share of detected transactions classified within 24 hours, measured via local diagnostics in test cohorts and interviews.
- Inputs: permission-grant rate and first-session auto-detected count (test cohort); Play Console installs, uninstalls, ratings, crash/ANR rate.
- Counter-metric: parser false positives (non-transactions recorded) reported through FR-14 shares.
- Validation threshold decisions are in PLAN.md (kill criteria).

## 7. Open questions (need your answers)
1. **Q1:** Does "no database call" mean no remote DB (local SQLite allowed)? I assumed yes.
2. **Q2:** Does "no profiling" mean no accounts and no behavioural analytics, with on-device learning still allowed? I assumed yes.
3. **Q3:** With swipe left/right, which two actions? Options: (a) two user-configurable favourite categories, (b) swipe reveals quick-category chips, (c) left = ignore/transfer, right = categorise.
4. **Q4:** Store the raw SMS body (encrypted) for "view original," or only extracted fields plus masked snippet? Policy and privacy favour the latter.
5. **Q5:** Minimum Android version and device floor?
6. **Q6:** Which banks/wallets must be supported at launch? (Define the test corpus.)
7. **Q7:** Ads vs paid: the privacy promise and "no networking" favour paid (see DECISIONS D-011).
8. **Q8:** GitHub repo URL and push method, so the files can be committed.
