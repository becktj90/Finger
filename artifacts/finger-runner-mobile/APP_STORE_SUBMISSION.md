# Finger Runner — App Store Submission Guide

This package is now configured for a store build. This doc covers what's
already done and the steps you (the account holder) run once you have Apple
Developer and Google Play Console accounts.

## What's configured

- `app.json`
  - `name`: "Finger Runner" (store display name)
  - `ios.bundleIdentifier` / `android.package`: `com.becktj90.fingerrunner`
  - `ios.buildNumber`: "1", `android.versionCode`: 1
  - `ios.infoPlist.ITSAppUsesNonExemptEncryption: false` — skips the App Store
    Connect export-compliance question (the app uses no custom encryption).
  - `android.adaptiveIcon` — a properly padded foreground
    (`assets/images/adaptive-icon-foreground.png`) generated from the app icon
    so it isn't clipped by circular/squircle launcher masks.
  - `expo-splash-screen` config plugin (replaces the deprecated top-level
    `splash` key).
  - `extra.privacyPolicyUrl` — points at the generated privacy policy page.
  - Removed `expo-location` and `expo-image-picker` — unused scaffold
    dependencies that would otherwise auto-inject location/camera/photo
    permission strings into the native builds and complicate both Apple
    review and the Play Console Data Safety form for a game that only reads
    and writes local high scores.
- `eas.json` — build profiles (`development`, `preview`, `production`) and a
  `submit` profile scaffold for `eas submit`.
- `package.json` — `eas:build:ios`, `eas:build:android`, `eas:submit:ios`,
  `eas:submit:android` scripts, plus `eas-cli` as a devDependency so
  `pnpm exec eas ...` works without a global install.
- Privacy policy page: `Finger-Runner/privacy-policy.html` (the sibling web
  repo, already GitHub Pages-hosted) — will be live at
  `https://becktj90.github.io/Finger-Runner/privacy-policy.html` once that
  branch is deployed to Pages.

## One-time setup (you run these)

1. **Apple Developer Program** ($99/yr) — create the app in App Store Connect
   with bundle ID `com.becktj90.fingerrunner`.
2. **Google Play Console** ($25 one-time) — create the app, package name
   `com.becktj90.fingerrunner`.
3. **Expo/EAS account** — `pnpm exec eas login`, then `pnpm exec eas init`
   from `artifacts/finger-runner-mobile/` to link this project to an EAS
   project (writes `extra.eas.projectId` into `app.json`).
4. Fill in `eas.json`'s `submit.production` block:
   - `ios.appleId`, `ios.ascAppId` (App Store Connect app's numeric ID),
     `ios.appleTeamId`.
   - `android.serviceAccountKeyPath` — a Google Play service-account JSON key
     with Play Console API access (see EAS docs for generating one). This
     path is gitignored; never commit the key.

## Build & submit

```bash
cd artifacts/finger-runner-mobile

# iOS
pnpm run eas:build:ios
pnpm run eas:submit:ios

# Android
pnpm run eas:build:android
pnpm run eas:submit:android
```

EAS handles native signing (managed credentials) unless you opt to supply
your own certificates/keystore.

## Store listing checklist

- **Category**: Games > Arcade
- **Age rating**: Everyone / 4+ (no violence, no user-generated content, no
  network features, no ads, no in-app purchases)
- **Privacy policy URL**: `https://becktj90.github.io/Finger-Runner/privacy-policy.html`
- **Description** (short, adapt as needed):
  > Dodge mailboxes, hydrants, and dogs as a finger sprinting alongside a
  > moving car window. Jump, slide, and double-jump to rack up distance and
  > coins. No ads, no accounts, no network required — just quick 2-5 minute
  > runs.
- **Keywords**: runner, arcade, endless runner, casual, offline game
- **Screenshots**: capture from a simulator/device at minimum:
  - iOS: 6.7" (iPhone 15 Pro Max) and 6.5"/5.5" if targeting older devices
  - Android: phone screenshots (min 2, up to 8), 16:9 or 9:16
- **App icon**: `assets/images/icon.png` (1024×1024, already alpha-free —
  required by App Store Connect)
- **Data safety (Play Console)**: declare "No data collected" — the app has
  no network requests; AsyncStorage is local-only.
- **Export compliance (App Store Connect)**: "No" custom encryption (already
  set via `ITSAppUsesNonExemptEncryption: false`).

## Not yet done (optional follow-ups)

- The app icon's own artwork has a white margin baked in from generation;
  it works fine as-is but a designer pass to make the character bleed to the
  edges would look more polished at small sizes.
- Several other scaffold dependencies (`expo-blur`, `expo-glass-effect`,
  `expo-linear-gradient`, `expo-symbols`, `expo-image`, `expo-constants`,
  `@stardazed/streams-text-encoding`, `@ungap/structured-clone`,
  `@workspace/api-client-react`, `zod`, `zod-validation-error`,
  `@tanstack/react-query`) are unused by this game screen. They don't
  request runtime permissions so they aren't a store-review blocker, but
  trimming them would shrink the binary.
