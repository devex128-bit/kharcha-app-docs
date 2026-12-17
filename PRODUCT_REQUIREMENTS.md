# Kharcha – Product Requirements (MVP)

Tier T2 · S2 · Last updated: 2026-12-17 (session 2)
Status key: **[OWNER]** = stated/approved by you · **[PROPOSED]** = my recommendation, needs your confirmation. Targets marked *(target)* are unvalidated.

## 1. Problem
People who pay mostly by UPI/card get an SMS alert per payment, but spending stays unorganised. Automatic trackers usually ask for broad SMS access, keep data in the cloud and push loans. *(Hypothesis; no customer evidence yet.)*

## 2. MVP thin slice
"Install the paid app, allow SMS access once, see recent bank, card and UPI transactions appear with account totals, classify each with a gesture, and see where the month's money went." Android only.

## 3. Functional requirements

| ID | Requirement | Status | Acceptance criteria |
|---|---|---|---|
| FR-01 | No login or account | [OWNER] | Fresh install reaches the dashboard with no sign-in |
| FR-02 | First-launch screen explains SMS use and that all data stays on the phone, before the system permission prompt | [OWNER] | Screen shown before the dialog; states what is read, what is stored, what is never stored; has an "Enter manually" path |
| FR-03 | **Fully usable without SMS permission** (plain meaning: if the user taps "Don't allow", the app still works for everything except automatic capture: add, edit, delete and classify transactions by hand, set account balances, view the dashboard. It also lets you test on Play before the SMS declaration is approved) | [PROPOSED] | With permission denied, all manual flows work and no feature is blocked or nagging |
| FR-04 | Read incoming and (with consent) past SMS from Indian banks, credit cards and online/UPI payments; extract amount, debit/credit, date/time, account last-4, merchant or UPI handle, reference number, and the reported balance if present | [OWNER] (scope) | Defined test corpus: amount and direction correct ≥95% *(target)*; misses go to Review queue, never silently dropped. Coverage per D-017 |
| FR-05 | Ignore non-financial SMS; never store OTP, promo or personal messages; store only extracted fields, **encrypted**; no raw SMS body | [OWNER] (D-010) | Corpus of OTP/promo/personal SMS produces zero stored records; database file inspection shows no plaintext amounts or merchants |
| FR-06 | Merge duplicate alerts of one payment; do not double-count credit-card bill payments or own-account transfers | [PROPOSED] | Defined duplicate test set yields one record per payment |
| FR-07 | Transactions tab: list, edit, delete | [OWNER] | CRUD works offline; delete needs confirmation or undo |
| FR-08 | Swipe gestures for easy classification or editing of a transaction. **Exact mapping open (Q3).** Provide a non-gesture alternative (tap menu) | [OWNER] intent | Classifying one transaction takes one gesture plus at most one tap *(target)* |
| FR-09 | Manual add of a transaction | [OWNER] | Amount, date, direction, category, note; ≤3 taps after amount *(target)* |
| FR-10 | Review queue for unsure or unclassified transactions | [PROPOSED] | Count shown; clears as items are classified |
| FR-11 | "Remember my choice": same merchant auto-classified next time, on-device rule only, not profiling | [PROPOSED] (confirm vs Q2) | After one confirmation the next matching transaction is pre-classified |
| FR-12 | Dashboard: spend by category, over time, per-account totals, income vs expense | [OWNER] | Totals equal the sum of listed transactions for the period |
| FR-13 | Export to CSV and import back | [PROPOSED] | Round trip yields identical records |
| FR-14 | Parser diagnostics: matched/unmatched counts; "share unmatched pattern (redacted)" via the system share sheet | [PROPOSED] | No network; redaction removes names, account and phone numbers and replaces amounts |
| FR-15 | **Account totals from SMS:** show "total money in account" per bank/card account using SMS data, no bank linking | [OWNER] intent; method D-018 [PROPOSED] | Account total equals the latest SMS-reported balance when present; otherwise opening balance plus parsed transactions; the source of each total is shown to the user |

## 4. Non-functional requirements (all [OWNER] approved 2026-12-17)
- NFR-01 No INTERNET permission in the MVP manifest (CI check on the merged manifest).
- NFR-02 All data on device; no third-party SDK that transmits data (no analytics, crash upload, ads).
- NFR-03 Encrypted local database.
- NFR-04 Works fully offline.
- NFR-05 Compliance deliverables ready before the first Play upload: SMS declaration (when pursued), Data Safety form, privacy policy, prominent disclosure (see COMPLIANCE.md).
- NFR-06 *(targets)* Cold start under 2 s on a mid-range device; importing 1,000 SMS under 30 s.
- NFR-07 Accessibility: large text, contrast, non-gesture alternative to swipe.
- NFR-08 INR and Indian digit grouping.
- NFR-09 Minimum cost: no servers. Android version floor: no hard requirement from owner; fixed at architecture design.

## 5. Non-goals (MVP)
- Accounts, sync, cloud backup, web app, multi-device.
- Bank linking or Account Aggregator.
- Ads, in-app purchases, subscriptions or paid tiers (the app itself is the one-time purchase).
- Loans, credit scores, investments, insurance, referrals.
- Behavioural analytics or profiling.
- Notification-listener, accessibility or any non-SMS-permission capture workaround.
- iOS build.
- Bill-splitting, receipts/OCR, budgets, shared wallets (see IDEAS_BACKLOG.md).

## 6. Success metrics (measurable without telemetry)
- North star *(target)*: share of detected transactions classified within 24 hours, measured in test cohorts and interviews.
- Inputs: permission-grant rate and first-session auto-detected count (test cohort); Play Console installs, ratings, crash/ANR rate; paid installs.
- Counter-metric: parser false positives reported via FR-14.

## 7. Open questions
Resolved on 2026-12-17: Q1 local DB yes · Q2 no accounts, parsing only · Q4 store extracted fields only, encrypted · Q5 no hard minimum · Q6 all Indian banks (see D-017) · Q7 paid upfront.
Still open:
1. **Q3:** which swipe direction does what (classify vs edit vs other)? Options: (a) right = classify into a favourite category, left = edit; (b) swipe reveals quick-category chips; (c) two user-set favourite categories.
2. Confirm FR-06, FR-10, FR-11, FR-13, FR-14 and FR-03.
3. Confirm D-012 (no lending) and D-016, D-017, D-018.
4. Price point for the one-time purchase.
5. Architecture session: framework, parser engine, encrypted storage, minimum Android version.
