

***

# Windows Installation in Ubuntu


***

# Java Installation in Ubuntu

Install Java in Ubuntu by using the command below in your terminal:
```
  $ sudo apt-get install openjdk-7-jdk
```
![Imgur](https://i.imgur.com/CvTArzQ.png)

Since Appium requires both the ``JAVA_HOME`` variable and Java in your path, you need to edit the ``~/.bashrc`` file by doing the following:
```
  $ sudo nano ~/.bashrc
```

![Imgur](https://i.imgur.com/cCt2YLY.png)

Then, type your password when prompted. Type the path of the java folder in your computer inside the ``~/.bashrc`` file as seen below:

```python
     export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64"
     export PATH="$PATH:$JAVA_HOME"
```
```
  $ source .bashrc
```
In order to check the current version of Java that you have, copy the command below and you should get the current version as an output along with the OpenJDK Runtime Environment and the OpenJDK 64-Bit Server VM:

```
  $ java -version
```

![Imgur](https://i.imgur.com/bfOw0jp.png)