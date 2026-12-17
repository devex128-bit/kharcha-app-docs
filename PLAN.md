# Kharcha – Plan: Journey, Stack, Phases, Monetization, Go-to-Market

Tier T2 · S2 · Last updated: 2026-12-17. Everything here is PROPOSED unless marked [OWNER]. Timelines are estimates, not commitments.

## 1. User journey
```mermaid
flowchart TD
  A[Install from Play Store] --> B[Privacy screen: what is read, what stays on phone]
  B --> C{Grant SMS access?}
  C -- Yes --> D[Import past bank SMS on device]
  C -- No --> M[Manual add / CSV import]
  D --> E[Review queue: swipe to classify]
  M --> E
  E --> F[Dashboard: category, time, accounts]
  F --> G[Daily habit: new SMS arrives, classify in one swipe]
  G --> H[Export CSV backup]
  H --> I{Hits a Pro feature?}
  I -- Yes --> J[One-time or subscription purchase via Play Billing]
```

## 2. Platform recommendation
- **Android first** [OWNER]: 92–93% of India mobile OS share (StatCounter, Jun–Jul 2026) and the only platform where SMS capture is possible.
- **iOS later**: iOS cannot read SMS; competitors use a Shortcuts automation (iLekka, Spenvo). iOS share is about 6–7.5%. Build only after Android proves retention.
- **Alternative distribution (contingency)**: if Google refuses the SMS declaration, F-Droid/GitHub APK distribution exists in this category (Cashiro is on F-Droid), at a large reach cost.

## 3. Stack options (decision D-006 is open)

| Option | Fits when | Watch-outs |
|---|---|---|
| Native Android (Kotlin + Room/SQLite + Jetpack Compose) | Android-only for 6+ months; best control of SMS receiver, WorkManager and permissions | No code reuse for iOS |
| Flutter + native Kotlin SMS module | You want one UI codebase and strong custom charts/animations for swipe | Plugin for SMS is native code anyway; maintain Kotlin part |
| React Native + native Kotlin SMS module | You already know JavaScript/TypeScript | Same native bridge work; gesture/chart libraries add dependencies |
Recommendation: decide after the Phase 0 spike by building the SMS receiver + parser + swipe list in your two candidates for one weekend each. Whatever the choice: SQLite local DB, no network libraries, no analytics SDKs, CI check that the manifest has no INTERNET permission.

## 4. Phases

| Phase | Scope | Success metric *(targets are assumptions)* | Kill / pivot criteria | Distribution |
|---|---|---|---|---|
| **P0 Validate + policy gate** (≈2–3 weeks) | 10–15 user interviews on SMS-tracker distrust; build a 150–300 message labelled corpus; draft Play declaration and privacy policy; framework spike | ≥6 of 10 interviewees would try a no-cloud SMS tracker; corpus parser ≥95% amount/direction | If fewer than 3 of 10 care about on-device privacy AND no other pain emerges, rethink the wedge. If a Play-policy review shows the exception is plainly unavailable, move to share/import-only or alternative distribution before coding more | Interviews via personal network, Reddit/X communities |
| **P1 MVP, Android** (≈6 weeks) | FR-01 to FR-14, no ads, no purchases | Closed-test cohort: ≥60% grant SMS permission; ≥50% classify ≥10 transactions in week 1 | If Play rejects the declaration twice, ship manual/share/import variant or stop SMS promise | Closed testing, then Play listing |
| **P2 v1 hardening + Pro** | More banks, merchant normalisation, widget, export formats, Play Billing for Pro | Week-4 retention ≥25% among installers *(target)*; paying conversion ≥2% *(target)* | If retention <10% after two parser/UX iterations, stop feature work and re-interview | ASO, creator partnerships |
| **P3 iOS** | Manual + Shortcuts-based capture | Android Pro revenue covers Apple developer fee | If iOS share of requests stays minimal, drop | App Store |

## 5. Monetization (answer to "Ads or pricing?")
| Model | Fit with your constraints | Verdict |
|---|---|---|
| Ads (AdMob etc.) | Needs INTERNET, collects device identifiers; clashes with D-003 and the privacy promise; Play forbids selling SMS-derived data | **Not recommended** for the main app |
| One-time "Pro" unlock | No account needed; entitlement via Google Play; matches privacy brand | **Recommended hypothesis** |
| Subscription | Works via Play Billing; harder to justify when no server costs exist | Test against one-time |
| Lending / credit referrals | Incumbents' model; recreates distrust; likely new regulation | Not recommended |
| Donations / open-source sponsorship | Compatible, low revenue | Optional |
What to gate (not the core classification): custom categories and rules, widget, export formats, encrypted backup, themes. Price points are unvalidated; competitor reference points are ₹149/month and ₹299 one-time (low confidence). Test willingness to pay in P0 interviews. Verify before building: Play Billing's compatibility with a no-INTERNET manifest and Play's service fee.

## 6. Go-to-market and the app requirements it creates

| Channel / tactic | App requirement it needs |
|---|---|
| Play Store ASO ("expense tracker", "SMS expense tracker", "UPI expense manager", "offline expense tracker") | Listing leads with the privacy claim; Data Safety form accurate; screenshots of swipe classification |
| "Why SMS permission" trust content (blog, short videos) | In-app explainer (FR-02); open parser rules on GitHub so claims are checkable |
| Reddit/X/YouTube finance communities | Shareable monthly summary image created locally and sent via the system share sheet (no network permission) |
| Word of mouth | "Export CSV" and "share summary" flows |
| Ratings | In-app review prompt (Play's API) after the user classifies N transactions; verify no INTERNET impact |
| Support | Email link opened through intents; FR-14 redacted pattern sharing |

## 7. Immediate next steps (next 1–2 weeks)
1. Answer Open Questions Q1–Q8 in PRODUCT_REQUIREMENTS.md.
2. Provide the GitHub repo URL so these files can be committed.
3. Collect 150–300 real, anonymised bank/UPI SMS samples (yours, redacted) as the parser corpus; list the top 8 banks/wallets.
4. Run 10 short interviews (script: "describe the last time you tried to track spending; what did you stop using and why?").
5. Open a Play Console developer account if you don't have one, and read the Permissions Declaration Form questions before writing code.
