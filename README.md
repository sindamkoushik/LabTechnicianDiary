# Lab Technician Diary (100% Offline Native Android Application)

A complete native Android application built with **Kotlin**, **Jetpack Compose (Material 3)**, **Room (SQLite)**, **Hilt**, **CameraX**, **Android Photo Picker**, **Android PdfDocument**, and **DataStore** for recording, searching, exporting, and backing up daily laboratory technician activities completely offline.

## Key Guarantees
- **100% Offline**: Zero `INTERNET` permission in `AndroidManifest.xml`, no Firebase, no cloud sync, no ads, no analytics, no login. Works identically in Airplane Mode.
- **Permanent Local Storage**: Room/SQLite database + private internal storage (`filesDir/photographs/` and `filesDir/signatures/`) with database transactions and foreign-key cascade rules.
- **Immutable Creation Timestamps**: Automatically captures device system date, time, day, and epoch milliseconds on entry creation; editing updates only `last_modified_timestamp` and records an audit log entry.
- **System Clock Note**: Timestamps originate from the Android device's system clock; manually changing the device clock will affect newly captured timestamps.
- **Offline PDF Reports**: Native `android.graphics.pdf.PdfDocument` generates print-ready A4 individual entry PDFs and consolidated date-wise diary reports with photographs, both signatures, and page numbers.
- **Complete Offline Backup & Restore**: Exports a validated `.zip` package (checkpointed SQLite database, SHA-256 checksum, photographs, signatures, settings, and metadata) via Android Storage Access Framework (SAF) and restores with automatic rollback protection.

## Documented Dependency Versions (`gradle/libs.versions.toml`)
| Component | Version |
| :--- | :--- |
| Android Gradle Plugin (AGP) | `8.7.3` |
| Kotlin | `2.0.21` |
| KSP | `2.0.21-1.0.27` |
| Compile / Target SDK | `35` (Min SDK `26`) |
| Jetpack Compose BOM | `2024.12.01` |
| Navigation Compose | `2.8.5` |
| Room Database | `2.6.1` |
| Hilt DI | `2.52` |
| CameraX | `1.4.1` |
| DataStore Preferences | `1.1.1` |
| Coil Compose | `2.7.0` |
| Biometric | `1.1.0` |

## How to Build Debug & Release APKs

### Prerequisites
- **Android Studio Ladybug (2024.2+)** or newer with **JDK 17** and **Android SDK 35**.

### 1. Build Debug APK (for Testing)
1. Unzip `LabTechnicianDiary.zip` and open the `LabTechnicianDiary` folder in Android Studio.
2. Allow Gradle sync to download dependencies (internet is only needed at build time; the resulting APK runs 100% offline).
3. Build via Android Studio (**Build → Build Bundle(s) / APK(s) → Build APK(s)**) or CLI:
   ```bash
   ./gradlew assembleDebug
   ```
   Output: `app/build/outputs/apk/debug/app-debug.apk`

### 2. Configure Release Signing & Build Release APK
Never hardcode keystore passwords in source code. Generate a dedicated keystore:
```bash
keytool -genkey -v -keystore release-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias labdiary
```
Copy `keystore.properties.example` to `keystore.properties` (already gitignored) and enter your credentials:
```properties
storeFile=../release-keystore.jks
storePassword=YOUR_STORE_PASSWORD
keyAlias=labdiary
keyPassword=YOUR_KEY_PASSWORD
```
Then build the signed Release APK:
```bash
./gradlew assembleRelease
```
Output: `app/build/outputs/apk/release/app-release.apk`

### 3. Run Unit & Instrumented Tests
```bash
./gradlew testDebugUnitTest
./gradlew connectedDebugAndroidTest
```

## Backup & Data Safety Reminder
Because all data is stored strictly offline inside Android private application storage, uninstalling the application or clearing app data in Android Settings will erase stored entries. Use **Dashboard → Backup & Restore → Export Complete Offline Backup (.ZIP)** regularly and keep copies on external storage or a lab PC.
