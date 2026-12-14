<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=220&section=header&text=Happy%20Birthday%20App&fontSize=46&fontColor=F0F6FC&fontAlignY=38&desc=Native%20Android%20Birthday%20Card%20%E2%80%A2%20Kotlin%20%26%20Jetpack%20Compose&descSize=16&descAlignY=60&descColor=D8EAEC&animation=fadeIn" width="100%" alt="Happy Birthday App Banner" />

<p>
  <img src="https://img.shields.io/badge/Kotlin-2.0.21-396685?style=for-the-badge&logo=kotlin&logoColor=79ADAD&labelColor=21384A" alt="Kotlin 2.0.21" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-BOM%202024.09.00-396685?style=for-the-badge&logo=jetpackcompose&logoColor=79ADAD&labelColor=21384A" alt="Jetpack Compose BOM 2024.09.00" />
  <img src="https://img.shields.io/badge/Material%203-Compose-396685?style=for-the-badge&logo=materialdesign&logoColor=79ADAD&labelColor=21384A" alt="Material 3" />
  <img src="https://img.shields.io/badge/Android-API%2024%E2%80%9336-396685?style=for-the-badge&logo=android&logoColor=79ADAD&labelColor=21384A" alt="Android API 24 to 36" />
  <img src="https://img.shields.io/badge/Gradle-8.13%20KTS-396685?style=for-the-badge&logo=gradle&logoColor=79ADAD&labelColor=21384A" alt="Gradle 8.13 Kotlin DSL" />
  <img src="https://img.shields.io/badge/AGP-8.13.0-396685?style=for-the-badge&logo=androidstudio&logoColor=79ADAD&labelColor=21384A" alt="Android Gradle Plugin 8.13.0" />
</p>

<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#author">Author</a>
</p>

</div>

---

## Overview

**Happy Birthday App** (`com.example.happybirthday`) is a native Android birthday greeting card application built with **Kotlin** and **Jetpack Compose** using **Material 3**.

It demonstrates foundational native Android UI composition by rendering an edge-to-edge full-screen greeting card that layers centered birthday typography over a cropped, translucent celebratory background image, backed by externalized XML string resources and adaptive Material 3 theming.

---

## Features

All capabilities below correspond directly to the current implementation in `app/src/main/`:

- **Edge-to-Edge Full-Screen Layout** — `MainActivity` invokes `enableEdgeToEdge()` and renders the screen inside a full-size Material 3 `Scaffold`.
- **Layered Card Composition** — `GreetingImage` uses a `Box` layout to layer `R.drawable.androidparty` (`ContentScale.Crop`, `alpha = 0.5F`) beneath the foreground text composable.
- **Centered Greeting & Signature Typography** — `GreetingMessage` arranges the birthday headline (`90.sp`, `116.sp` line height) and sender signature (`36.sp`, `18.dp` padding) inside a vertically and horizontally centered `Column`.
- **Externalized String Resources** — Greeting copy is loaded via `stringResource(...)` from `app/src/main/res/values/strings.xml` (`happy_birthday_sam` and `segnatur_text`).
- **Material 3 Theming & Dynamic Color** — `HappyBirthdayTheme` adapts to system light/dark mode (`isSystemInDarkTheme()`) and enables Material You dynamic color schemes on Android 12+ (`API 31+`), with fallback palettes in `Color.kt` and typography in `Type.kt`.
- **Design-Time Compose Preview** — Includes `@Preview(showBackground = true)` (`GreetingPreview`) for inspecting the greeting card directly inside Android Studio.
- **Android Platform Basics** — Configured with RTL layout support (`android:supportsRtl="true"`), adaptive launcher icons (`mipmap-anydpi-v26`), and standard Android backup / data extraction rules.

---

## Tech Stack

| Category | Technology | Version / Configuration |
| :--- | :--- | :--- |
| **Language** | Kotlin (`kotlin-android`, `kotlin-compose`) | `2.0.21` (JVM Target `11`) |
| **UI Framework** | Jetpack Compose (`ui`, `ui-graphics`, `ui-tooling-preview`) | Compose BOM `2024.09.00` |
| **Design System** | Material 3 (`androidx.compose.material3`) | Managed by Compose BOM |
| **AndroidX Core** | `core-ktx`, `lifecycle-runtime-ktx`, `activity-compose` | `1.17.0` / `2.9.4` / `1.11.0` |
| **Android SDK** | `minSdk` / `compileSdk` / `targetSdk` | `24` / `36` / `36` |
| **Build System** | Gradle Wrapper (Kotlin DSL + Version Catalog) | Gradle `8.13` / AGP `8.13.0` |
| **Testing** | JUnit 4, AndroidX JUnit, Espresso Core, Compose UI Test | `4.13.2` / `1.3.0` / `3.7.0` / BOM |

---

## Project Structure

