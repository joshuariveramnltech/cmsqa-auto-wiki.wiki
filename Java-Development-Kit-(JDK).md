Download JAVA 8  from the link(``Make sure to choose Accept License Agreement``):

  https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html

Run the installer after downloading. 

To check if Java is automatically set or not do:

```python
  > javac
```
![Imgur](https://i.imgur.com/FIoSUx9.png)

If the display is:
  >    ‘javac’ is not recognized as an internal or external command, operable program or batch file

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

![Imgur](https://i.imgur.com/LV11xNl.png)

4. **Click Environment Variables**

![Imgur](https://i.imgur.com/dC8LpOl.png)

5. **Add JAVA_HOME to the path by clicking New...**

![Imgur](https://i.imgur.com/TVjhqYN.png)

6. **Type the texts below in the appropriate areas as seen in the image:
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

![Imgur](https://i.imgur.com/BZnEZvB.png)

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
