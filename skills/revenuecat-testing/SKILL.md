---
name: revenuecat-testing
description: "Use when testing RevenueCat purchases, subscriptions, restores, account ownership, entitlement delivery, or release readiness."
license: MIT
---

# RevenueCat Testing

Use the [transaction matrix](references/use_cases.md) to plan app and package tests and collect release evidence. Record the platform, resolved SDK version, applicable product types, entitlement or value delivered, app identity model, and effective sandbox and production restore policies. Enable SDK debug logs before configuration in the test build. Resolve offering, product identifier, and configuration errors before attempting purchases.

1. For a shared package or app integration, automate the matrix rows that exercise its responsibilities. Inject SDK responses, interruptions, and reordering through the app or package boundary. Assert both the resulting state and externally visible effects, including dispatch and delivery counts.
2. For a mobile release candidate, collect physical-device evidence for each shipping platform using [Apple sandbox](https://developer.apple.com/help/app-store-connect/test-in-app-purchases/overview-of-testing-in-sandbox) or [Google Play license testing](https://developer.android.com/google/play/billing/test). Use the candidate's store-specific RevenueCat app configuration and test accounts. On Play, verify the purchasing Google account is a license tester before confirming. Test only with sandbox payment methods and demo products where appropriate.
3. Record each row's layer, result, candidate build or package version, platform/device, environment, test account alias, product and entitlement IDs, expected and actual app/provider state, and evidence. Use redacted logs, customer history, or test output. Track automated package tests, RevenueCat Test Store, physical-device store sandbox, and production verification as separate results. Record unsupported or blocked scenarios with the reason. No real purchase is needed for this matrix.

For Flutter, RevenueCat's [Purchase Tester](https://github.com/RevenueCat/purchases-flutter/tree/main/revenuecat_examples/purchase_tester) can help isolate SDK or catalog setup and provides integration test examples. Collect release evidence in the app that ships.

## Diagnose a failed row

Compare the selected offering, package and store product with the expected catalog, then compare the affected app user, store test account and current `CustomerInfo` with the RevenueCat customer history. Retain the SDK error classification and whether checkout had already been dispatched. Treat an unresolved post-dispatch outcome as uncertain, and rerun the reconciliation checks before another checkout. When the app has a backend, compare its view and delivered value with the reconciled provider state.
