### To begin your installation of Appium, select your Operating System(OS) below:  
> **Note:** ``Windows Appium`` already comes with the built-in Appium Inspector unlike Ubuntu. Ubuntu users need to install the ``Appium Inspector`` separately.
---
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[<img src="https://upload.wikimedia.org/wikipedia/commons/5/5f/Windows_logo_-_2012.svg" alt="windows_logo" width=80px title="Windows" />](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Appium-Setup#appium-installation-in-windows)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[<img src="https://assets.ubuntu.com/v1/57a889f6-ubuntu-logo112.png" alt="ubuntu_logo" width=80px title="Ubuntu" />](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Appium-Setup#appium-installation-in-ubuntu)

***

## Appium Installation in Windows

## Installation:

### Step 1:
Download ``appium`` [here](https://github.com/appium/appium-desktop/releases/tag/v1.13.0).

![Imgur](https://i.imgur.com/k4ajpOQ.png)

### Step 2:

Then install it as you would. 

![Imgur](https://i.imgur.com/WIHNhMt.png)

![Imgur](https://i.imgur.com/5SRi9Ac.png)

![Imgur](https://i.imgur.com/SEIVxm5.png)



***

## Appium Installation in Ubuntu

## Installation:

### Step 1:
Type the command below to install appium globally:
```
  $ npm install -g appium
```

![Imgur](https://i.imgur.com/HIin8WO.png)

### Step 2:
In order to install the appium client in your project folder:
```
  $ npm install wd
```

![Imgur](https://i.imgur.com/fpbhprN.png)

### Step 3:

To test, type the command below:
```
  $ appium
```

The command should get a response of:

![Imgur](https://i.imgur.com/gALWfYp.png)


***

### In order to be able to use Appium Inspector in Ubuntu:

### Step 1:

In order to get an executable application in Ubuntu, go [here](https://github.com/appium/appium-desktop/releases/tag/v1.15.0-1) and download the file ``Appium-linux-1.15.0-1.AppImage``

![Imgur](https://i.imgur.com/b2VdqyU.png)

### Step 2:

Open the terminal in the folder the file is downloaded in. Type the command below to make it executable:

```
  $ chmod a+x Appium-linux-1.15.0-1.AppImage
```

### Step 3:

Run the file by typing the command below:

```
  $ ./Appium-linux-1.15.0-1.AppImage
```

The terminal should look something like this:

![Imgur](https://i.imgur.com/Z358bxm.png)

### Step 4:

Follow the steps in [Appium Inspector](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Appium-Inspecto) to use it. 