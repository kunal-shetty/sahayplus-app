# Sahay+ Android wrapper

An early Android wrapper for the Sahay+ web app. It loads the site in a WebView and listens for a phone shake.

> This version has been replaced by the native Android app in [sahay-plus](https://github.com/kunal-shetty/sahay-plus).

## Features

- Loads the Sahay+ web app in a WebView
- Shake detection with the accelerometer
- JavaScript bridge for notifications

## Built with

Java, Android SDK 36 (min 24)

## Getting started

Open the project in Android Studio, let Gradle sync, then run it on a device or emulator.

To build a debug APK from the command line:

```bash
./gradlew assembleDebug
```

## Project structure

| Path | Contents |
| --- | --- |
| `app/src/main/java/com/example/sahayplus/MainActivity.java` | All of the app code |
