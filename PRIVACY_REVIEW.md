# Privacy release gates — 30 December 2026

The six-language policy is a review draft, not an effective notice. Do not merge or use its URL in App Store Connect until these gates are resolved.

## Evidence reviewed
- vocafable-flutter release/vocafable-rc1: pubspec.yaml, lib/state/plus_store.dart, lib/state/app_state.dart, lib/screens/help.dart and ios/Runner/Info.plist.
- RevenueCat customer record from local Xcode testing showed a randomly assigned App User ID, country, platform and purchase history; project webhook list was empty. This does not prove that every other integration is disabled.
- Existing App Store Connect draft declares Coarse Location (Analytics) and Purchase History (App Functionality and Analytics), neither linked nor tracking. Treat as provisional, not a verified label.
- Existing in-app privacy notice mentions Apple but omits RevenueCat.
- References: https://developer.apple.com/app-store/app-privacy-details/ ; https://developer.apple.com/app-store/review/guidelines/ ; https://www.revenuecat.com/docs/platform-resources/apple-platform-resources/apple-app-privacy ; https://www.revenuecat.com/privacy/

## Before publication
- [ ] Inspect the actual release archive's aggregated privacy report and resolved dependencies, including RevenueCat privacy manifest, diagnostics, product interactions, identifiers and data collection settings. Compare Apple linked-to-user definition against persistent pseudonymous identifiers; do not assume anonymous customer ID means unlinked. Confirm all integrations, attribution and tracking settings. Revise the label where required.
- [ ] Confirm all data purposes, legal bases (including KVKK), data controller and contact details, applicable age audience, and whether any child-specific obligations apply.
- [ ] Confirm RevenueCat and other processors' retention and deletion procedures, applicable contracts and international transfer safeguards, including Turkish cross-border transfer requirements and GDPR where applicable. Replace the draft's unresolved statements with confirmed details; specify retention periods or criteria and how to obtain information about safeguards.
- [ ] Test a privacy request workflow and provide instructions to identify the appropriate RevenueCat customer without sharing sensitive credentials. Verify local deletion and backup limitations; subscription cancellation is separate.
- [ ] Update in-app privacy notice in vocafable-flutter to accurately reflect RevenueCat and link to final public policy. Check Terms and privacy links in actual release build.
- [ ] Have qualified legal counsel review all six translations and notices; confirm accurate effective date and applicable rights.
- [ ] Review support site's hosting/logging practices; confirm if separate website notice is needed.
- [ ] Remove draft warnings and noindex only after review, link final privacy.html from support index, merge to the verified Pages publishing branch, and verify public HTTPS URL on an unauthenticated device.
- [ ] Enter verified Privacy Policy URL in App Store Connect (and TestFlight if applicable); reconcile labels and only then publish.

No App Store Connect or RevenueCat settings were changed by this work. No claim of legal compliance or store approval is made.
