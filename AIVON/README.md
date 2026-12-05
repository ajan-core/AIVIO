# AIVON — Android phone-use AI agent

This branch holds the AIVON Android build configuration. It intentionally leaves the repository's `main` branch untouched.

## Build

The GitHub Actions workflow checks out the MIT-licensed [OpenPhoneUse](https://github.com/joungminsung/OpenPhoneUse) Android source at the pinned commit `550d6d8015b2e3c15abe2e6e6a951a8c21c7057d`, applies AIVON's app label, application ID and original adaptive launcher icon, runs unit tests and lint, then builds and verifies a debug-signed APK.

The source project supplies the Android AccessibilityService phone agent, provider selection, voice dictation, task progress/stop controls and confirmation gates for sensitive actions. AIVON keeps the upstream MIT license and attribution; it is an independent rebrand and is not affiliated with the upstream author or any AI provider.

## APK signing

The workflow produces an Android **debug-signed** APK so it can be installed for testing. It is not a Play Store production release. A production release must be signed with a private release key controlled by the app owner; never commit that key or its passwords to this repository.

## Important

- Android 11+ (API 30+) is required by the upstream project.
- The app needs the user to enable its Accessibility service to operate other apps.
- The user chooses and configures an AI provider/model. Provider use may require a paid plan or API key.
- Voice input requires microphone permission and a compatible Android speech-recognition service.
- The app asks for confirmation before sensitive actions; do not bypass those safeguards.

## License and attribution

The upstream source is MIT-licensed. See the upstream [LICENSE](https://github.com/joungminsung/OpenPhoneUse/blob/main/LICENSE) and [repository](https://github.com/joungminsung/OpenPhoneUse). This branch's workflow and AIVON build configuration are provided as project-specific changes.


## Build pipeline

The repository's `.github/workflows/aivon-android-build.yml` prepares the Android SDK, applies AIVON branding, runs tests and lint, verifies the debug APK signature, and uploads the installable test APK as a GitHub Actions artifact for 14 days. A successful build is required before calling any APK ready.
