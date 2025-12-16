# icarus-apk-poc
A POC for Icarus used for testing builds and capabilities

## Setting up your environment
1. Download Unreal Engine: https://www.unrealengine.com/en-US/download
    - Ensure you are getting version 5.4.x
    - Ensure you are selecting *Android Support* during install
2. Download Android Studio: https://developer.android.com/studio
    - Ensure you are getting 2023.1.x or newer (because of our Unreal version)
    - Once installed, go to SDK manager and grab Android 13 and 14 (33 & 34). Unreal needs these
    - In the Builds tab, ensure that Android SDC build-tools, Android SDK command-line tools, and Android Emulator are all checked
    - AFTER all of that is done(IMPORTANT), check NDK and CLICK "Show package details" 
        - Uncheck everything except for 25.2.9519653
        - This is the NDK that works for unreal
3. Make sure you are on Java 11.x or Java 17.x
4. Open your Unreal project and check Edit -> Project Settings -> Platforms -> Android
    - If there is a message saying it is not configured for Android, click "Configure Now" and it should auto-populate the fields
    - Navigate to Android SDK tab and ensure that SDK API Level is '33' or '34' and NDK is 'r25c' (without quotes)
5. There should be no errors and you should see green in the Android tab

## Packaging your APK
1. In Unreal, go to Platforms -> Android and ensure that ASTC is checked. ASTC is what most modern devices use
    - Package the project into a folder of your choice
        - If this step shows errors, ensure that the Android SDK and NDK locations are specified in your settings. The specific SDK specified should match (version and location; 33 was used for this project)
    - It should take awhile the first time it is executed; This will compile, cook, generate, build, and stage your APK
    - The APK lives here: "<Project>/Saved/StagedBuilds/Android_ASTC/"

## Testing your APK
Use a physical device or Android Studio's emulator for this
- Bluestacks is not recommended
1. Go to Android Studio -> Device Manager and Create a Device
    - The safest choice for testing is Pixel 6 or Pixel 7
    - Use Android 13(Api 33) or Android 14(Api 34) based on what Android SDK you used
    - x86_64 system image
    - You can play around with these at a later date but we first want to make sure that it WORKS
2. Under additional settings, set the following:
    - Preferred ABI: x86_64
    - CPU Cores: 4
    