```text
Happy_Birthday_App/
├── app/
│   ├── build.gradle.kts                                   # App module config (SDK 24–36, Compose, deps)
│   ├── proguard-rules.pro                                 # ProGuard / R8 rules
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml                        # App manifest & MainActivity launcher entry
│       │   ├── java/com/example/happybirthday/
│       │   │   ├── MainActivity.kt                        # Entry activity, GreetingImage, GreetingMessage, GreetingPreview
│       │   │   └── ui/theme/
│       │   │       ├── Color.kt                           # Light & dark fallback palette tokens
│       │   │       ├── Theme.kt                           # HappyBirthdayTheme (Dark Mode & Dynamic Color)
│       │   │       └── Type.kt                            # Material 3 Typography definitions
│       │   └── res/
│       │       ├── drawable-nodpi/androidparty.png        # Full-bleed birthday card background graphic
│       │       ├── drawable/                              # Adaptive launcher icon foreground/background vectors
│       │       ├── mipmap-*/                              # Density-specific launcher icons
│       │       ├── values/
│       │       │   ├── colors.xml                         # Base XML color resources
│       │       │   ├── strings.xml                        # App name, birthday greeting, and signature text
│       │       │   └── themes.xml                         # Base Android XML window theme
│       │       └── xml/                                   # Backup & data extraction rule definitions
│       ├── test/java/com/example/happybirthday/
│       │   └── ExampleUnitTest.kt                         # Local JUnit 4 unit test template
│       └── androidTest/java/com/example/happybirthday/
│           └── ExampleInstrumentedTest.kt                 # AndroidX instrumented package context test
├── docs/
│   └── code-review.md                                     # File-by-file static code review & lint notes
├── gradle/
│   ├── libs.versions.toml                                 # Centralized Gradle Version Catalog
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties                      # Pins Gradle 8.13 distribution
├── build.gradle.kts                                       # Top-level plugin declarations
├── settings.gradle.kts                                    # Root project name ("Happy Birthday") & :app include
├── gradle.properties                                      # JVM args, AndroidX, official Kotlin style
├── gradlew                                                # Unix Gradle wrapper script
└── gradlew.bat                                            # Windows Gradle wrapper script
```

---

## Getting Started

### Prerequisites

- **Android Studio** supporting Android Gradle Plugin `8.13.0` and Gradle `8.13`
- **Android SDK Platform 36** (`compileSdk = 36`, `targetSdk = 36`)
- **JDK 17+** (or Android Studio's bundled JetBrains Runtime; compiles Java `11` bytecode)
- An Android emulator or physical device running **Android 7.0 (API 24)** or higher

### 1. Clone the Repository

```bash
git clone https://github.com/omarek386/Happy_Birthday_App.git
cd Happy_Birthday_App
```

### 2. Run in Android Studio

1. Open the cloned `Happy_Birthday_App` directory in **Android Studio**.
2. Wait for **Gradle Sync** to resolve dependencies from `gradle/libs.versions.toml`.
3. Select an Android emulator or connected device (API 24+) and click **Run (`app`)**.
4. To preview the card without launching an emulator, open `app/src/main/java/com/example/happybirthday/MainActivity.kt` and switch to the **Split** or **Design** view to render `GreetingPreview`.

### 3. Build & Test via CLI

**macOS / Linux** *(grant execute permission to the Gradle wrapper once if needed)*:

```bash
chmod +x gradlew

# Assemble the debug APK
./gradlew assembleDebug

# Run local unit tests
./gradlew test

# Run instrumented tests (requires a running emulator or connected device)
./gradlew connectedAndroidTest
```

**Windows (PowerShell / Command Prompt):**

```powershell
# Assemble the debug APK
.\gradlew.bat assembleDebug

# Run local unit tests
.\gradlew.bat test

# Run instrumented tests (requires a running emulator or connected device)
.\gradlew.bat connectedAndroidTest
```

### Customizing the Greeting

- **Greeting & Signature Text:** Edit `happy_birthday_sam` and `segnatur_text` in `app/src/main/res/values/strings.xml`.
- **Background Graphic:** Replace `app/src/main/res/drawable-nodpi/androidparty.png` or adjust `alpha` / `ContentScale` in `GreetingImage` inside `MainActivity.kt`.

---

## Author

<div align="center">

### **Omar Khalifa**
**Mobile & Full-Stack Developer** • Alexandria, Egypt

<p>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-396685?style=for-the-badge&logo=googlechrome&logoColor=79ADAD&labelColor=21384A" alt="Portfolio" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=79ADAD&labelColor=21384A" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-396685?style=for-the-badge&logo=gmail&logoColor=79ADAD&labelColor=21384A" alt="Email" />
  </a>
  <a href="https://github.com/omarek386">
    <img src="https://img.shields.io/badge/GitHub-omarek386-396685?style=for-the-badge&logo=github&logoColor=79ADAD&labelColor=21384A" alt="GitHub" />
  </a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=120&section=footer" width="100%" alt="Footer Wave" />

</div>
