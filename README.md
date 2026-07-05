# Card Viewer

Card Viewer is a modern Android application built with Kotlin and Jetpack Compose. It showcases a clean, polished user interface for browsing a curated collection of famous landmarks. Each screen presents a large image, the landmark name, and its location, making the experience simple, elegant, and easy to explore.

## Overview

This project is a beginner-friendly yet visually appealing Android app that demonstrates the fundamentals of Compose UI development. The app highlights how to build interactive, responsive screens using Material 3 components, state management, and image resources in a compact real-world example.

## Why This Project?

Card Viewer was created to explore:

- Jetpack Compose UI development
- Material 3 design principles
- State handling with Compose
- Dynamic content rendering from resources
- Building a small, polished mobile experience

## Features

- Beautiful card-style layout for landmark viewing
- Interactive Previous and Next navigation controls
- Responsive center-aligned layout
- Material 3 styling with rounded cards and soft shadows
- Support for edge-to-edge display
- Structured content using string arrays and drawable resources

## Tech Stack

- Kotlin
- Jetpack Compose
- Material 3
- AndroidX
- Gradle
- Android Studio

## Project Structure

- app/src/main/java/com/example/card_viewer/MainActivity.kt — Main activity and Compose UI logic
- app/src/main/java/com/example/card_viewer/ui/theme/ — App theme and styling definitions
- app/src/main/res/values/arrays.xml — Landmark names and locations
- app/src/main/res/drawable/ — Image assets used by the app
- app/src/main/AndroidManifest.xml — App entry point and manifest configuration
- app/build.gradle.kts — App-level dependencies and Compose configuration

## Prerequisites

To run this project locally, you will need:

- Android Studio Hedgehog or newer
- JDK 11 or above
- Android SDK with API 26+ support
- An emulator or a physical Android device

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/card-viewer.git
   ```
2. Open the project in Android Studio.
3. Let Gradle sync complete.
4. Select an emulator or connected device.
5. Run the app from the toolbar or use:

   ```bash
   ./gradlew assembleDebug
   ```

## Usage

Once the app launches, you can:

- Browse through the available landmarks
- View the associated image and location
- Navigate between items using the Previous and Next buttons

## Build and Run

### Windows

```powershell
./gradlew.bat assembleDebug
```

### macOS/Linux

```bash
./gradlew assembleDebug
```

## Future Improvements

Potential enhancements for this project include:

- Adding a full details screen for each landmark
- Implementing smooth animations between cards
- Adding search and filtering functionality
- Supporting dark mode and theming options
- Connecting to a remote API for dynamic content

## License

This project is currently unlicensed. If you intend to share, distribute, or build on it publicly, consider adding a LICENSE file that matches your preferred usage terms.
