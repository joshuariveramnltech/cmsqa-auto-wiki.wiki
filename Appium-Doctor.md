For checking of files install Appium Doctor by typing in root terminal:
```
  # npm install -g appium-doctor
```
To check:
```
  # appium-doctor
```
Should display current version and diagnostic for necessary dependencies.

Command for checking dependencies for iOS:
```
  # appium-doctor --ios
```
Command for checking dependencies for Android:
```
  # appium-doctor --android
```

***

Typing appium-doctor --android will display its version and the necessary dependencies such as:
   * Node.js binary
   * Node version
   * ANDROID_HOME path
   * JAVA_HOME path
   * adb
   * android
   * emulator
   * Bin directory of $JAVA_HOME 

And optional dependencies such as:
   * opencv4nodejs
   * ffmpeg
   * mjpeg-consumer
   * Bundletool.jar

It will show whether those mentioned have been installed or manually set and instructions will be written below the ``### Manual Fixes Needed ###`` and the ``### Optional Manual Fixes ###`` that you can follow to download/install and set the path.

***
