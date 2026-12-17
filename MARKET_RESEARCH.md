# Kharcha – Market Research

Researched: 2026-12-17 (updated session 2) · Tier T2 · S2 · Market: India (INR), Android first
Confidence legend: **High** = primary/official source · **Medium** = reputable secondary · **Low** = competitor-authored or single secondary source.
Fact / Assumption / Hypothesis are labelled. Nothing here is customer evidence: no user interviews have been done.

## 1. Why now (facts)
- UPI processed 24.72 billion transactions worth ₹31.13 lakh crore in Nov 2026, up 21% in volume and 18% in value year on year (NPCI data via Business Standard / Inc42, 2026-12-01). Confidence: High. [S8]
- UPI carried 86.7% of India's payment transactions by volume in H1 2026 (RBI Payment Systems Report, cited by Business Today, 2026-12-01). Confidence: Medium. [S8]
- Average UPI payment is about ₹1,260 (computed by marketcalls.in from NPCI data), so spending is many small payments: a classification problem. Confidence: Medium. [S8]
- Android had 92.4–93.1% of India's mobile OS share in May–Jul 2026 (StatCounter); iOS 6.1–7.5%. Confidence: Medium. [S9]
- Hypothesis (unvalidated): high-frequency small UPI payments plus bank SMS alerts for each debit create demand for automatic capture, but users' willingness to pay for it is unknown.

## 2. Competitors (what is observed, not inferred)

| Competitor | Approach | Pricing / model | Privacy posture | Evidence & confidence |
|---|---|---|---|---|
| Money View | SMS parsing + budgets + bill reminders | Free tracker; company also sells loans | Reads SMS; cloud app | Listed as established; "50M+ downloads" claim from cardtrail.in. Low-Medium [S3,S6] |
| Axio (formerly Walnut) | SMS parsing, Android-centric | Free; promotes lending products | Reads SMS | Claim that Amazon acquired Axio in 2025 appears in one secondary source only. Unverified. Low [S3,S4] |
| ET Money / CRED | Broader finance apps incl. tracking | Free/premium; CRED also reads email | Cloud, broader data | Medium-Low [S6,S7] |
| Koshly | SMS auto-track, bills, budgets, no sign-up, no ads | Free (observed) | On-device storage claimed; optional redacted "Help improve detection" upload; Data Safety lists Messages as collected | Play listing observed 2026-12-17: 100+ downloads, 6 reviews. High for listing facts [S5] |
| CardaMon | SMS expense + card rewards + bills | Not observed | "100% private & on-device" claimed | Play listing snippet. Medium [S12] |
| PennyWise (open source) | Bank SMS to insights, 100% offline | Free | Offline by design | Product Hunt / blog mentions. Medium [S4,S12] |
| MoneyPulse, FinLedge, MoneySplit, Cashiro | SMS-based or offline local trackers | Free / unknown | Local-first claims | Product Hunt / F-Droid listings. Low-Medium [S12] |
| Plunk, Arthly, Pocket Clear | Manual / offline trackers; no SMS | Pocket Clear: free / ₹149 per month Pro (self-reported) | No SMS, no bank link | Listings and competitor blog. Low (self-interested) [S7,S12] |
| iLekka, Spenvo (iOS) | iOS trackers using Shortcuts automation to capture bank SMS | Free + in-app purchases; Spenvo free for 30 expenses/month | On-device / iCloud | App Store listings observed. Medium-High [S11] |
| FinArt | AI expense tracker | Paid after 5-day trial (secondary) | Privacy-focused claim | Low [S4] |

Pricing reference points (all Low confidence, mostly competitor-authored): ₹149/month Pro; ₹299 one-time (Money Manager); ₹499/year (ET Money premium). [S7]

## 3. Pain points (what the sources say, not what customers told us)
- Broad SMS permission is the main trust objection: apps "read every SMS" not only bank ones (cardtrail.in) [S6]; a Blind poster asks for tracking "without giving it a whole lot of permissions or giving my bank information" [S4 context: teamblind.com post]. Evidence strength: anecdotal.
- Established SMS trackers increasingly push lending products (Axio, Money View) [S3,S4]. Evidence: reviewer commentary, Medium-Low.
- Duplicate capture of one payment from multiple alerts and double-counting card-bill payments are problems that newer apps (Koshly) explicitly solve. Observed from its listing [S5].

## 4. Moat ("MOTE") analysis

Honest verdict: **there is no durable structural moat at MVP.** Candidates, ranked by plausibility:

| Candidate | Strength | Why / why not |
|---|---|---|
| Verifiable zero-network (no INTERNET permission) | Weak-Medium | Differentiates from apps that "promise" privacy (Koshly has an optional upload path). But PennyWise (OSS) and others claim offline too, so it is a trust feature, not unique. Hypothesis. |
| Parser accuracy and bank coverage | Medium, but blocked | Normally compounds via data feedback. Your constraints (no networking, no telemetry) remove the automatic flywheel. Partial substitute: user-initiated, redacted "share this unmatched SMS pattern" by email/GitHub issue, plus an open rules repository. Hypothesis. |
| Classification UX speed (swipe inbox, rules like "always tag Swiggy as Food") | Low-Medium | Copyable in weeks; it is execution quality. Still the best wedge because it is your stated motto. |
| Accumulated local history | Medium | Real switching cost, but only if backup/export exists; otherwise it is a user risk, not a moat. |
| Distribution (ASO, creators, trust reviews) | Medium | Most competitors above have almost no traction (Koshly 100+ installs), so a credible launch can stand out. Execution-dependent. |

Wedge statement (PROPOSED): "the fastest, most accurate classification, with nothing leaving the phone and nothing selling you a loan."

