<div align="center">

<img src="docs/media/logo.svg" alt="DIPANGKAR" width="104" />

<img src="docs/media/banner.svg" alt="DIPANGKAR — Your phone. Your AI assistant. Your control." width="100%" />

# DIPANGKAR

### Your phone. Your AI assistant. Your control.

**A mobile-first AI agent project focused on helping you chat, research, work with files, browse the web, and operate Android apps—with user control at the center.**

[![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Build](https://github.com/dipangkarmili76-ui/Mika/actions/workflows/test-apk.yml/badge.svg?branch=main)](https://github.com/dipangkarmili76-ui/Mika/actions/workflows/test-apk.yml)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

[**Explore the repository**](https://github.com/dipangkarmili76-ui/Mika) · [**Builds & Actions**](https://github.com/dipangkarmili76-ui/Mika/actions) · [**Upstream project: Mika**](https://github.com/wangzan101/Mika)

</div>

---

## About DIPANGKAR

DIPANGKAR is an Android AI assistant project built from the open-source [Mika](https://github.com/wangzan101/Mika) codebase. The goal is to shape a useful, capable and privacy-conscious assistant experience for everyday mobile work.

This repository is an actively evolving project. The underlying Mika codebase provides the current app foundation; DIPANGKAR-specific branding and future changes are being developed separately and should not be confused with features that have not yet been implemented.

## What the current app foundation supports

Depending on Android version, device compatibility, configuration and the selected model provider, the inherited Mika app foundation includes:

- **AI conversations** — interact with a model provider you configure.
- **Web browsing** — ask the assistant to research and summarize web content.
- **Phone files and computing** — work with supported files and run tasks in its on-device Linux sandbox.
- **Android app operation** — use the phone-control setup flow and supported accessibility/background-screen capabilities.
- **Voice input** — use supported speech input options.
- **Memory and automation** — use the app's existing preference-memory and scheduled-task capabilities.

Some operations require additional setup, permissions, a compatible device, or a provider account/API key. Model providers may charge separately for their services.

## Android compatibility

| Capability | Requirement |
|---|---|
| Chat, web and files | Android 10 or later |
| Operating other Android apps | Android 12 or later |
| Recommended experience | Android 14 or later |
| Linux sandbox | Compatible arm64 device |

Actual compatibility depends on the device and Android build. Use the app's compatibility self-check before relying on phone-control features.

## Get started

1. Open the [GitHub Actions page](https://github.com/dipangkarmili76-ui/Mika/actions).
2. Select a successful **Mika Dev APK** workflow run.
3. Download its APK artifact, extract it, and install the debug APK on your Android device.
4. Open the app and follow its in-app setup instructions.
5. Configure a supported model provider in Settings. Provider usage may incur charges.

> **Build availability:** APK artifacts are produced only when the relevant GitHub Actions workflow completes successfully. A running or failed workflow does not mean an APK is ready.

## Build from source

This project uses Gradle and the Android Gradle Plugin. From a compatible development environment with the Android SDK installed:

```bash
./gradlew :app:testDebugUnitTest :app:assembleDebug -PdevInstall
```

The development build uses the dev application ID configured by the project. See the [Gradle workflow](.github/workflows/test-apk.yml) for the automated build steps.

## Privacy and safety

- Review the privacy behavior of the selected model provider before sending it personal information.
- API keys and permissions should be managed carefully; never commit secrets, tokens, or private configuration files to this repository.
- Android app automation can make mistakes. Review important actions yourself, especially messages, calls, purchases, account changes and data deletion.
- Do not use automation in ways that violate an app's terms or put accounts or other people at risk.

## Project direction

The longer-term DIPANGKAR direction includes a more distinctive product identity, a polished Android experience, stronger coding and research workflows, and a wake-phrase voice assistant. These are project goals—not a claim that every item is already implemented in this repository.

## Credits and open-source foundation

DIPANGKAR is currently based on **[Mika](https://github.com/wangzan101/Mika)** by its original authors and contributors. The upstream project provides the existing Android agent implementation and documentation. This repository retains the upstream project's code and documentation where applicable.

Please review [NOTICE](NOTICE), [LICENSE](LICENSE), and [third-party component notices](licenses/THIRD_PARTY_NOTICES.md) for attribution and licensing details. Third-party dependencies and model/provider services may have their own terms.

---

<div align="center">

**DIPANGKAR — building a more capable AI assistant for Android.**

</div>
