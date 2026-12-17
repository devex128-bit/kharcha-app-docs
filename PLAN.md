# Kharcha – Plan: Journey, Stack, Phases, Monetization, Go-to-Market

Tier T2 · S2 · Last updated: 2026-12-17 (session 2). Owner-approved items are marked [OWNER]; the rest is PROPOSED. Timelines are estimates.

## 1. User journey
```mermaid
flowchart TD
  A[Buy and install from Play Store] --> B[Privacy screen: what is read, what stays on phone]
  B --> C{Allow SMS access?}
  C -- Yes --> D[Past bank SMS parsed on device]
  C -- No --> M[Manual add / CSV import]
  D --> E[Review queue: gesture to classify or edit]
  M --> E
  E --> F[Dashboard: categories, time, account totals]
  F --> G[New SMS arrives: classify in one gesture]
  G --> H[Export CSV backup]
```

## 2. Platform [OWNER]
Android first (92–93% of India mobile OS share, StatCounter Jun–Jul 2026). iOS deferred: iPhones do not let apps read SMS, so a different capture method would be needed.

## 3. Stack (D-006 open; owner: decide after architecture brainstorming)
Candidates: native Android (Kotlin), Flutter + Kotlin SMS module, React Native + Kotlin SMS module. All need native code for the SMS receiver. Fixed regardless: local SQLite, encryption, no network libraries, no analytics SDK, CI check that the manifest has no INTERNET permission.

**Architecture session agenda (next):** SMS receiver and background processing; parser engine design (bank templates plus generic fallback; rules shipped inside the app); duplicate merging; balance calculation (D-018); encrypted storage and key handling; gesture UX; charts; minimum Android version; test corpus and CI; framework decision.

## 4. Phases

| Phase | Scope | Success signal *(targets are assumptions)* | Kill / pivot criteria |
|---|---|---|---|
| **P0 Validate + corpus** (~2–3 weeks) | 10–15 interviews (SMS distrust, willingness to pay upfront); 150–300 redacted real SMS as parser corpus; architecture session | ≥6 of 10 would try it; parser ≥95% on corpus | If few care about on-device privacy and no other pain emerges, rework the wedge |
| **P1 MVP, Android** (~6 weeks) | FR-01 to FR-15, tested on your own devices and sideloaded APKs [OWNER: MVP first] | Testers (sideload): ≥60% allow SMS; ≥50% classify ≥10 transactions in week 1 | If parser accuracy stays below target after two iterations, narrow to fewer banks |
| **P1.5 Play pre-release gate** | Everything in section 5 below, before the first Play upload | Declaration submitted; listing, privacy policy, payments setup complete | If the SMS declaration is refused twice: ship the `manual` variant only, or stop the SMS promise (decision then needed) |
| **P2 Launch + iterate** | Paid release, ASO, more bank templates, widget, export formats | Paid installs and ratings; retention in interviews | If installs stay near zero after listing/price tests, revisit free + unlock (IDEAS E-04) |
| **P3 iOS** | Choose capture method | Android revenue justifies Apple fee | Drop if little demand |

## 5. Play pre-release gate (what to prepare "keeping the future in mind")
1. Permissions Declaration for the SMS exception, submitted when the first bundle with SMS permission is uploaded, **including internal or closed test tracks**; review can take several weeks. (Or use the `manual` variant for test tracks, D-016.)
2. Prominent disclosure and consent screen (FR-02), Data Safety form, public privacy policy URL.
3. Decide paid vs free **before the first publish**: a free app cannot later be changed to paid.
4. Payments profile, BillDesk verification for India sales, GST handling; prices include tax. See COMPLIANCE.md.
5. Personal developer accounts created after 13 Nov 2023 must meet extra testing requirements before production (details to confirm in Play Console help).
6. Manifest audit: no INTERNET, only declared permissions.

## 6. Monetization [OWNER]: no ads, one-time upfront purchase
- Mechanics: publish as a paid app, set the price in Play Console, no in-app billing needed.
- Revenue = paid installs × price, less Google's fee and GST; fee and net amounts must be checked in Play Console before pricing.
- Price point: undecided. Competitor reference points are low-confidence (₹149/month Pro; ₹299 one-time for one competitor); no upfront-paid competitor was seen in my limited scan.
- Risks: no trial, no reviews at launch, free competitors. Helpers: promo codes to give early reviewers and creators the paid app free (Play feature), strong store listing, sales via temporary discounts.
- Rejected: ads, lending referrals, bank linking.

## 7. Go-to-market and the app requirements it creates

| Tactic | App requirement |
|---|---|
| Play ASO ("SMS expense tracker", "UPI expense manager", "offline expense tracker") | Listing leads with privacy and the one-time price; accurate Data Safety form; swipe screenshots |
| "Why SMS permission" content | FR-02 explainer; optionally an open parser rules repository so claims are checkable |
| Reddit / X / YouTube finance communities | Locally generated monthly summary image shared via the system share sheet |
| Early reviewers | Play promo codes; in-app review prompt after N classified transactions (verify no INTERNET impact) |
| Support | Email intent; FR-14 redacted pattern sharing |

## 8. Next steps
1. Answer the open questions in PRODUCT_REQUIREMENTS.md section 7.
2. Architecture brainstorming session (agenda in section 3).
3. Collect 150–300 redacted real SMS samples across your banks, cards and UPI apps.
4. Run the 10–15 interviews, including the upfront-price question.
5. Start the Play Console developer account and payments profile early, since verification takes time.
