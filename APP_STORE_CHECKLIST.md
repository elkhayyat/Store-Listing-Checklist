# Apple App Store Submission Checklist

A practical, community-maintained checklist to minimize rejections and back-and-forth with App Review. Based on the [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) and the most common rejection reasons.

> Contributions welcome — open a PR with anything you have been rejected for (or anything you wish you had checked before submitting).

---

## 1. Before You Build the Submission

- [ ] App has a clear, single primary purpose (avoid "kitchen sink" apps — Guideline 4.2)
- [ ] App is not a re-skin of a template or a website wrapper (Guideline 4.2 / 4.3)
- [ ] App provides functionality beyond a website or PDF; otherwise consider a web app
- [ ] App has been tested on the **lowest supported iOS version** declared in Info.plist
- [ ] App has been tested on the **smallest and largest supported device** (e.g., iPhone SE and iPad Pro)
- [ ] App works on **both light and dark mode**
- [ ] App works with **VoiceOver** at least for primary flows
- [ ] App works with **Dynamic Type** (large text settings) without truncating critical content
- [ ] App handles **slow / offline network** gracefully (no infinite spinners, no crashes)

---

## 2. Account, Identifiers & Capabilities

- [ ] Apple Developer Program membership is active and not expiring soon
- [ ] Bundle ID matches the one in App Store Connect exactly
- [ ] App uses a distribution provisioning profile, not development
- [ ] All capabilities used in code are enabled in the App ID (Push, IAP, Sign in with Apple, etc.)
- [ ] Push notification entitlement matches actual usage (do not request if unused)
- [ ] Associated Domains entitlement matches `apple-app-site-association` deployed at the domain
- [ ] App group identifiers, iCloud containers, and Keychain access groups are consistent across targets

---

## 3. Build Hygiene

- [ ] Version (`CFBundleShortVersionString`) is higher than the last released version
- [ ] Build number (`CFBundleVersion`) is unique and higher than any previous upload
- [ ] No `NSLog`, `print`, or debug overlays in release builds
- [ ] No test / staging URLs in release builds (search the IPA for `localhost`, `.dev`, internal hostnames)
- [ ] No private API usage (symbols like `_setSomethingPrivate`) — App Store static analysis will flag these
- [ ] Bitcode / dSYM settings match what App Store Connect expects
- [ ] App launches in **under 20 seconds** on the minimum supported device
- [ ] App does not crash on launch under any tested locale or region

---

## 4. Info.plist — Privacy Usage Descriptions

Any API that touches sensitive data **must** declare a purpose string, and the string must clearly explain user benefit. Generic strings like "We need access to your camera" get rejected (Guideline 5.1.1).

- [ ] `NSCameraUsageDescription` — only if camera is used
- [ ] `NSPhotoLibraryUsageDescription` / `NSPhotoLibraryAddUsageDescription`
- [ ] `NSMicrophoneUsageDescription`
- [ ] `NSLocationWhenInUseUsageDescription` / `NSLocationAlwaysAndWhenInUseUsageDescription`
- [ ] `NSContactsUsageDescription`
- [ ] `NSCalendarsUsageDescription` / `NSRemindersUsageDescription`
- [ ] `NSMotionUsageDescription`
- [ ] `NSBluetoothAlwaysUsageDescription`
- [ ] `NSFaceIDUsageDescription` — required for Face ID even if you only use LocalAuthentication
- [ ] `NSUserTrackingUsageDescription` — required if you call ATTrackingManager or use IDFA
- [ ] `NSAppTransportSecurity` exceptions documented and justified (avoid `NSAllowsArbitraryLoads = YES`)
- [ ] `ITSAppUsesNonExemptEncryption` set correctly (false for most apps; otherwise export compliance docs uploaded)

Each description string should answer: **what data, what feature, what user benefit**.

---

## 5. Privacy — App Privacy "Nutrition Label" (App Store Connect)

