## Setup
  * [Emulator](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Phone-Setup/_edit#emulator)
  * [Real Device](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Phone-Setup/_edit#real-device)

## Commands
  * [Useful Commands](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Phone-Setup/_edit#commands-1)

***
## Emulator



***
## Real Device

Enabling Developer Options on Android:
```python
  Go to settings >> About Device >> then tap the Build Number 7 times to enable Developer Options.
```

Once Developer Options is enabled, tap on it and ``enable USB Debugging``. 

***

## Commands

### Windows | Ubuntu 

Select App to be debugged:

It is useful for specifying what app you want to run the script in. Below are the commands and their use.

Get the ``device name``:
```python
  > adb devices
```

![Imgur](https://i.imgur.com/ArZpKLe.png)

### Ubuntu

Get the ``appPackage`` and ``appActivity`` 
```python
  > adb shell dumpsys window windows|grep mCurrentFocus
```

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

If you get:
>   device unauthorized

Unplug the device and go to ``developer options``, then, revoke all usb debugging authorization. Plug the usb again and choose allow.
