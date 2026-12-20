---
name: nolmu
description: "Add or maintain Nolmu deep links in a mobile app (Flutter, Expo, React Native, native iOS or Android): link domains, Associated Domains, Android intent filters, the Nolmu SDK, routing and deferred links. Use whenever the task mentions Nolmu, nolmu.link, deep links, universal links or app links in a project that uses Nolmu."
---

# Nolmu deep links

Nolmu is a hosted deep-link service. It hosts each app's links on `<subdomain>.nolmu.link` and
`<subdomain>.nlmu.link` (and on the app's own domains, if it has any), serves the
`apple-app-site-association` and `assetlinks.json` files for them, and shows a landing page with the store
buttons to people without the app. The app side is small: declare the domains, add the Nolmu SDK, open the
right screen.

Each app also gets a link page at `https://<subdomain>.nolmu.link`, where wrong links land too. The
developer designs it in the dashboard (Link page). It has no API; don't build one in the app.

Agent docs: https://docs.nolmu.com/llms.txt (index), https://docs.nolmu.com/llms-full.txt (all). Every page also comes as plain
Markdown: add `.md` to its address (https://docs.nolmu.com/docs/sdks/flutter.md). Read the stack's page before editing,
and copy code from the Markdown version.

## The app's facts

The app's subdomain, link domains, iOS app ID and Android package come from the Nolmu dashboard
(app.nolmu.com, the app's Overview, "Set up with an AI agent"). The developer pastes them in a prompt.
Save them in this project's agent file under "Nolmu" so later sessions have them. Never invent them: if
they are missing, ask the developer.

## If the app isn't on Nolmu yet

Guide the developer one step at a time:
1. Create a free account at https://app.nolmu.com (email code, no card).
2. Add the app there. Suggest a subdomain from the app's name (lowercase letters, numbers, hyphens), like
   `brewbird` for `brewbird.nolmu.link`.
3. Read this project's iOS bundle ID and Android package name for the developer to paste in
   the app's Get started list with the Apple Team ID (developer.apple.com, Membership details) and the
   release key's SHA-256 (Play Console, Protected with Play, Manage Play app signing). Steps: https://docs.nolmu.com/docs/guides/app-details
   The Play app signing key exists only after the first build is uploaded to Play Console, and it is not
   the upload key. Order: create the app in Play Console, upload a build (internal testing), copy the
   app signing key's SHA-256, add it in Nolmu. Easiest: the App signing page (Protected with Play, Manage
   Play app signing) has a "Digital Asset Links JSON" box at the bottom; the developer pastes it whole into
   Nolmu's fingerprints box. By hand, the right one is the Classical key's SHA-256 under App signing key,
   not the post-quantum key's or the upload key's. Don't host that file
   in this project; Nolmu serves it. Guide: https://docs.nolmu.com/docs/guides/google-play-testing
4. Ask for the subdomain from the dashboard, then continue below.

## Setup

1. **Find the stack** (Flutter, Expo, React Native, native iOS, native Android) and say which before editing.
2. **iOS**: add the Associated Domains capability with `applinks:<domain>` for every link domain to the
   app target's entitlements. Flutter: `ios/Runner/Runner.entitlements`; if the project has no
   entitlements file yet, also add `CODE_SIGN_ENTITLEMENTS = Runner/Runner.entitlements;` to the Runner
   target's Debug, Release and Profile build settings in `project.pbxproj` (otherwise the file is ignored).
   Set `FlutterDeepLinkingEnabled` to NO in Info.plist so Flutter's router doesn't consume the link. Guide: https://docs.nolmu.com/docs/platforms/ios
3. **Android**: in the activity that opens the app, one `<intent-filter android:autoVerify="true">` with
   the VIEW action, the DEFAULT and BROWSABLE categories, and `<data android:scheme="https"
   android:host="<domain>" />` for every link domain. Flutter: set `flutter_deeplinking_enabled` to
   false in the manifest's meta-data. Guide: https://docs.nolmu.com/docs/platforms/android
4. **SDK**
   - **Flutter**: run `flutter pub add nolmu` (https://pub.dev/packages/nolmu).
     Create one client at startup: `final nolmu = Nolmu(subdomain: '<subdomain>', domains: ['<own domain>']);`
     (no `domains` without an own domain), subscribe to `nolmu.links`, then call
     `nolmu.start()`. Navigate with the app's router to `link.location` (the screen path with its
     parameters; `router.go(link.location)` with go_router, `navigatorKey.currentState?.pushNamed(link.location)`
     with plain Navigator). Requirements: package 0.2.0 or later (it adds the Android `INTERNET`
     permission, which Flutter adds to debug builds only; on an older version add it to the manifest),
     Android `minSdk` 24, iOS 15, and `flutter_deeplinking_enabled` false. Listen to `nolmu.errors` to
     see why a link wasn't delivered (unknown link, network, server). Guide: https://docs.nolmu.com/docs/sdks/flutter
   - **Expo and React Native**: `npx expo install @nolmu/react-native expo-application expo-clipboard
     @react-native-async-storage/async-storage`. In `app.json` add the plugin `["@nolmu/react-native",
     { "subdomain": "<subdomain>", "customDomains": ["<own domain>"] }]` (it does steps 2 and 3). Client:
     `createNolmu({ subdomain, domains })`. Expo Router: export `nolmu.redirectSystemPath` as
     `redirectSystemPath` from `app/+native-intent.tsx`; otherwise `useNolmuLinks`. Use a dev build, not
     Expo Go. Guide: https://docs.nolmu.com/docs/sdks/expo
   - **Native iOS or Android**: resolve incoming links with the Resolve API: https://docs.nolmu.com/docs/api/resolve
5. **Deferred links**: on the first launch after install, check for the link that brought the person to
   the store (`nolmu.checkDeferredLink()` in both SDKs; on iOS, when it asks for a paste, show the
   ready-made `NolmuPasteScreen` with the app's own title and colours, or `NolmuPasteButton` in a screen of
   the app's own; see the SDK guide). On Android a found link also arrives on `links`: if links already open
   from there, don't open it again from the result.
6. **Finish**: list every changed file and how to test: on a real phone, tap
   `https://<subdomain>.nolmu.link/<path>` for a link the developer created in the dashboard.

## Moving from Firebase Dynamic Links

If the project still uses Firebase Dynamic Links (Flutter `firebase_dynamic_links`, React Native
`@react-native-firebase/dynamic-links`, iOS `FirebaseDynamicLinks`, Android `firebase-dynamic-links`):
1. Remove that package and its link handling, and open screens from the Nolmu SDK's `links` instead.
   Google shuts the service down on 11 January 2027; after that it delivers no links. Until then, old
   page.link links still reach only app versions that keep the Firebase SDK.
2. Remove `*.page.link` from the Associated Domains and the intent filter: Google owns that domain and it
   can't move. Keep the app's own link domain only if the developer adds it in the Nolmu dashboard (Domains).
3. Tell the developer the old links can be brought back in the dashboard (Links, Import: the Google Takeout
   export, or pasted long links). Each comes back with the same path and screen. Code that read Firebase's
   deep link can read the same address from `link.params['deep_link']` (Flutter) or
   `link.params.deep_link` (React Native) on imported links. Guide: https://docs.nolmu.com/docs/guides/firebase-migration
4. A server that made links with Firebase's `shortLinks` API can call
   `https://api.nolmu.com/v1/shortLinks` with the same body and a Nolmu API key in the
   `Authorization: Bearer` header (never `?key=`). Server only. Guide: https://docs.nolmu.com/docs/api/links

## Rules

- Use Nolmu's hosted links and the Nolmu SDK. Don't build a link resolver, redirect server or
  verification-file hosting, and don't serve `apple-app-site-association` or `assetlinks.json` for Nolmu
  domains from this project: Nolmu serves them.
- Every link domain stays in both the iOS Associated Domains and the Android intent filter. When the
  developer adds a domain in the dashboard, add it in both places (Expo: the plugin's `customDomains`) and to the SDK client's `domains`.
- Never put a Nolmu API key in the app. API keys are only for servers (https://docs.nolmu.com/docs/api).
- Treat link parameters as untrusted input: validate them before use.
- Keep the app's routing and code style; make the smallest change that works.
- Use only APIs in the Nolmu docs; ask instead of guessing.
- Links are created in the Nolmu dashboard or from a server with the REST API (Node.js:
  `@nolmu/api`), not in the app.
- Stop and tell the developer when a step needs them: Apple Developer, Play Console (signing
  fingerprints) or the Nolmu dashboard (app details, domains, links).

## When links don't open the app

Check in order: the dashboard's setup checks; a release build that opens the app but not the screen
(Android `INTERNET` permission, see `nolmu.errors`); every domain in Associated
Domains and the intent filter; the release signing key's SHA-256 in the dashboard (Play Console, App
integrity, App signing); a fresh install on iOS (Apple caches the file). Guide: https://docs.nolmu.com/docs/guides/troubleshooting
