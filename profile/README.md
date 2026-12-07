# Ulaq

**Self-managed Firebase Cloud Messaging (FCM) push control plane & official SDKs — with zero vendor lock-in.**

[Console](https://ulaq.io) · [Documentation](https://docs.ulaq.io) · [Live API Playground](https://playground.ulaq.io)

---

Ulaq sits directly on top of your own Firebase Service Account and adds reusable templates, scheduled delivery, cross-platform collapse/replace via a single `nid`, real-time HMAC-signed delivery/open telemetry, multi-device `userId` fan-out, webhooks, and IP/CIDR-scoped API keys.

## Official SDKs

| Platform | Repository | Package | Install |
| --- | --- | --- | --- |
| **Flutter** | [ulaqio/ulaq.flutter](https://github.com/ulaqio/ulaq.flutter) | [![pub package](https://img.shields.io/pub/v/ulaq)](https://pub.dev/packages/ulaq) [![pub points](https://img.shields.io/pub/points/ulaq)](https://pub.dev/packages/ulaq/score) | `flutter pub add ulaq` |
| **Android (Kotlin)** | [ulaqio/ulaq.android](https://github.com/ulaqio/ulaq.android) | [![Maven Central](https://img.shields.io/maven-central/v/io.ulaq/ulaq-android)](https://central.sonatype.com/artifact/io.ulaq/ulaq-android) | `implementation("io.ulaq:ulaq-android:1.0.0")` |
| **iOS (Swift / NSE)** | [ulaqio/ulaq.ios](https://github.com/ulaqio/ulaq.ios) | ![SwiftPM](https://img.shields.io/badge/SwiftPM-1.0.0-F05138) | `https://github.com/ulaqio/ulaq.ios` |
| **Web (JS / TS)** | [ulaqio/ulaq.web](https://github.com/ulaqio/ulaq.web) | [![npm](https://img.shields.io/npm/v/%40ulaq.io%2Fweb)](https://www.npmjs.com/package/@ulaq.io/web) | `npm install @ulaq.io/web` |

## Why Ulaq?

- **Zero Vendor Lock-In:** Every push is dispatched through your own Firebase project — your tokens and data stay yours.
- **Isolated Workloads:** Sending (`send.ulaq.io`), device telemetry (`stats.ulaq.io`), CDN (`cdn.ulaq.io`), and the console (`ulaq.io`) run as independent services so receipt spikes never stall delivery.
- **HMAC-Signed Client Telemetry:** Mobile and web apps never embed an API key — they sign `/hi`, `/n/:nid`, and `/topic` requests with a telemetry-only `statsKey`.
- **Native Background Receipts & Offline Queue:** Android (`UlaqMessagingReceiver`), iOS (`UNNotificationServiceExtension`), Flutter, and Web SDKs track delivered/opened receipts with 24h `/hi` deduplication and 48h offline retries.

## Links

- **Website & Console:** https://ulaq.io
- **SDK Setup & API Reference:** https://docs.ulaq.io
- **Interactive API Playground:** https://playground.ulaq.io
- **Contact:** dev@ulaq.io
