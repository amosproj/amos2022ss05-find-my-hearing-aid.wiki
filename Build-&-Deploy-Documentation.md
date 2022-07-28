🏁 Final Status 🏁: July 27, 2022 | Version: 3

# Introduction
In this section, we will explain how to build and deploy the app on your own device. Since we develop a cross-plattform app with Xamarin, the deployment on your device varies based on your operating system. Please consult the respective description based on your individual device below. 
In addition, we will explain how to download and install a ready-made .apk-file to your Android-Device.

## General Prerequisites
- Visual Studio
- Git
- Xamarin >= 5.0
- Repository already cloned via https

_Hint for cloning the repository: If you're getting an "external filter 'git-lfs filter-process' failed" error please see https://sabicalija.github.io/git-lfs-intro/ how to fix this issue_

# Build and Deploy the Xamarin application on Android via Visual Studio

## 1. Prerequisites for Android

- Windows- or MacOS machine with Visual Studio (if unclear, follow the [official guidelines](https://docs.microsoft.com/de-de/xamarin/get-started/installation/?pivots=windows)) 
- Android-phone

## 2. Android SDK

Make sure you have an Android-SDK installed on your computer. Don't worry, when configuring Visual Studio for building with Xamarin, this should have happened automatically.

## 3. Developer Settings

Make sure you have activated the so called *Developer Settings* on your phone. 
Refer to [this](https://developer.android.com/studio/debug/dev-options) for further information, if needed.

## 4. Run the app

Connect your phone via an USB-cable to your PC, make sure you have selected the Solution `FindMyBLEDevice`, and click on the green Run-Button with your devices name next to it.

# Build and Deploy the Xamarin application on iOS via Visual Studio

## 1. Prerequisites for iOS
- Mac
- iPhone
- Xcode
- Apple ID

## 2. Add Apple Account to Xcode
- Open Xcode
- Go to Xcode Menu -> Preferences -> Accounts -> press the add Button -> Add your Apple ID -> Login
- Select Manage Certificates and if there isn't one listed add "Apple Development"
- Close the Settings

## 3. Create Xcode project
- Open Xcode
- Create a new Project
- Select "App" in iOS
- Choose a Product Name e.g. "FindMyBLEDevice"
- Important: as Organization Identifier select com.amos.FindMyBLEDevice (it has to be the same like defined in our info.plist file)
- Select your AppleID with (Personal Team) as the Team
- Connect your iPhone with your Mac with a cable, select your device and press the run button
- You're now getting an error on your iPhone and on your Mac (You'll always get this error for new installed apps on this way). For that go on your Smartphone to Settings -> General -> VPN and Device Settings -> Developer App: your-apple-id -> Apple Development: your-apple-id -> Trust
- Now press ok on your Mac
- You can close Xcode now

## 4. Run the app
- Open your Xamarin Project with Visual Studio
- Go to Visual Studio Settings -> Preferences -> Publishing -> Apple Developer Accounts -> Add your Apple ID
- Close the Settings
- Select the iOS Project -> Select your iPhone Device -> Click run

_Hint if you're getting an error: recheck if the Bundle Identifier of your Xcode and your Xamarin App are equal_

# Installing the produced .apk-file

Our CI/CD-Pipeline automatically generates and uploads an .apk-file, which is ready to be installed on any Android-Device.
Simply check out the latest run of our pipeline on the `main` branch. Pipeline-runs can be found [here](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/actions).
At the bottom of the page, the .apk-file can be found amongst the artifacts.
Simply download this file to your Android-Device & install the app.

