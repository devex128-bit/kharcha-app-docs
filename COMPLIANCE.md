# Kharcha – Regulatory and Platform Compliance

Last updated: 2026-12-17. This is a product-planning summary, not legal advice. Items marked VERIFY need a lawyer or official confirmation.

## 1. Google Play – SMS permissions (fact, High confidence)
- By default SMS permissions are for apps registered as the default SMS, Phone or Assistant handler. Apps that are not may get a **temporary exception** only for listed core uses where no alternative exists. "SMS-based money management (e.g. apps that track and manage budget)" is a listed use with READ_SMS, RECEIVE_SMS, RECEIVE_MMS, RECEIVE_WAP_PUSH, subject to Play review. Seen on the live policy page and the July 2026 preview. [S1]
- Google's shorter policy summaries say default-handler status is required, so approval should be treated as uncertain. [S2]
- You must submit a **Permissions Declaration Form** in Play Console; apps without a valid declaration can be removed. [S1]
- Budgeting apps may not exfiltrate or share non-financial or personal SMS; no alternative methods (other permissions/APIs) may be used to derive SMS data; no sale of SMS data. [S1,S2]
- If a user denies the permission, the app must stay functional. [S2]
- Requirements to build in: prominent disclosure and consent, accurate Data Safety form, privacy policy.
- VERIFY: whether on-device-only processing of messages counts as "collected" on the Data Safety form (Koshly's listing declares Messages as collected).
- VERIFY: new-developer-account testing requirements before production release.

## 2. Apple App Store
Not researched. Research before any iOS work: privacy-label requirements, finance-category rules, Shortcuts-based capture review risk.

## 3. India – DPDP Act 2023 and Rules 2025 (fact, High/Medium)
- Rules notified 13–14 Nov 2025; phased: operational provisions immediately, consent-manager rules from Nov 2026, **notice, consent, security safeguards, breach intimation, data-principal rights and most data-fiduciary obligations from 13 May 2027**. [S10]
- Applicability to Kharcha is an **assumption**: if no personal data ever reaches you (no INTERNET, no telemetry), you may not be a data fiduciary for on-device data, but if you add any upload (e.g. feedback with message text) that likely changes. VERIFY with counsel before launch and before adding any network feature.
- Design for compliance anyway: clear privacy notice, in-app data deletion (delete-all), no children-targeting, export.

## 4. Financial regulation (RBI and others)
Not researched. Current design avoids regulated activity: no money movement, no lending, no account linking, no financial advice. If you ever add Account Aggregator, lending referrals, or investment advice, a regulatory review is required first. Marketing claims ("100% private") must be literally true; VERIFY advertising-standards exposure.

## 5. Compliance requirements for the app
- Manifest: no INTERNET; only SMS permissions justified by the declaration; no unused permissions.
- Prominent disclosure before the system SMS prompt (FR-02).
- Delete-all-data action and clear uninstall behaviour.
- Privacy policy hosted at a public URL (needed for Play listing) — hosting is a minimal cost item.

## 6. Sources
[S1] https://support.google.com/googleplay/android-developer/answer/10208820 · [S2] https://support.google.com/googleplay/android-developer/answer/9888170 · [S10] https://pib.gov.in/PressReleasePage.aspx?PRID=2190655 ; https://www.mondaq.com/india/privacy-protection/1707558/digital-personal-data-protection-rules-2025-highlights
