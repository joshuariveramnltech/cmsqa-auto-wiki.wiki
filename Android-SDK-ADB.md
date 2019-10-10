Download the ``Android SDK Tools`` in the link below (``go to the bottom of the page and find the text, ‘Other Download Options’ and download the ‘SDK Tools Only’``) or ``download the whole IDE according to your needs``) :

https://developer.android.com/sdk/index.html#Other

Be sure to tick the terms and conditions when downloading. 

https://www.toolsqa.com/mobile-automation/appium/install-android-sdk-adb-on-windows/

***

If you only downloaded the tools:

Make sure in your path, the ``java bin`` is before the ``system32`` since ``SDK Manager`` uses ``java`` which it ends up finding the one in the ``system32`` folder.

You can find the ``sdk manager`` inside the extracted folder for the:
```python
  sdk tools >> tools >> bin
```

Right click and ``run as administrator`` which should install the basic packages and then leave you with an open command prompt. You can get the platform tools and this command will give you access to the adb and fastboot commands which is good if you sideload things onto android and dabble in the recovery options:
```python
  > sdkmanager “platform-tools” “platforms;android-28”
```

***

If you download Android Studio itself:

You can customize it depending on whether you will be using a virtual device or an actual device (recommended since it is available). Once the ``android studio`` is downloaded, there will be a setting which will show a dropdown with ``SDK Manager``. Click it and it shall show in the SDK Platforms various versions for the android device operating system. 

Download all the SDK components needed. In our case, ``21``(``Android 5.0`` or ``Lollipop``) until ``29``(``Android 10.0`` or ``Q``). 

Now, set up the path by:
```python
  Control Panel >> System or Security >> System >> Advanced System Settings >> Advanced >> Environment Variables…
```
Click ``New…`` in ``System Variables``. Set the variable name and the variable value as:
```
  ‘ANDROID_HOME’
  
  C:\Users\username\AppData\Local\Android\Sdk
```
For the path: Just edit the existing path by including:

```
  C:\Users\username\AppData\Local\Android\Sdk\tools
  C:\Users\L\AppData\Local\Android\Sdk\platform-tools
```

You can now update the sdk and run various commands in the command prompt.