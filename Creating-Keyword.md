### Prerequisites:
* A Code editor
> Preferred: Visual Studio Code. 
* Python 3
* Robotframework


***

## KEYWORDS

As mentioned in [keyword](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Printing-To-Console#-keywords), keywords allow you to create a custom keyword using existing keywords from the [Builtin Library](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Convert%20To%20Integer) or the other libraries depending on the task needed to be executed.

A keyword has an identical syntax with a test case such that the user keyword names are in the first column like in a test case and the keywords used within it are either from keywords in test libraries or other user keywords created. To have a clearer idea:

```robotframework
*** Keywords ***                   
Keyword Name             
    keyword          
``` 

```robotframework
*** Test Cases ***
Test Case Name
    keyword
``` 

Let's try creating a keyword. For this, our goal is to convert a value into binary, bytes, string, and then into integer. Take a look at the code below:

```robotframework
*** Variable ***
${value}                    20

*** Keywords ***
#convert  20

Conversion Keyword
    Log To Console          ${\n}This is the original value: ${value}

    ${value}=               Convert To Binary               10
    Log To Console          ${\n}This is the binary: ${value}

    ${value}=               Convert To Bytes                ff 00 07      
    Log To Console          ${\n}This is the bytes: ${value}

    Convert To String       ${value}          
    Log To Console          ${\n}This is the string: ${value}

    ${value}=               Convert To Integer              FF AA               16
    Log To Console          ${\n}This is the integer: ${value}


*** Test Case ***
Display
    Conversion Keyword
```

**OUTPUT**

```bash
==============================================================================
Key                                                                           
==============================================================================
Display                                                               
This is the original value: 20

This is the binary: 1010

This is the bytes: ff 00 07

This is the string: ff 00 07

This is the integer: 65450
Display                                                               | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

The same thing can also be achieved if we substitute the code in the [test case area](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases). However, the main difference is a test case without a keyword area will still work, but a keyword without a test case area will not work.

**Note:** Remember to include a test case when you run your keywords as seen in the example above and as mentioned in the previous paragraph since leaving it blank or removing the ``*** Test Cases ***`` all together will produce an error:

```bash
robot -d results Forwiki/wikishits/key.robot
[ ERROR ] Parsing 'Forwiki/wikii/key.robot' failed: File has no tests or tasks.

Try --help for usage information.
```
