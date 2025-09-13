# Project Overview

This is a simple Android application built with Kotlin. It appears to be a basic template app created by Android Studio, demonstrating navigation between two fragments.

**Key Technologies:**

*   **Language:** Kotlin
*   **Framework:** Android
*   **Build Tool:** Gradle
*   **UI:** Android Views with View Binding and navigation component.

**Architecture:**

The app consists of a single `MainActivity` that hosts a navigation graph. The navigation graph manages two fragments: `FirstFragment` and `SecondFragment`. The user can navigate between these two fragments using buttons.

# Building and Running

**Build:**

```bash
./gradlew build
```

**Run:**

To run the app, you can use Android Studio to deploy it to an emulator or a physical device. Alternatively, you can build an APK and install it using ADB:

```bash
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

**Test:**

This project does not currently contain any unit or instrumented tests. To run tests, you would typically use the following command:

```bash
./gradlew test
```

# Development Conventions

*   **Language:** The project uses Kotlin.
*   **Null Safety:** The code uses null-safe practices with `_binding` and the `binding` property pattern.
*   **View Binding:** View Binding is used to interact with UI elements.
*   **Navigation:** The Jetpack Navigation component is used for navigating between fragments.
