## Contents:
* [Windows](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Java#windows-installation-in-ubuntu)
* [Ubuntu](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Java#java-installation-in-ubuntu)

***

## Java Installation in Windows

## Installation:

### Step 1:

Download JAVA 8  from the link(``Make sure to choose Accept License Agreement``):

  https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html

### Step 2:

Run the installer after downloading. 

### Step 3:

To check if Java is automatically set or not do:

```python
  > javac
```
![Imgur](https://i.imgur.com/FIoSUx9.png)

If the display is:
  >    ‘javac’ is not recognized as an internal or external command, operable program or batch file

### Step 4:

You need to set up the Java Environment Variable Path:

```python
  Open ‘Control Panel’ by typing in start Control Panel >> ‘System and Security’ >>‘System’ or right click ‘MyComputer’ >> choose ‘Properties’
```
```python
  >> Choose ‘Advanced System Settings’ >> Under the Advanced tab choose the ‘Environment Variables...’
```
Follow the pictures below and click the highlighted areas:

1. **Click Systems and Security once Control Panel has been opened.**
![Imgur](https://i.imgur.com/YALZ2Lk.png)


2. **Click System**

![Imgur](https://i.imgur.com/ecTxsyo.png)

In the ``Systems Variables``(bottom one), select ``New`` and define the variable name and the variable value as:


3. **Click Advanced System Settings**

![Imgur](https://lh3.googleusercontent.com/_KNhU7CfuIsHtdgNQicW6fNo2j_5xK__-Q9FqVIB7kCo33ojogUN3hqHfgZSlAHm8vt6MJjuF2sxxWytxrj1Wlrx81RbP3sb9AWClcXjSui2zKguWo9RNdbi-FB7GF9YgkO77nih-YG1MsBJLwRiu5ZhS71xBljJt12iyFsiFr1eZsv9cp6tYczEMPj-UJ68rt-iEZEi35GSuJaUyXWIvp0lDurYeu1KkNkAXtjBZjuCp0XbUtdCxdXiFPR4pNDrUe-hixpTGxPpgGRrwmgIu4yagXgi9sMZhX9O9lEa_1ZILgG1ouFHIXLEXuqSlcGZ3K6xDjTRm9oNDwrGLkQmnO_Xx-LqmVgpZLCUvIGHW1GaKDVhlCf_fUwCLgqLr1UEuiRjpfsJm-C5EtcG2Nf7bNrbVeQ4XeQzqD__53VRUBgtmDavxT99ZsvQqlL-P6wUnB2Tvewc3F9XX-O_n9i7Y91Tp32HBv2hlszYbaluJZl7lUpDk3Kfw4uA0OmjZuB1Ygq-ecXwVGJNKyQnzJOZ4bkxVJ9PIIP50Gi3rgp9Ld_GZhjORhtnc3g88TaXF4mdDBH5Uje-43zl-yMXZWWw6O1qU1RkHVC5GUvhXzOQfI420Tc8edxTcbAJzwuIpEWZchufCjf_Nl9Q8G3OswH7w5ecDisjxAO-dr0gFcORwsE2H4yyaTlKabifaONosZbMEyxRvvf4JQ52dxs46AlEHFkOEwxxm9QY5vvFg_5Z6jC6dsk=w1531-h766-no)

4. **Click Environment Variables**

![Imgur](https://i.imgur.com/dC8LpOl.png)

5. **Add JAVA_HOME to the path by clicking New...**

6. **Type the texts below in the appropriate areas as seen in the image**:
```
  JAVA_HOME

  C:\Program Files\Java\jdk1.8.0_45
```

![Imgur](https://i.imgur.com/ifTJjKY.png)

For the ``jdk1.8.0_45``, change it to the real location. Modify the value to reflect the real location.

7. Next, look for the Path in the system variables then press the *Edit…* button. Add the ff:

```
  %JAVA_HOME%\bin
```

### Step 5:
Finally, go to ``Start`` and type ``cmd`` or press the ``Windows key``+``R`` and then type the commands below to the cmd to show Java information:

```python 
  > java -version
```

![Imgur](https://i.imgur.com/mUI7d77.png)

or 
```python 
  > javac
``` 

![Imgur](https://i.imgur.com/eVsEwrt.png)

Note: Restart the computer in order to make your system aware of these changes or restart the system once you are done with the complete Appium installation process.

***

## Java Installation in Ubuntu

## Installation:

### Step 1:

Install Java in Ubuntu by using the command below in your terminal:
```
  $ sudo apt-get install openjdk-7-jdk
```
![Imgur](https://i.imgur.com/CvTArzQ.png)

### Step 2:

Since Appium requires both the ``JAVA_HOME`` variable and Java in your path, you need to edit the ``~/.bashrc`` file by doing the following:
```
  $ sudo nano ~/.bashrc
```

![Imgur](https://i.imgur.com/cCt2YLY.png)

### Step 3:

Type your password when prompted. Type the path of the java folder in your computer inside the ``~/.bashrc`` file as seen below:

```python
     export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64"
     export PATH="$PATH:$JAVA_HOME"
```
```
  $ source .bashrc
```

### Step 4

In order to check the current version of Java that you have, copy the command below and you should get the current version as an output along with the OpenJDK Runtime Environment and the OpenJDK 64-Bit Server VM:

```
  $ java -version
```

![Imgur](https://i.imgur.com/bfOw0jp.png)