## 5. Market sizing (no invented numbers)
- TAM anchor (fact): Android users in India who receive bank/UPI SMS. Number **not sourced**; do not use until a sourced figure is added.
- SAM = Android users with SMS alerts who are privacy-sensitive AND willing to use a no-cloud tracker. **[assumption]**, unknown.
- SOM = what ASO plus content can reach in 12 months. **[assumption]**, set after Phase 0 tests.
- Revenue under the chosen model (upfront paid, D-011) = paid installs × price, less Google's service fee and GST. Illustration only, not a forecast: 1,000 paid installs × ₹199 = ₹1,99,000 before fee and tax. Price point and fee are unverified; no demand evidence exists yet.

## 6. Insights that change the build
1. **The Play SMS permission is the existential gate.** Google permits SMS permissions by default only to default SMS/Phone/Assistant handlers. A listed temporary exception covers "SMS-based money management" (READ_SMS, RECEIVE_SMS, RECEIVE_MMS, RECEIVE_WAP_PUSH), subject to Play review and a Permissions Declaration Form. The live policy page and the July 2026 preview both list it, but Google's summary pages state default-handler status is required. Treat approval as uncertain. [S1,S2]
2. **Do not route around the policy.** Policy forbids using other permissions or APIs to derive SMS-attributed data, so notification-listener or accessibility workarounds are not a safe fallback. [S2]
3. **"On-device + no sign-up + SMS" is already crowded** with free indie apps and open-source options. Your differentiation must be quality and trust, not the concept.
4. **"No networking" and "earn via ads" cannot both hold.** Ad SDKs need INTERNET and typically collect device data. Owner chose no ads and a one-time upfront price, which fits; an upfront-paid app also needs no in-app billing. No upfront-paid competitor appeared in this limited scan (all observed were free or freemium), so willingness to pay upfront is untested.
4b. **Play release gating changes the MVP-first plan.** Uploading any bundle with SMS permission, even to a test track, triggers the declaration review (can take weeks). A free app also cannot later become paid. See COMPLIANCE.md. [S13,S14]
5. **iOS needs a different capture method.** iOS apps cannot read SMS; iOS competitors use a Shortcuts automation. iOS is 6–7.5% of India share, so defer. [S9,S11]
6. **No telemetry means you cannot measure validation metrics remotely.** You need Play Console stats, user interviews and local on-device diagnostics shown to the user.
7. **Lending cross-sell is the incumbents' monetisation and the main trust complaint**, so refusing it is a positioning choice, not just a limitation.

## 7. Research limitations
- No primary customer research. Community scan was thin: one Blind post and competitor-authored blogs; Reddit threads were not directly retrieved.
- Download counts and pricing are mostly self-reported or secondary.
- Not researched: Apple App Store guidelines for finance/privacy apps, RBI regulation relevance, Google Play Billing fee schedule, ad-revenue benchmarks.

## 8. Sources (retrieved 2026-12-17 unless noted)
- [S1] Google Play, Use of SMS or Call Log permission groups: https://support.google.com/googleplay/android-developer/answer/10208820 and July 2026 preview https://support.google.com/googleplay/android-developer/answer/17225965 (preview stored copy dated 2026-12-12)
- [S2] Google Play, Permissions and APIs that Access Sensitive Information: https://support.google.com/googleplay/android-developer/answer/9888170
- [S3] Finny Team, Best Expense Tracker Apps in India 2026: https://getfinny.app/blog/best-expense-tracker-apps-india-2026 (competitor-authored)
- [S4] Finny Team, SMS Expense Tracking Apps: https://getfinny.app/blog/sms-expense-tracking-app (competitor-authored)
- [S5] Koshly Play listing: https://play.google.com/store/apps/details?id=com.koshly
- [S6] Cardtrail, credit card spend tracking apps: https://cardtrail.in/basics/credit-card-spend-tracking-apps-india/
- [S7] Pocket Clear, best expense tracker India: https://pocketclear.app/blog/best-expense-tracker-india.html (competitor-authored)
- [S8] Business Standard / Inc42 / Business Today on NPCI Nov 2026 data: https://www.business-standard.com/finance/news/upi-volume-grows-21-in-november-value-rises-18-to-rs-31-13-trillion-126120100279_1.html ; https://inc42.com/buzz/upi-transactions-fall-2-9-mom-to-24-72-bn-in-november/
- [S9] StatCounter India OS share: https://gs.statcounter.com/os-market-share/mobile/india
- [S10] DPDP: https://pib.gov.in/PressReleasePage.aspx?PRID=2190655
- [S11] Apple WWDC22 message filters https://developer.apple.com/videos/play/wwdc2022/110341/ ; iLekka https://apps.apple.com/app/id6766097186 ; Spenvo https://apps.apple.com/app/id6802859326
- [S12] CardaMon https://play.google.com/store/apps/details?id=com.cardamon.app ; Plunk https://play.google.com/store/apps/details?id=com.plunk.app ; Arthly https://play.google.com/store/apps/details?id=com.Arthly ; PennyWise https://www.producthunt.com/p/pennywise-ai/pennywise-privacy-first-budgeting ; MoneyPulse https://www.producthunt.com/p/moneypulse-private-expense-tracker ; FinLedge https://www.producthunt.com/p/finledge-expense-tracker/finledge-expense-tracker ; MoneySplit https://www.producthunt.com/products/moneysplit/reviews ; Cashiro https://f-droid.org/ro/packages/com.ritesh.cashiro/
- [S13] Play Console Help, Declare permissions: https://support.google.com/googleplay/android-developer/answer/9214102 and https://support.google.com/googleplay/android-developer/answer/9859456
- [S14] Play Console Help, Set app prices: https://support.google.com/googleplay/android-developer/answer/6334373
- [S15] Google Payments Center, India merchant verification and GST: https://support.google.com/paymentscenter/answer/7421525
