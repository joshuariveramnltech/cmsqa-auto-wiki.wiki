In this part, you will learn the basics of RobotFramework and how to use its commands which can be found in the [**Robot Framework Library**](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html).

### Step 1:

Open your chosen editor such as [Visual Studio Code](https://code.visualstudio.com) in order to create a ``.robot`` file.

### Step 2:

Create a folder called ``Forwiki`` and create a new file called ``wiki.robot`` as shown below(the first image shows where to click to create a folder, and the second image shows where to click to create a file):

![Imgur](https://i.imgur.com/xyyAizb.png)

![Imgur](https://i.imgur.com/zvdO7T0.png)

### Step 3:

In Robot Framework, there are four(4) sections namely: 
* [Settings](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#settings)
* [Variable](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#variable)
* [Keywords](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#keywords)
* [Test Case](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#test-case)

#### Settings
```robotframework
*** Settings ***
```
This is the part where you will indicate the ``Library`` you want to use or a file you want to ``Resource``. 

![Imgur](https://i.imgur.com/ZleM0TL.png)

In ``Resource``, if the file you want to resource is within the same folder the file you want it resourced in, the correct way of resourcing it is as shown above(files: ``wiki.robot`` and ``forresource.robot`` are within the folder: ``forwiki``). 

However, if it is within a folder inside the same folder you are in, the image below is the correct approach(file: ``wiki.robot`` is within the folder: ``forwiki``, and the file to be resourced: ``forresource.robot`` is within the folder: ``testfolder`` that is inside the folder ``forwiki``) :

![Imgur](https://i.imgur.com/kM23n2y.png)

If, however, the file you want to resource is outside of the folder you are in, the correct approach in resourcing it would be(file: ``wiki.robot`` is within the folder: ``innerfolder``, and the file to be resourced is: ``forresource.robot`` that is within the folder: ``testfolder``):

![Imgur](https://i.imgur.com/Gaai05n.png)


#### Variable
```robotframework
*** Variable ***
```
#### Keywords
```robotframework
*** Keywords ***
```
#### Test Case
```robotframework
*** Test Case ***
```


```robotframework
*** Test Case ***
Test
    Log To Console                      This is a test.
```