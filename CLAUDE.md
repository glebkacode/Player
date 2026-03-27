# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run Commands

```bash
# Build debug APK
./gradlew assembleDebug

# Build release APK
./gradlew assembleRelease

# Run unit tests
./gradlew test

# Run a single unit test class
./gradlew testDebugUnitTest --tests "com.example.player.ExampleUnitTest"

# Run instrumented tests (requires device/emulator)
./gradlew connectedAndroidTest

# Clean build
./gradlew clean
```

## Architecture

Single-module Android app (`com.example.player`) using:

- **Single Activity pattern** — `MainActivity` extends `ComponentActivity`, uses Compose `setContent`
- **Jetpack Compose** with Material Design 3 for UI
- **Dynamic theming** — supports Material You (Android 12+) with dark/light mode
- **Version catalog** — dependencies managed in `gradle/libs.versions.toml`

Build targets: minSdk 24, targetSdk 36, compileSdk 36, Kotlin 2.0.21, Gradle 9.1.0, AGP 9.0.1, Java 11.
