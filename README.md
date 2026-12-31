<div align="center">
<img src="docs/logo/play-icon.png" width="30%">
 
 # FloraScan for Android

**AI-powered flower recognition and botanical reference, designed for offline use.**


<p align="center">
  <a href="https://github.com/ASHQEELA/FloraScan-Android/releases/latest">
    <img src="https://img.shields.io/github/v/release/ASHQEELA/FloraScan-Android?sort=semver&display_name=tag&style=flat-square&color=2E5B44&label=Latest%20Release" alt="Latest Release">
  </a>
  <a href="https://github.com/ASHQEELA/FloraScan-Android/releases">
    <img src="https://img.shields.io/github/downloads/ASHQEELA/FloraScan-Android/total?style=flat-square&color=2E5B44&label=Downloads" alt="Total Downloads">
  </a>
  <img src="https://img.shields.io/badge/Platform-Android-2E5B44?style=flat-square&logo=android" alt="Android">
  <img src="https://img.shields.io/badge/Built%20with-Flutter-02569B?style=flat-square&logo=flutter" alt="Built with Flutter">
</p>

</div>
FloraScan is an Android application built with Flutter that brings flower recognition and botanical information to mobile devices. Its core recognition experience runs on-device using MobileNetV3-Large, ONNX Runtime, and the Oxford Flowers102 category set.


## Download

<a href="https://github.com/ASHQEELA/FloraScan-Android/releases/latest">
  **See and Download the latest Android release**
</a>

Open the [latest release](https://github.com/ASHQEELA/FloraScan-Android/releases/latest), review its release notes, and download the APK listed under **Assets**.

| APK | Intended device |
|---|---|
| `FloraScan-1.0.x-arm64-v8a-release.apk` | Most modern 64-bit Android phones |
| `FloraScan-1.0.x-armeabi-v7a-release.apk` | Compatible 32-bit ARM devices |
| `FloraScan-1.0.x-x86_64-release.apk` | Compatible x86-64 Android devices |

Only download APKs from this repository's official Releases page. If you are unsure which build your device supports, use the **arm64-v8a-release.apk**.

### Installation

1. Download the APK that matches your device.
2. Open the downloaded file using your browser or file manager.
3. If Android asks, allow that app to install unknown apps.
4. Review the installation prompt and install FloraScan.
5. Open the app.

Android menu names can vary by device manufacturer and OS version.

## What FloraScan offers

- **On-device flower recognition** - identifies candidate matches across the 102 Oxford Flowers102 research categories.
- **Camera guidance** - helps users capture suitable images through image-quality checks.
- **Multi-photo recognition** - supports recognition using more than one photo.
- **Botanical reference** - provides flower profiles and reference information.
- **Bilingual assistant** - retrieval-based botanical assistance in English and Bangla.
- **Personal garden** - supports garden organization, care checks, and growth journals.
- **Discovery insights** - includes garden and discovery analytics.
- **Optional online recognition** - can use a configured HTTPS backend.
- **Optional account and synchronization services** - Firebase features are available in builds where enabled.

## Offline-first by design

Offline recognition is the default experience for new installations. Core offline features do not require an account or a paid AI API.

Some features depend on connectivity and configuration:

| Capability | Connectivity |
|---|---|
| On-device flower recognition | Offline |
| Bundled botanical reference | Offline |
| Online recognition | Internet and configured backend |
| Firebase authentication and synchronization | Internet and enabled Firebase configuration |
| Cloud photo backup | Depends on the enabled service |

Online recognition and automatic fallback may transmit submitted photos to the configured server. Cloud synchronization and photo backup are separate services and should be used only when enabled and understood.

## Screenshots

| Home | Recognition | Flower details |
|---|---|---|
| ![Home](docs/screenshots/home.jpg) | ![Recognition](docs/screenshots/recognition.jpg) | ![Flower details](docs/screenshots/flower-details.jpg) |
## Technical overview

| Layer | Technology |
|---|---|
| Mobile application | Flutter |
| On-device model | MobileNetV3-Large |
| Mobile inference | ONNX Runtime |
| Recognition dataset/categories | Oxford Flowers102 |
| Optional inference service | FastAPI |
| Optional account and sync services | Firebase |

FloraScan combines an on-device inference path with optional online services. The availability of individual cloud features depends on the configuration of the published build.

## Recognition limitations and responsible use

FloraScan provides **candidate predictions, not verified botanical identifications**.

- The model is trained around the Oxford Flowers102 categories and may not recognize species outside its supported classes.
- Unrelated objects or unsupported flowers may still receive high prediction scores.
- Do not use predictions to decide whether a plant or flower is safe to eat, touch, or handle.
- Botanical information should be independently verified when accuracy matters.
- Garden reminders are in-app reminders; they should not be treated as guaranteed system notifications.

## Privacy

The core offline recognition experience does not require an account or a paid AI API.

Network-dependent features behave differently from offline features. Online recognition and automatic fallback can send photos to the configured backend. Firebase synchronization and cloud photo backup may process account or application data when those services are enabled.

Review the privacy information supplied with the specific release before enabling network-dependent services.

## Releases and version history

All public Android builds are published through [GitHub Releases](https://github.com/ASHQEELA/FloraScan-Android/releases).

Each release includes:

- A version tag, such as `v1.0.0`.
- A concise summary of changes.
- The APK file or files.
- Supported Android architecture information.
- A SHA-256 checksum for each APK.
- Known issues or important upgrade instructions.

See [all releases](https://github.com/ASHQEELA/FloraScan-Android/releases).

## Research and acknowledgements

FloraScan's recognition categories are based on the Oxford Flowers102 dataset.

- [Oxford Flowers102 — University of Oxford](https://www.robots.ox.ac.uk/~vgg/data/flowers/102/index.html)
- [Flutter](https://flutter.dev/)
- [ONNX Runtime](https://onnxruntime.ai/)
- [FastAPI](https://fastapi.tiangolo.com/)

## Distribution and third-party rights

The availability of this repository does not imply ownership of, or permission to redistribute, third-party datasets, model weights, libraries, or other assets.

Before publishing each build, the maintainer should verify the applicable licenses and redistribution terms for the application, model, datasets, dependencies, and bundled content. Do not publish private signing keys, credentials, or service configuration secrets.

## Support and bug reports

If you encounter a problem:

1. Check the release notes and known issues.
2. Include your Android version and device model.
3. Include the FloraScan version and APK architecture.
4. Describe the steps that reproduce the issue.
5. Attach screenshots or logs only after removing personal or sensitive information.

Report issues through the [GitHub Issues page](https://github.com/ASHQEELA/FloraScan-Android/issues).

## License

FloraScan is distributed under the MIT license with common clause.

See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <strong>FloraScan</strong><br/>
  Flower recognition and botanical discovery, with offline use at its core.
</p>
