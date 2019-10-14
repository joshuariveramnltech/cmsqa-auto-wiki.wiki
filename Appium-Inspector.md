### To begin your use of Appium Inspector, select your Operating System(OS) below:  
---
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[<img src="https://upload.wikimedia.org/wikipedia/commons/5/5f/Windows_logo_-_2012.svg" alt="windows_logo" width=80px title="Windows" />](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Appium#appium-installation-in-windows)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[<img src="https://assets.ubuntu.com/v1/57a889f6-ubuntu-logo112.png" alt="ubuntu_logo" width=80px title="Ubuntu" />](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Appium#appium-installation-in-ubuntu)

***
## Windows

## Editing:

### Step 1:

To use the Appium Inspector, start a new session in Appium, and then click the ``Start Inspector Session``. 

![Imgur](https://i.imgur.com/SHfAk1n.png)


![Imgur](https://i.imgur.com/C1wzLbK.png)


There will be two options:
``` 
  Automatic Server 
  Custom Server
```

Automatic server runs the session in the localhost server, while in the Custom server, you are allowed to run it on another server.

### Step 2:

Under the ``Desired Capabilities`` area, a minimum of three values need to be inputted namely the following that will produce the json code below:
```json
  {
    "deviceName": "emulator-5554",
    "platformName": "Android",
    "udid": "emulator-5554" 
  }
```

![Imgur](https://i.imgur.com/ndkxZ7V.png)

The three inputted values under the desired capabilities are: ``deviceName``, ``platformName``, and ``udid``.

### Step 3:

When done entering the inputs, you may now click the ``start session`` located at the bottom right.

***

## Ubuntu
