## Introduction:

**Appium Inspector** is a combination of the Appium server itself and the inspector which is designed to help you discover all the visible elements of your app while developing your test scripts. In general, it is used to identify and understand the element hierarchy, to find the name, description, value, and other attributes of the element/objects, and to record manual actions with the app. 

***

### Pre-requisite:  
* [Appium SetUp](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Appium-Setup)

***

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

