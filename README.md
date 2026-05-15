# ManaKelsa

A professional Android application built using Kotlin and XML Views.

## Project Overview
ManaKelsa is structured using the standard Android recommended architecture, focusing on clean code and separation of concerns.

## Technical Stack
- **Language:** Kotlin
- **UI:** XML Layouts (AppCompat)
- **Minimum SDK:** 24
- **Target SDK:** 36
- **Build System:** Gradle (Kotlin DSL)

## Project Structure
```text
ManaKelsa/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/manakelsa/  # Kotlin Source Code
│   │   │   │   └── MainActivity.kt
│   │   │   ├── res/                         # Android Resources
│   │   │   │   ├── layout/                  # XML Layouts
│   │   │   │   ├── values/                  # Strings, Colors, Themes
│   │   │   │   └── mipmap/                  # App Icons
│   │   │   └── AndroidManifest.xml          # App Manifest
│   ├── build.gradle.kts                     # App-level build config
├── gradle/                                  # Gradle Wrapper & Version Catalog
├── build.gradle.kts                         # Project-level build config
└── settings.gradle.kts                      # Project settings
```

## How to Build
1. Clone the repository.
2. Open the project in Android Studio.
3. Sync Gradle.
4. Run the `:app:assembleDebug` task to generate the APK.

## License
This project is for internal/educational use.
