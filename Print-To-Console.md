In this part, you will learn the basics of RobotFramework and how to use its commands which can be found in the [**Robot Framework Library**](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html).

### Step 1:

Open your chosen editor such as [Visual Studio Code](https://code.visualstudio.com) in order to create a ``.robot`` file.

### Step 2:

Create a folder called ``Forwiki`` and create a new file called ``wiki.robot`` as shown below(the first image shows where to click to create a folder, and the second image shows where to click to create a file):

![Imgur](https://i.imgur.com/xyyAizb.png)

![Imgur](https://i.imgur.com/zvdO7T0.png)

### Step 3:

In Robot Framework, there are four(4) sections namely: 
* Settings
* Variable
* Keywords
* Test Case

```robotframework
*** Settings ***
```

```robotframework
*** Variable ***
```

```robotframework
*** Keywords ***
```

```robotframework
*** Test Case ***
```


```robotframework
*** Test Case ***
Test
    Log To Console                      This is a test.
```