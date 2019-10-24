## Introduction
In this part, you will learn the basics of RobotFramework and how to use its commands which can be found in the [**Robot Framework Library**](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html).

### Prerequisites:
* A Code editor
> Preferred: Visual Studio Code. 
* Python 3
* Robotframework

---
## Project Setup
#### Step 1:

&nbsp;&nbsp;&nbsp; To begin, open your code editor.

#### Step 2:

* Create a new folder called ``SampleTestSuite``.
* Create a new folder inside the `SampleTestSuite` folder named `unit_test` .
* Under `unit_test` create a file and name it `test.robot`.

```bash
SampleTestSuite/
 └──unit_test/       
     └──test.robot       
```
---
## Writing your first robotframework test.

In Robot Framework, there are four(4) sections namely: 
* [Settings / Setting](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#settings)
```robotframework
*** Settings ***
# Settings here.
```
* [Variables / Variable](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#variable)
```robotframework
*** Variables ***
# Declare your variables here.
```
* [Keywords / Keyword](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#keywords)
```robotframework
*** Keywords ***
# Create your custom keywords here.
```
* [Test Case / Test Cases](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#test-case)
```robotframework
*** Test Cases***
# Implement your test cases here.
```

### *** Settings ***
```robotframework
*** Settings ***
Library                                  SampleLibrary
Resource                                 resource.robot
Default Tags                             sample-test-tag
Variables                                resource-variables.yaml
```
Settings is usually sits atop of your robot file. It contains all the settings you might have for your robot file like _*Library*_, _*Resource*_, _*Default Tags*_, _*Variables*_, etc.

### *** Variables***
```robotframework
*** Variables***
${element}                              Hello World!
```
Variables contains all your variable declarations. Robot requires that a scalar variable be initiated by a **$** sign followed by an opening and closing curly braces **{}**. It is important to note that variable types are set implicitly, for example:
```robotframework
${var}                                 hello world!
```
in this example, robot implicitly recognizes the value set to ${var} as a string. What about type *int*?
```robotframework
${var}                                 2
```
in this example, var is recognized as a type **int**.
Robot natively support other types of data, but in some cases, robot will require you import the builtin robot library **Collections** to perform operations on array data types such as dictionary or a lists.

### *** Keywords***
```robotframework
*** Keywords***
Print Hello World
    Log To Console                     Hello World!
```
Keywords lets you create a custom keyword atop other existing keywords. 

### *** Test Cases***
```robotframework
*** Test Cases***
This test should print out Hello World
    Print Hello World
```
Test Cases are what the robot runner looks for when executing your robot file. It is made up of keyword components that tests some feature and gives a **PASS** or **FAIL**.  
With all of that out of the way, let us begin creating your robot test.  
Open your **test.robot** file.  
Copy the code below.
```robotframework
# Settings here.
*** Settings ***

# Variable declarations here.
*** Variables ***

# Keywords here
*** Keywords ***

# Test Cases Here
*** Test Cases ***
This should print Hello World to the console.
    Log To Console                                  Hello World!
```
save your changes to the file. Now, you can run it. Open up a terminal, navigate to the directory containing the *test.robot* file and run the command below:
```bash
robot test.robot
```
If everything goes right, you should see the text "Hello World!" printed to your console.  
You have now written a simple robot test. Feel good? Well whatever, lets continue.  

You might have noticed that after the test run, files have been created. This is robotframework's feature of auto-generating test reports. You can open and inspect it to view how the test is generated.  

But doing that makes the directory cluttered and the output files is not contained. Normally we want to store the test results in a specified folder, Robot lets us do that without any third-party installation. To see what I am saying run the command below:
```bash
robot -d results test.robot
```
Now what?  
Same thing happened this time, but the notable difference is that a folder named **results** is created and inside it are all the output files.  
Ok, now we can output text messages in the console, you may ask, "What is the point of that?", well, nothing really, I just want to show you how to run a robot test. 