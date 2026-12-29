# APPIN1HOUR

Developed by Dr. Zeeshan Bhatti

## Overview
`APPIN1HOUR` (app name: `APP IN 1 HOUR`, package: `com.drzeeshan.appin1hour`) is a minimal starter Android Studio Java project featuring a single `MainActivity` and a `ConstraintLayout` displaying a centered `"Hello World!"` `TextView`.

## Learning Objectives
- Understanding the standard Android Studio project structure and Gradle Kotlin DSL setup.
- Creating an entry-point `Activity` with `AppCompatActivity`.
- Using `EdgeToEdge.enable()` and `WindowInsetsCompat` for modern system bar padding.
- Centering views in a `ConstraintLayout`.

## Technologies Used
- **Language:** Java (Java 11)
- **UI & Layouts:** XML, `ConstraintLayout`
- **AndroidX Libraries:** `appcompat` (1.7.1), `activity` (1.11.0), `constraintlayout` (2.2.1)
- **Design:** Material Components (`com.google.android.material:material` 1.13.0)
- **Build System:** Gradle 8.13 (Kotlin DSL) with Android Gradle Plugin 8.11.2
- **Testing Dependencies:** JUnit 4, AndroidX JUnit, Espresso

## Project Features
- Single-activity starter application (`MainActivity`).
- Edge-to-edge display handling with system bar insets listener.
- Centered `"Hello World!"` `TextView` defined in `activity_main.xml`.

## Project Structure
```text
APPIN1HOUR/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/drzeeshan/appin1hour/
│       │   └── MainActivity.java
│       └── res/
│           ├── layout/activity_main.xml
│           └── values/strings.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Requirements
- **Android Studio:** Compatible with AGP 8.11.2 (exact version Not specified in project files)
- **JDK:** Java 11 (`sourceCompatibility` / `targetCompatibility` = `JavaVersion.VERSION_11`)
- **Gradle:** 8.13 (configured via Gradle Wrapper)
- **Android SDK:** `minSdk 24`, `compileSdk 36`, `targetSdk 36`

## How to Run
1. Clone or download this repository.
2. Open **Android Studio** and select **Open**.
3. Choose the `APPIN1HOUR` project folder.
4. Wait for Gradle Sync to finish (Android Studio will automatically generate `local.properties`).
5. Run the project on an emulator or physical device running Android 7.0 (API 24) or higher.

## Educational Purpose
This project is a foundational starter template used for educational instruction in Android application development.

## Author
Dr. Zeeshan Bhatti

GitHub:
https://github.com/DrZeeshanBhatti
