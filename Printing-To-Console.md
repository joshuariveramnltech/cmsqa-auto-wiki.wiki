## Introduction
In this part, you will learn the basics of RobotFramework and how to use its commands which can be found in the [**Robot Framework Library**](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html).

### Prerequisites:
* A Code editor
> Preferred: Visual Studio Code. 
* Python 3
* Robotframework

---
## Project Setup
### Step 1:

&nbsp;&nbsp;&nbsp; To begin, open your code editor.

### Step 2:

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

### Settings
```robotframework
*** Settings ***
```
This is the part where you will indicate the ``Library`` you want to use or a file you want to ``Resource``. 

In ``Resource``, if the file you want to resource is within the same folder the file you want it resourced in, the correct way of resourcing it is as shown above(files: ``wiki.robot`` and ``forresource.robot`` are within the folder: ``forwiki``). 

```robotframework
*** Settings ***
Library          SeleniumLibrary

Resource         forresource.robot
```

However, if it is within a folder inside the same folder you are in like the one shown above,  below is the correct approach(file: ``wiki.robot`` is within the folder: ``forwiki``, and the file to be resourced: ``forresource.robot`` is within the folder: ``testfolder`` that is inside the folder ``forwiki``) :


```bash
4wiki/
 └──forwiki/
     ├──testfolder/
     |   └──forresource.robot           
     └──wiki.robot        
```

```robotframework
*** Settings ***
Library          SeleniumLibrary

Resource         testfolder/forresource.robot
```

If, however, the file you want to resource is outside of the folder you are in, the correct approach in resourcing it would be(file: ``wiki.robot`` is within the folder: ``innerfolder``, and the file to be resourced is: ``forresource.robot`` that is within the folder: ``testfolder``):

```bash
4wiki/
 └──forwiki/
     ├──testfolder/
     |   └──innerfolder/
     |       └──wiki.robot           
     └──forresource.robot        
```

```robotframework
*** Settings ***
Library          SeleniumLibrary

Resource         ../forresource.robot
```

Another variation similar to with what was done above, adding another folder where the file to be resourced: ``forresource.robot`` is within the folder: ``testfolder`` that has the folder:``innerfolder`` which contains the folder: ``anotherfolder`` will just require you to add another ``../`` in your resource path as shown below:

```bash
4wiki/
 └──forwiki/
     ├──testfolder/
     |   └──innerfolder/
     |       └──anotherfolder/
     |           └──wiki.robot           
     └──forresource.robot        
```

```robotframework
*** Settings ***
Library          SeleniumLibrary

Resource         ../../forresource.robot
```

Swapping the place of the file to be resourced: ``forresource.robot`` and ``wiki.robot`` changes the file path to something that shows the list of folders you need to get into to get to the file to be resourced as shown below:

```bash
4wiki/
 └──forwiki/
     ├──testfolder/
     |   └──innerfolder/
     |       └──anotherfolder/
     |           └──forresource.robot         
     └──wiki.robot       
```
```robotframework
*** Settings ***
Library          SeleniumLibrary

Resource         innerfolder/anotherfolder/forresource.robot
```

Combining the approaches mentioned above where you will need to get out of the folder you are within, and then you will need to get in another folder to get to the file you want to resource, you will need to do the approach shown below(``2innerfolder`` is added):
```bash
4wiki/
 └──forwiki/
     └──testfolder/
         └──innerfolder/
             ├──2innerfolder/
             |   └──forresource.robot  
             └──anotherfolder/                
                 └──wiki.robot       
```

```robotframework
*** Settings ***
Library          SeleniumLibrary

Resource         ../2innerfolder/forresource.robot
```

#### Variable
```robotframework
*** Variable ***
```
This is the part where you may declare the variables that you are going to use:

```robotframework
*** Variable ***
${message}         Hi
${num}             4
${element}         "css: .sidenav-sh .list-group-item:nth-child(1)"
```

#### Keywords
```robotframework
*** Keywords ***
```

In this part, you may create a method with a specific function by combining a set of keywords that accomplishes a goal or purpose. The name of the keywords may be called in the Test Case area or by other keywords. Keywords can be found in libraries.

```robotframework
*** Keywords ***
Show log
    Log To Console    ${message}
```

#### Test Case
```robotframework
*** Test Case ***
```

In this part, you may call existing keywords and use them according to what you want to be tested or what action to ideally be performed is as shown in the image below:

```robotframework
*** Test Case ***
Testing
    Show log
```

``Log To Console`` is a keyword from the ``Robot Framework``'s library:

![Imgur](https://i.imgur.com/IMUkTEe.png)


***

### Log To Console Keyword

To be able see the output of what you currently have, you will need to open the terminal in the root folder. It can be done by doing the steps below:

**Current code**:

```robotframework
*** Variable ***
${message}            Hi

*** Keywords ***
Show log
    Log To Console    ${message}

*** Test Case ***
Testing
    Show log
```


### Step 1:

Open the terminal, then type ``robot -d results wiki.robot``. ``-d results`` creates a new folder called ``results`` that contains the following files: ``log.html``, ``output.xml``, and ``report.html``. Furthermore, screenshots taken during run time will be stored in this folder as well. 

Running the command will produce the following output:

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Testing                                                               Hi
Testing                                                               | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

Another test of the output:

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Testing                                                               This is a test.
Testing                                                               | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

***

### TRY:

1. Print to terminal the word, "Spiralworks"
2. Print to terminal the current date and time.

**Output should be:**
```bash
==============================================================================
Wiki                                                                          
==============================================================================
Testing                                                               2019-10-24 14:54:23
Testing                                                               | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

3. Add the numbers: ``33`` and ``7``, then display the answer to the terminal. The answer should not be hardcoded. 

**Output should be:**
```bash
==============================================================================
Wiki                                                                          
==============================================================================
Testing                                                               40
Testing                                                               | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

4. Make two variables and then combine them in the output without creating another variable or using a separate keyword:

     ${var1}     This is:
 
     ${var2}     Sparta.

5. With the same two variables above, Log To console the same output but this time, using a new variable called ${ans} to store the combination of the two variables. 


**Output for 4 & 5 should be:**
```bash
==============================================================================
Wiki                                                                          
==============================================================================
Testing                                                               This is:Sparta.
Testing                                                               | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```