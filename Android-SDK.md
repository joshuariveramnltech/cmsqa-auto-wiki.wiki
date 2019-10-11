Download the ``Android SDK Tools`` in the link below (``go to the bottom of the page and find the text, ‘Other Download Options’ and download the ‘SDK Tools Only’``) or ``download the whole IDE according to your needs``) :

https://developer.android.com/sdk/index.html#Other

![Imgur](https://i.imgur.com/uDPE6Dg.png)

Be sure to tick the terms and conditions when downloading. 

https://www.toolsqa.com/mobile-automation/appium/install-android-sdk-adb-on-windows/

![Imgur](https://i.imgur.com/zeOdNeG.png)

***

If you only downloaded the tools:

You can find the ``sdk manager`` inside the extracted folder for the:
```python
  sdk tools >> tools >> bin
```

***

If you download Android Studio itself:

You can customize it depending on whether you will be using a virtual device or an actual device (recommended since it is available). Once the ``android studio`` is downloaded, there will be a setting which will show a dropdown with ``SDK Manager``. Click it and it shall show in the SDK Platforms various versions for the android device operating system. 

![Imgur](https://i.imgur.com/Uk2ZFA6.png)

Download all the SDK components needed. In our case, ``21``(``Android 5.0`` or ``Lollipop``) until ``29``(``Android 10.0`` or ``Q``). 

![Imgur](https://i.imgur.com/rVIZjJ1.png)

Now, set up the path by(``fix according to your path``):
```
  export ANDROID_HOME="/usr/lib/android-sdk-linux/"
  export android="/usr/lib/android-sdk/"
  export emulator="/home/Android/Sdk/"
  export PATH="${PATH}:${emulator}tools/:${emulator}    tools/"
  export opencv4nodejs="/Home/node_modules/opencv4nodejs/"

  export PATH="$PATH:$HOME/.rvm/bin"
  export ANDROID_SDK_ROOT="$PATH:usr/lib/android-sdk-linux/bin/tools"
  export LD_LIBRARY_PATH="$PATH:usr/lib/android-sdk-linux/bin/tools"
```

***
Running the Android Studio in Ubuntu:

Go to the folder android-studio and open the terminal in the bin folder then type the command:
```
  $ ./studio.sh
```

![Imgur](https://i.imgur.com/H9szLsC.png)