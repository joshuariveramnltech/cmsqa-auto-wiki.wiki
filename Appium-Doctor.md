## Introduction:
**Appium Doctor** can be used to check whether all the prerequisites/dependencies/installations required for installing Appium are met. Hence, before installing Appium, Appium Doctor is first installed to check whether the prerequisites or other configurations are set properly.

***

## Installation:

### Step 1:

For checking of files install Appium Doctor by typing in ``cmd (Windows)``/``root terminal (Ubuntu)``:
```
  # npm install -g appium-doctor
```

#### Windows

Note: Typing ``Appium-doctor`` checks whether it is already installed or not. If similar output is shown as the what is in the image above the installation of Appium Doctor, then type the command written in [step 1](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Appium-Doctor#step-1).

![Imgur](https://i.imgur.com/NaOEbnK.png)

#### Ubuntu

![Imgur](https://i.imgur.com/ZPCSouc.png)

### Step 2:

To check:
```
  # appium-doctor
```
Should display current version and diagnostic for necessary dependencies. (See ``appium-doctor --android`` display)

### Step 3:

#### Ios

Command for checking dependencies for iOS:
```
  # appium-doctor --ios
```
#### Windows
![Imgur](https://i.imgur.com/0rtXeyF.png)

#### Ubuntu

![Imgur](https://i.imgur.com/9Lxznum.png)

***

#### Android

Command for checking dependencies for Android:
```
  # appium-doctor --android
```
#### Windows

![Imgur](https://i.imgur.com/VSmP9zJ.png)

#### Ubuntu

![Imgur](https://i.imgur.com/YZgnzUb.png)


