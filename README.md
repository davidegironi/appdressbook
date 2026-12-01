About
===

**[AppDressBook](https://github.com/davidegironi/appdressbook)** is an **Address Book app that synchronizes contacts using a custom API server**.  
It is **useful for companies or associations** that's want to share contacts using a unique application. They just have to build their own server that provides the contact list and eventually an authentication method, then the server url can be shared with people engaged and used in this app. A test api server is provided unser apiserversample folder.  
AppDressBook is Open Source and it's built using [Flutter](https://flutter.dev/).

## Download
* **[Google Play Store](https://play.google.com/store/apps/details?id=com.davidegironi.appdressbook)**
* **App Store** I don't have an Apple Developer Account, donations are welcome.

## Screenshot
<p align="center">
  <img src="screenshots/android_contactlist.png" width="300"/>
  <img src="screenshots/android_contact.png" width="300"/>
  <img src="screenshots/android_login.png" width="300"/>
  <img src="screenshots/android_settings.png" width="300"/>
</p>

## RESTful API server
The specification documents to build a **RESTful API server** that works with this application can be found in the api docs folder.  
A sample API server application is available at address: https://appdressbookapisample.onrender.com/ (please consider some fails loading this address cause it's a free tier service).

## Development

Requires Flutter 3.47.0 or newer and Dart 3.13.0 or newer.
Material widgets use the official `material_ui` package instead of the deprecated `package:flutter/material.dart` library.

### Android release builds

The Android build uses Gradle 9.5.0 and Android Gradle Plugin 9.3.1 with built-in Kotlin, matching the Flutter 3.50 toolchain.
Configure release signing in `android/key.properties` with your keystore, then run:

```sh
flutter build apk --release
flutter build appbundle --release
```

The release APK is written to `build/app/outputs/flutter-apk/app-release.apk` and the Play Store bundle to `build/app/outputs/bundle/release/app-release.aab`.
Set the version and Android version code using `version: major.minor.patch+build` in `pubspec.yaml`.

If you want to contribute, or you found a bug, please send an e-mail to the software author.

## License

Copyright (c) Davide Gironi, 2018.  
AppDressBook is an open source software licensed under the [GPLv3 license](http://opensource.org/licenses/GPL-3.0)