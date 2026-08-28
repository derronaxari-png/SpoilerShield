# SpoilerShield

A prototype Android app for an anti-spoiler filter that can protect the user across installed apps using an Android Accessibility Service.

## What this prototype includes

- A Material 3 onboarding screen
- Accessibility Service setup flow to enable the filter
- A basic keyword-based spoiler detection skeleton for text content
- Android project scaffolding with Kotlin and Jetpack Compose

## Important platform note

True system-wide filtering across all apps is limited by Android platform policy. This project demonstrates the correct architecture for an accessibility-based filter, but production deployment requires a real-device test flow, explicit user consent, and careful attention to privacy and accessibility rules.

## Setup

1. Install Android Studio with the Android SDK.
2. Open this folder in Android Studio.
3. Let Gradle sync complete.
4. Run the app on a device or emulator.
5. Open[gradle.properties](gradle.properties) Settings > Accessibility > SpoilerShield and enable the service.

## Next milestone

The next version should include:

- User-defined spoiler keyword lists
- Keyword normalization for punctuation and case differences
- UI to add/remove watched titles and sports matches
- A better masking approach for text nodes and video/audio filtering
- A production-ready privacy policy and accessibility permission flow
