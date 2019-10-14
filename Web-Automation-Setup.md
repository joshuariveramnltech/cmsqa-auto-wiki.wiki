### **Introduction**

Robot Framework is a generic open source automation framework for acceptance testing, acceptance test driven development (ATDD), and robotic process automation (RPA). It has easy-to-use tabular test data syntax and it utilizes the keyword-driven testing approach. Its testing capabilities can be extended by test libraries implemented either with [Python](https://www.python.org/) or Java, and users can create new higher-level keywords from existing ones using the same syntax that is used for creating test cases.

Robot Framework project is hosted on [GitHub](https://github.com/robotframework) where you can find further documentation, source code, and issue tracker. Downloads are hosted at PyPI. The framework has a rich ecosystem around it consisting of various generic test libraries and tools that are developed as separate projects.

Robot Framework is operating system and application independent. The core framework is implemented using Python and runs also on Jython (JVM) and IronPython (.NET).

Robot Framework itself is open source software released under Apache License 2.0, and most of the libraries and tools in the ecosystem are also open source. The framework was initially developed at Nokia Networks and it is nowadays sponsored by Robot Framework Foundation.

For more information about [robotframework](https://robotframework.org/) and its inner workings, [click here.](https://robotframework.org/)

---
### Installation Guide:

Follow the steps below.  

#### Step 1:  
Robotframework is an automation framework written in Python, and so are its libraries. Installing Python on your machine is a must. First, download the latest stable release of Python [here](https://www.python.org/downloads). Make sure to tick the option to add Python to your PATH during installation.  
After the setup has installed Python, verify if the installation is successful.  
Open a new terminal/cmd/bash then type `python --version`  

![cmd_python_version](https://lh3.googleusercontent.com/c2xHSQyCY4ugnv5rL25H6ecSzPtwS9qN5M9tyZKjFeA8vgB6L2eNXVu9gxTJPvucfYpzDUIasmjnE2vLQVyFPyB_mZgb3jEK_V37cpk_FDByvjVK02FVtULEuDbw8XiWXWe0IUO1FG6QCJ_gqUjLfZPKmenMqTrFSuF9RwBcfzJXhyR2s3SCb4RmUXimXm8WrSQT-qSG7zp_0eIPowup2xtpxyzJPaWWbagcO8pC3FjSFZg_BjHfL42ESMV9MDMDHDDX8QGVvHpQ9Y8SYqy6Ru5vTIrtH5RvpkPLpCCaXmT3tseKqwKOfYWz_RFg37RchKZJ5ff856i2sRmQrFeqAK7dbZtQH0oKcUGbamQgW7qWpcE8ch5ID0nV_N_5dIPfAbhTCrnKFdh_aokAFrPAMHLELVaOpeQyaW1w59V_VmYv1zHL95wh0JDmszjYHWiSZJ5CnQN5s4Ob9Kastgfx8Qt6qMdKpCTzO7r_uNm3bONV85w0O0jVNTw-Hpo9HwAV7d16gnFJxhIhG7zVItjk1mKrTLiyJobaHIaMZb-p1AgyxmRP0Du3ImFHRXjNRiAAhD8pMDhbTKOqeir4e_cFvOUat1BsrMDuLvb1_Sf7S8DengTz6BTcVjXA23k-GZfUccDePENKEuUfMN2_2sWvPSmXNWUaQf9NHTvjfePxeClGExCoQvxAAeAhms08Q6vNzNAEaL83e5cGETeS7pd00L1R1PBBNAe9HUeYTvo1ibUJeC5V=w917-h252-no)  


#### Step 2:  
Next, we need to install *pip*. Pip is a de facto standard package-management system used to install and manage software packages written in Python. It eases the installation of modules/packages needed to setup automation on your machine.  
Since the release of Python 3.4+, python now comes bundled with pip. To verify if there is already pip installation on your machine, run `pip --version` on your cmd/terminal/bash.  
The command should return something like below. If it, instead, returns an error, continue reading the installation instructions below. Otherwise, skip to the next step.

![pip_version_cmd](https://lh3.googleusercontent.com/fuTWUm7poe5LqAPi-7UElh9FTx64IyRieH6XQar2cy7Ep5m7oz6dpz2stNZQ1-qL9X5Omf3LypJb1FmbyiscXwPl5rTTfBwVf9pBGwQ1dnkojR3xoxluXG8ObuqmlgicUSoy86zADoG0cy8PiI8ijDhJtssJTfG_T-y-XS-1yUwtY3lvNhsMcqLJS2JrotYITdZG-WjVq4r0kGC6f1sfqKfrDHkmevI522D5lNuUWvIeFZB5w1LQHLn0PdtntUFZFo425WTpZkubn3FzwI579109Kmbo3Ly8WMQzox5EtW4OPrOv2RiTUiICSZz31VYDbKnwyG1kIvRG8KSl3DyRYs-5ZBcyKN7_NCAZFuwZLE8CVNaJdBMZwdVQc9mfKo24cw7r9V5S2_T8iapyUzqqTWaIMASvBc9IQQCpgquA3QdHSFKVLWG7e-j4m-AfuPr_8wWcIKptqA9tTbKNRXQZ-EQJNNjlJ-RUlkv3zsOGTF8WCpKTCzKJQ0w57IeIi-K1t6gUHii0ig4GlCifF6SSYMJ5DJGtIzjeLynL826cNn1xj-RRI4YVQieEFqgIJa-NekUH3zV3PIRrfoO_nP_3v2hsDbmbsoF1V6NNvPycR6lD1ndx-fBZjjG8XE6zLu47N0P7DOghAX7BihuEo_D0XaCJW6rGNLJN68hX3-3ntCDUaFSL3wqoEwv6ieYj28GlLiYNjuDtSCnWb5SdGfgBBPnbkbdmZxIU_TNsMRb9K3HEfBbc=w918-h178-no)

If pip is not installed, open a terminal/cmd/bash and run 
```bash
 curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py  
 python get-pip.py
```
Again, run `pip --version` . If the installation is successful, the terminal should display the version of pip installed.

#### Step 3:  
Now that we have installed Python 3 and pip, we are now ready to install `robotframework` and its dependencies.  
Simply run the following commands:  

```bash
  pip install robotframework
  pip install robotframework-seleniumlibrary
  pip install selenium
```

#### Step 4:  
* [Download and Setup of Web Drivers](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Installing-Webdrivers).  

With all those steps followed. You are now ready to run web automation tests using robotframework.


---