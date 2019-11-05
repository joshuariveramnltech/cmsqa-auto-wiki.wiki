### Pre-requisite:  
* [Android SDK](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Android-SDK-ADB-Installation)

***

## Setup
  * [Emulator](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Device-Setup#emulator)
  * [Actual Device](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Device-Setup#actual-device)

## Commands
  * [Useful Commands](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Device-Setup#commands-1)

***
## Emulator

## Setup

### Step 1:

In Android Studio, click on ``Configure``, and then click ``AVD Manager``.

![Imgur](https://i.imgur.com/ubLdUL6.png)

A window, such as the one in the image below although yours will not have the same amount and types of devices, will appear.

![Imgur](https://i.imgur.com/lnsIE6A.png)

### Step 2:

Click on ``Create Virtual Device``.

![Imgur](https://i.imgur.com/c9x7OJ5.png)

### Step 3:

In the window that will appear, you may: choose what kind of device you'd like to use, or use a new hardware according to your needs, or import hardware profiles.

![Imgur](https://i.imgur.com/L3oUu6h.png)

#### New Hardware Profile

![Imgur](https://i.imgur.com/koeTCgG.png)

#### Import Hardware profile

![Imgur](https://i.imgur.com/pBlUKaG.png)


### Step 4:

Once you've chosen your device, you will be directed to the ``System Image`` window where you may choose the OS the device will be using. Here you may download a specific OS according to what you need. To see more options, click on the ``x86 Images``.

![Imgur](https://i.imgur.com/0xo08uP.png)

### Step 5:

You may choose your device name and your orientation preference in the ``Android Virtual Device (AVD)``

![Imgur](https://i.imgur.com/PFCSCSS.png)

Once you click ``Finish``, the device will be created.

![Imgur](https://i.imgur.com/Z6cnFpw.png)

### Step 6:

You may now start your emulator device and use it:

![Imgur](https://i.imgur.com/l3hX9WD.png)


***
## Actual Device

Enabling Developer Options on Android:

```python
  Go to settings >> About Device >> then tap the Build Number 7 times to enable Developer Options.
```

### Step 1:

Go to ``About Phone``.

![Imgur](https://i.imgur.com/8exTlMn.png)

### Step 2:

Tap the ``Build Number`` **7** times.

![Imgur](https://i.imgur.com/Cbn5f95.png)

### Step 3:

Once ``Developer Options`` is enabled, tap on it and ``enable USB Debugging``. 

![Imgur](https://i.imgur.com/YZsDEJf.png)

***

## Commands
* [Get the ``Device Name`` (Windows/Ubuntu)](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Phone-Setup#windows--ubuntu)
* Get ``appPackage`` and ``appActivity``
    * [Windows](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Phone-Setup#windows)
    * [Ubuntu](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Phone-Setup#ubuntu)
* [Get the ``Platform Number``](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Phone-Setup#windows--ubuntu-1)


***


### Windows | Ubuntu 

Select App to be debugged:

It is useful for specifying what app you want to run the script in. Below are the commands and their uses:

Get the ``device name``:

```python
  > adb devices
```

![Imgur](https://i.imgur.com/ArZpKLe.png)

![Imgur](https://i.imgur.com/yLdl9UH.png)

### Ubuntu

Get the ``appPackage`` and ``appActivity`` 

```python
  > adb shell dumpsys window windows|grep mCurrentFocus
```

![Imgur](https://i.imgur.com/oPo9xRQ.png)

### Windows

You may use the [Appium Inspector](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Appium-Inspector) to acquire the appPackage and appActivity.


Go to ``Actions``, choose ``Device``, and then choose ``Android Activity`` then click ``Current Activity`` or ``Current Package`` depending on your need. A popup like the one seen in the image below will appear:

![Imgur](https://i.imgur.com/gosa9zo.png)

### Windows | Ubuntu

Get the ``platform number``:

```python
  > adb shell getprop ro.build.version.release
```

Note: If the device android version is  4         - ``Appium`` as automation name
Else if 5 or above(our case)			  - ``uiautomator2`` automation name

![Imgur](https://i.imgur.com/rMccvAv.png)

![Imgur](https://i.imgur.com/MqLzIbV.png)

If you get:
>   device unauthorized

Unplug the device and go to ``developer options``, then, revoke all USB debugging authorization. Plug the USB again and choose allow.
