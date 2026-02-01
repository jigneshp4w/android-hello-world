# Android Hello World Application

A simple Android "Hello World" application built with Kotlin, designed to be developed in VSCode and run on Android Studio emulator.

## Project Information

- **Language**: Kotlin 2.0.0
- **Package**: `com.example.helloworld`
- **Target SDK**: 34 (Android 14)
- **Min SDK**: 24 (Android 7.0 - ~95% device coverage)
- **Build Tool**: Gradle 8.9 with Kotlin DSL
- **Android Gradle Plugin**: 8.7.0

## Project Structure

```
hw/
├── .vscode/
│   ├── tasks.json              # VSCode build and run tasks
│   └── settings.json           # Editor configuration for Kotlin/Android
├── app/
│   ├── build.gradle.kts        # App-level build configuration
│   ├── proguard-rules.pro      # ProGuard rules for release builds
│   └── src/main/
│       ├── AndroidManifest.xml # App manifest with MainActivity
│       ├── kotlin/com/example/helloworld/
│       │   └── MainActivity.kt  # Main activity entry point
│       └── res/
│           ├── layout/
│           │   └── activity_main.xml      # Main UI layout
│           ├── values/
│           │   ├── strings.xml            # String resources
│           │   ├── colors.xml             # Color definitions
│           │   └── themes.xml             # App theme
│           ├── drawable/
│           │   ├── ic_launcher_background.xml
│           │   └── ic_launcher_foreground.xml
│           └── mipmap-anydpi-v26/
│               ├── ic_launcher.xml
│               └── ic_launcher_round.xml
├── gradle/wrapper/
│   ├── gradle-wrapper.jar
│   └── gradle-wrapper.properties
├── build.gradle.kts            # Root build configuration
├── settings.gradle.kts         # Project settings
├── gradle.properties           # Gradle JVM settings
├── local.properties            # SDK path (machine-specific, in .gitignore)
├── gradlew                     # Gradle wrapper (Unix/Mac)
├── gradlew.bat                 # Gradle wrapper (Windows)
├── .gitignore                  # Git ignore rules
└── README.md                   # This file
```

## Prerequisites

- ✅ Android Studio installed with SDK at `~/Library/Android/sdk`
- ✅ Android SDK Platform 34 (automatically installed during first build)
- ✅ Build Tools 34.0.0 (automatically installed during first build)
- ✅ Java 17+ (Java 23 installed on this system)
- ✅ VSCode installed
- ✅ Android emulator configured in Android Studio

## Getting Started

### 1. Open Project in VSCode

```bash
cd /Users/parthpatel/dev/poc/android/hw
code .
```

### 2. Install Recommended VSCode Extensions

- **Kotlin Language** (by mathiasfrohlich or fwcd)
- **Gradle for Java** (by Microsoft)
- **Android iOS Emulator** (optional, for emulator management)

### 3. Build the Application

**Using VSCode Tasks:**
- Press `Cmd+Shift+P` (or `Ctrl+Shift+P` on Windows/Linux)
- Select "Tasks: Run Task"
- Choose "Build Debug APK"

**Using Terminal:**
```bash
./gradlew assembleDebug
```

**Output:** APK will be created at `app/build/outputs/apk/debug/app-debug.apk`

## Running on Android Emulator

### Step 1: Start the Emulator

**From Android Studio:**
1. Open Android Studio
2. Go to Tools → Device Manager
3. Start an existing emulator or create a new one

**From Command Line:**
```bash
~/Library/Android/sdk/emulator/emulator -avd <device_name> &
```

**List available AVDs:**
```bash
~/Library/Android/sdk/emulator/emulator -list-avds
```

### Step 2: Verify Device Connection

```bash
~/Library/Android/sdk/platform-tools/adb devices
```

You should see your emulator listed (e.g., `emulator-5554`).

### Step 3: Install and Run the App

**Using VSCode Tasks:**
- Press `Cmd+Shift+P`
- Select "Tasks: Run Task"
- Choose "Build and Run"

**Using Terminal:**
```bash
# Install the app
./gradlew installDebug

# Launch the app
~/Library/Android/sdk/platform-tools/adb shell am start -n com.example.helloworld/.MainActivity
```

## VSCode Tasks Reference

The project includes the following tasks (accessible via `Cmd+Shift+P` → "Tasks: Run Task"):

| Task Name | Description | Command |
|-----------|-------------|---------|
| **Build Debug APK** | Builds the debug APK | `./gradlew assembleDebug` |
| **Clean Build** | Cleans build artifacts | `./gradlew clean` |
| **Install Debug APK** | Installs APK on connected device | `./gradlew installDebug` |
| **Launch App** | Starts the app on device/emulator | `adb shell am start -n com.example.helloworld/.MainActivity` |
| **Build and Run** | Builds, installs, and launches (recommended) | Sequential combination |
| **Check Connected Devices** | Lists connected devices | `adb devices` |
| **View Logcat** | Shows app logs | `adb logcat -s HelloWorld` |