- [ ] Every data type your app or any SDK collects is declared
- [ ] Third-party SDK data collection is audited (Firebase, Sentry, analytics, ad networks, Crashlytics)
- [ ] Tracking declared accurately if you use ATT
- [ ] Privacy Manifest (`PrivacyInfo.xcprivacy`) included for the app and all required reason APIs declared (mandatory as of 2024)
- [ ] All [required reason APIs](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api) declared (e.g., `UserDefaults`, `fileTimestamp`, `systemBootTime`, `diskSpace`, `activeKeyboards`)
- [ ] All third-party SDKs in the [commonly used SDKs list](https://developer.apple.com/support/third-party-SDK-requirements/) ship privacy manifests and signatures

---

## 6. Permissions UX (a frequent rejection)

- [ ] App does not request permissions on launch with no context (Guideline 5.1.1)
- [ ] Each permission prompt is preceded by an in-app "pre-prompt" or screen explaining why
- [ ] The app keeps working with **reduced functionality** if the user denies a permission (no dead-ends, no forced "Go to Settings" screens blocking the app)
- [ ] If a permission is denied, the app explains how to re-enable it in Settings — but does not gate non-related features behind it

---

## 7. Sign-In, Accounts & Account Deletion

- [ ] If the app offers third-party sign-in (Google, Facebook, etc.), it **also offers Sign in with Apple** (Guideline 4.8) — or qualifies for an exemption
- [ ] App allows users to **sign up without** providing more info than necessary
- [ ] App provides **in-app account deletion** (not just "email us") — required since 2022 (Guideline 5.1.1(v))
- [ ] Account deletion is reachable in **fewer than 3 taps** from the account/settings screen
- [ ] Account deletion deletes the account, not just the device data; subscription cancellation instructions provided if relevant
- [ ] Guest mode / browse-without-account available if the core experience does not require an account

---

## 8. In-App Purchases & Payments (Guideline 3.1)

- [ ] All **digital goods and services** use StoreKit IAP (no Stripe / PayPal / credit card for digital content)
- [ ] No links, buttons, or wording that steer users to pay outside the app for digital goods (Guideline 3.1.1) — except where allowed (reader apps, EU DMA, External Link Account entitlement)
- [ ] Subscriptions show: title, length, price, auto-renew disclosure, links to ToS and Privacy Policy — all visible on the **paywall before purchase**
- [ ] Free trials and intro offers disclosed clearly (price after trial, when billing starts)
- [ ] Restore Purchases button is present and works
- [ ] Receipt validation handles both production and sandbox receipts
- [ ] Physical goods / services consumed outside the app use external payment (and **must not** use IAP)
- [ ] Cryptocurrency, NFT, and donation rules reviewed if applicable

---

## 9. Content & UGC (User-Generated Content)

If users can post, comment, message, upload, or stream content (Guideline 1.2):

- [ ] **Content filtering** for objectionable material
- [ ] **Reporting mechanism** for offensive content and abusive users
- [ ] **Blocking mechanism** for abusive users
- [ ] Published Terms of Service and an EULA stating no tolerance for objectionable content
- [ ] Mechanism to act on objectionable content reports within 24 hours
- [ ] Age rating reflects UGC ("Frequent/Intense Mature/Suggestive Themes" or similar)

---

## 10. Kids Category & Age Rating

- [ ] Age rating questionnaire answered honestly — do not under-rate
- [ ] If targeting kids (under 13), no third-party analytics or advertising without explicit Apple-approved consent (Guideline 1.3 / 5.1.4)
- [ ] No external links, purchase opportunities, or other distractions outside parental gate in Kids Category apps
- [ ] Parental gate uses a method that a child cannot easily complete

---

## 11. Hardware, Performance & Resilience

- [ ] No crashes during a 10-minute exploratory test on Wi-Fi, on cellular, and offline
- [ ] App resumes correctly from background and from a force-quit
- [ ] App does not drain battery abnormally (no busy-wait loops, properly-paused timers)
- [ ] Memory usage stays within limits on the lowest-RAM supported device
- [ ] App rotates correctly (or locks orientation intentionally and consistently)
- [ ] Safe areas respected on all notch / Dynamic Island / home-indicator devices
- [ ] iPad: app runs correctly on iPad (not just stretched iPhone) if you support iPad
- [ ] Multitasking (Split View, Slide Over) does not break the UI on iPad
- [ ] App supports the latest iOS version released to the public

---

## 12. App Store Connect Metadata

- [ ] App name (30 char limit) — not keyword-stuffed, no competitor names, no "free" or pricing
- [ ] Subtitle (30 char limit) — descriptive, not promotional
- [ ] Keywords (100 char limit) — no competitor brand names, no irrelevant terms
- [ ] Description — accurate, no pricing references, no "coming soon" features
- [ ] Promotional text — current, no false claims
- [ ] Support URL works and is relevant to the app
- [ ] Marketing URL (optional) works
- [ ] Privacy Policy URL works **on the public web** (not behind login) and is specific to the app
- [ ] Copyright year and holder accurate
- [ ] App category is the most accurate primary category

---

## 13. Screenshots & Preview

- [ ] Screenshots show actual app content, not concept art or mockups (Guideline 2.3.3)
- [ ] No competitor device frames (e.g., no Android frames)
- [ ] No misleading UI — every feature shown in screenshots exists in the build
- [ ] All required device sizes uploaded (6.9", 6.5", 5.5" iPhone; 13" / 12.9" iPad if iPad-supported)
- [ ] Text in screenshots is legible and localized for each store language
- [ ] App preview video (if any) is captured from the device, under 30 seconds, no external footage
- [ ] No pricing claims ("free", "$0.99") in screenshots — pricing belongs in App Store metadata

---

## 14. Localization

- [ ] Every supported language has localized metadata (name, description, keywords, screenshots)
- [ ] No machine-translated text that reads as broken — partial localization is better than bad localization
- [ ] Right-to-left languages (Arabic, Hebrew) render the UI mirrored correctly if supported
- [ ] Date, number, and currency formats follow the user's locale

---

## 15. App Review Information

- [ ] Demo account credentials provided **and working** if the app requires login (Guideline 2.1)
- [ ] Demo account has data populated so reviewers can see the app's core value
- [ ] If the app needs hardware (BLE peripheral, scanner, etc.), include a video URL demonstrating the feature
- [ ] Notes field explains anything non-obvious: how to trigger key flows, any region or carrier requirements
- [ ] Contact info (email, phone) is monitored — reply within hours, not days

---

## 16. Legal & Regulatory

- [ ] Privacy Policy covers all data your app and SDKs collect, plus user rights (GDPR, CCPA)
- [ ] Terms of Service published if you have user accounts or UGC
- [ ] Trademarks: app name, icon, and content do not infringe (Guideline 5.2)
- [ ] Copyright: all images, fonts, music, code are licensed for commercial app use
- [ ] HIPAA / financial / regulated industries: relevant compliance disclosures and certifications referenced
- [ ] Export compliance answered correctly (encryption usage)
- [ ] Gambling, lotteries, contests follow regional regulations and Apple's specific rules

---

## 17. Things That Get Apps Rejected the Most

Patterns to actively check for before submitting:

- **Crashes on launch** in a specific locale or device — test in at least 2 locales
- **Broken sign-in** for the demo account — log in fresh on a clean device before submitting
- **Generic permission strings** — every NS*UsageDescription must be specific
- **Missing account deletion** — must be in-app and reachable
- **External payment hints** for digital goods ("Subscribe on our website")
- **Web view that is the entire app** — must have native value beyond the website
- **Placeholder content** — Lorem ipsum, "TODO", stock images in unfinished sections
- **Misleading metadata** — features in description or screenshots that are not in the build
- **Beta/test mention** — words like "beta", "test", "demo" in the metadata
- **Broken links** — every URL in metadata and the app itself must resolve
- **TestFlight-only features** referenced in production app
- **Spammy keyword stuffing** in the app name or subtitle

---

## 18. Final Pre-Submission Smoke Test

Run through on a clean device with no prior install:

- [ ] Install from a TestFlight build identical to the submission build
- [ ] Cold launch — no crash, no broken state
- [ ] Sign up as a new user, then sign in as the demo account
- [ ] Trigger every permission prompt — verify text and post-denial behavior
- [ ] Complete the primary user flow end-to-end
- [ ] If IAP: purchase in sandbox, then Restore Purchases on a second device
- [ ] Delete account, then verify the account is gone
- [ ] Uninstall and reinstall — no stale state issues

---

## Contributing

This list grows from real rejection experience. If you have been rejected for something not covered here — or you have a tip that saved you a round of review — please open a PR. Add the item under the most appropriate section, link the relevant App Review Guideline number when possible, and keep entries terse and actionable.

### Style guide for contributions

- Use checkbox items: `- [ ] Description`
- Reference guideline numbers when applicable: `(Guideline 3.1.1)`
- Prefer concrete actions over vague advice ("Test on iPhone SE" beats "Test on small devices")
- One concern per checkbox; split compound items
- Avoid duplicating existing items — extend instead

### Roadmap

- `GOOGLE_PLAY_CHECKLIST.md` — Play Store equivalent
- `MACOS_CHECKLIST.md` — Mac App Store specifics
- `VISIONOS_CHECKLIST.md` — visionOS-specific review notes
- Per-language localization tips