## Key Files Explained

### MainActivity.kt
```kotlin
package com.example.helloworld

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }
}
```
- Entry point of the application
- Extends `AppCompatActivity` for backward compatibility
- Loads the UI from `activity_main.xml`

### activity_main.xml
- Uses `ConstraintLayout` for flexible positioning
- Displays a centered `TextView` with "Hello World!" text
- Text size: 24sp, bold, using primary theme color

### app/build.gradle.kts
- Defines app configuration (package name, version, SDK levels)
- Specifies dependencies (AndroidX, Material Components, ConstraintLayout)
- Configures Kotlin and Java compatibility (Java 17)

## Dependencies

```kotlin
dependencies {
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("com.google.android.material:material:1.12.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")

    testImplementation("junit:junit:4.13.2")
    androidTestImplementation("androidx.test.ext:junit:1.2.1")
    androidTestImplementation("androidx.test.espresso:espresso-core:3.6.1")
}
```

## Development Workflow

### Making Changes

1. **Modify Kotlin Code**: Edit files in `app/src/main/kotlin/`
2. **Update UI**: Edit XML files in `app/src/main/res/layout/`
3. **Add Resources**: Add strings, colors, etc. in `app/src/main/res/values/`
4. **Rebuild**: Run "Build Debug APK" task
5. **Test**: Run "Build and Run" task to see changes on emulator

### Common Gradle Commands

```bash
# Clean and rebuild
./gradlew clean assembleDebug

# Install on all connected devices
./gradlew installDebug

# Uninstall from all connected devices
./gradlew uninstallDebug

# Run tests
./gradlew test

# List all tasks
./gradlew tasks
```

## Troubleshooting

### Build Fails

**Clear Gradle cache:**
```bash
./gradlew clean
rm -rf .gradle build app/build
./gradlew assembleDebug
```

**Sync Gradle dependencies:**
```bash
./gradlew --refresh-dependencies
```

### Emulator Not Detected

**Check if emulator is running:**
```bash
~/Library/Android/sdk/platform-tools/adb devices
```

**Restart ADB server:**
```bash
~/Library/Android/sdk/platform-tools/adb kill-server
~/Library/Android/sdk/platform-tools/adb start-server
```

### App Crashes

**View logs in real-time:**
```bash
~/Library/Android/sdk/platform-tools/adb logcat | grep -E "AndroidRuntime|HelloWorld"
```

### Gradle Daemon Issues

**Stop all Gradle daemons:**
```bash
./gradlew --stop
```

## Project Configuration Files

### local.properties
Contains machine-specific SDK path (not checked into version control):
```properties
sdk.dir=/Users/parthpatel/Library/Android/sdk
```

### gradle.properties
Gradle JVM and build optimization settings:
- Heap size: 2GB
- Parallel builds: Enabled
- AndroidX: Enabled
- R8 full mode: Enabled

## Adding to Version Control

The project includes a `.gitignore` file that excludes:
- Build artifacts (`build/`, `*.apk`)
- Gradle cache (`.gradle/`)
- IDE files (`.idea/`, `*.iml`)
- Local configuration (`local.properties`)

**Initialize Git repository:**
```bash
git init
git add .
git commit -m "Initial commit: Android Hello World app"
```

## Building Release APK

To create a signed release APK:

1. Create a keystore file
2. Configure signing in `app/build.gradle.kts`
3. Build release APK:
   ```bash
   ./gradlew assembleRelease
   ```

## Customization Ideas

- Change app name in `res/values/strings.xml`
- Modify theme colors in `res/values/colors.xml`
- Update launcher icon in `res/drawable/ic_launcher_*.xml`
- Add new activities or fragments
- Implement navigation between screens
- Add data persistence (Room, SharedPreferences)
- Integrate third-party libraries

## Resources

- [Kotlin Documentation](https://kotlinlang.org/docs/home.html)
- [Android Developer Guide](https://developer.android.com/guide)
- [Material Design Components](https://material.io/develop/android)
- [Gradle Documentation](https://docs.gradle.org/)

## Build Information

- **Last Build**: February 1, 2026
- **APK Size**: ~5.5 MB (debug build)
- **Build Status**: ✅ BUILD SUCCESSFUL

## Contact

For issues or questions about this project, refer to the Android documentation or Kotlin guides linked above.

---

**Generated with Claude Code** - A simple, functional Android Hello World application ready for development and expansion.
