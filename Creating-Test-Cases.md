### Prerequisites:
* A Code editor
> Preferred: Visual Studio Code. 
* Python 3
* Robotframework

### Content:
* [Test Cases](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#test-cases)
* [Settings in the Test Case Table](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#introduction)

***

## TEST CASES

**Test Cases** as mentioned in [Keyword](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword), both share an identical structure in which both can be written as follows:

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

Test Cases are constructed in test case tables from the available keywords. Keywords can be imported from [test libraries or resource files](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Printing-To-Console#-settings-) or created from the Keyword area.

Below is similar to the code from [Keyword](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword) area with changes wherein the code in ``Conversion Keyword``, along with the name, is moved to be in the ```*** Test Case ***``` area leaving the ```*** Keywords ***``` area empty aside from a single line comment. Notice how it still produces the same output:

```robotframework
*** Variable ***
${value}                    20

*** Keywords ***
#convert  20


*** Test Case ***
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
```

**OUTPUT**

```bash
==============================================================================
Key                                                                           
==============================================================================
Conversion Keyword                                                    
This is the original value: 20
..
This is the binary: 1010
..
This is the bytes: ff 00 07
..
This is the string: ff 00 07
..
This is the integer: 65450
Conversion Keyword                                                    | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

Another simpler example:

```robotframework
*** Test Case ***
Keyword Example 1
    [Tags]                  hello
    Log To Console          ${\n}Hello

Keyword Example 2
    [Tags]                  world
    Log To Console          ${\n}World
```
**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Keyword Example 1                                                     
Hello
Keyword Example 1                                                     | PASS |
------------------------------------------------------------------------------
Keyword Example 2                                                     
World
Keyword Example 2                                                     | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
2 critical tests, 2 passed, 0 failed
2 tests total, 2 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

Additionally, the test case may be formatted wherein the keyword names within ```*** Keywords ***`` can be listed to run the keywords without specifying which to run in the command line:

```robotframework
*** Keywords ***
Keyword Example 1
    [Tags]                  hello
    Log To Console          ${\n}Hello

Keyword Example 2
    [Tags]                  world
    Log To Console          ${\n}World

*** Test Case ***
Display 
    Keyword Example 1
    Keyword Example 2
```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Display                                                               
Hello
.
World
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


***

## Introduction:

Test cases can also have their own settings. Setting names are always in the second column, where keywords normally are, and their values are in the subsequent columns. Setting names have square brackets around them to distinguish them from keywords

***

### Settings in the Test Case Table
* [Documentation](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#documentation)
* [Tags](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#tags)
    * [Include/Exclude](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#includeexclude)
* [Arguments](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#arguments)
* [Return](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#return)
* [Teardown](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#teardown)
* [Timeout](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#timeout)

***

### [Documentation]

**[Documentation]** is used for specifying a test case documentation in which if the keyword name is not enough to describe the function of a keyword, the documentation may contain a more detailed explanation.

```robotframework
*** Keywords ***                   
Keyword Name
    [Documentation]
    keyword          
``` 

Applying it to actual codes:

```robotframework
*** Keywords ***
Keyword Example
    [Documentation]         This is a keyword for printing "Hello World!"
    Log To Console          Hello World!

*** Test Case ***
Display
    Keyword Example
```

**Note:** To allow multiple lines, use ellipsis ``...`` as shown below:

```robotframework
*** Keywords ***
Keyword Example
    [Documentation]         This is a keyword for
    ...                     printing "Hello World!"
    Log To Console          Hello World!

*** Test Case ***
Display
    Keyword Example
```


### [Tags]

**[Tags]** is used for tagging test cases. ``Tags`` are free text and they can be used at least for the following purpose:
* Tags are shown in test reports, logs, and in the test data so tags provide metadata to test cases.
* Statistics about test cases (total, passed, failed are automatically collected based on tags).
* With tags, you can [include or exclude](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#by-tag-names) test cases to be executed.
* With tags, you can specify which test cases are considered [critical](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#setting-criticality). 

```robotframework
*** Keywords ***                   
Keyword Name   
    [Tags]      
    keyword          
``` 

Applying it to actual codes:

```robotframework
*** Test Case ***
Keyword Example 1
    [Tags]                  hello
    Log To Console          ${\n}Hello

Keyword Example 2
    [Tags]                  world
    Log To Console          ${\n}World
```

### Include/Exclude

It is possible to include and exclude test cases by ``tag`` names using the following commands:
*  --include (-i)
*  --exclude (-e)

```robotframework
*** Test Case ***
Keyword Example 1
    [Tags]                  hello
    Log To Console          ${\n}Hello

Keyword Example 2
    [Tags]                  world
    Log To Console          ${\n}World

Keyword Example 3
    [Tags]                  display
    Log To Console          ${\n}Display in log
```

Examples using the code above for displaying hello and world:

``robot -d results -e hello Forwiki/wikiii/key.robot``

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Keyword Example 2                                                     
World
Keyword Example 2                                                     | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

``robot -d results -i hello Forwiki/wikiii/key.robot``

```bash
==============================================================================
Key                                                                           
==============================================================================
Keyword Example 1                                                     
Hello
Keyword Example 1                                                     | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

A default result if the ``-i`` or ``-e`` is not included is:

`` robot -d results -i world -i display -e hello Forwiki/wikiii/key.robot``

```bash
==============================================================================
Key                                                                           
==============================================================================
Keyword Example 2                                                     
World
Keyword Example 2                                                     | PASS |
------------------------------------------------------------------------------
Keyword Example 3                                                     
Display in log
Keyword Example 3                                                     | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
2 critical tests, 2 passed, 0 failed
2 tests total, 2 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

Furthermore, there can be multiple tags for a keyword. See ``Keyword Example 2``:

``robot -d results -i cms Forwiki/wikiii/key.robot``

```robotframework
*** Test Case ***
Keyword Example 1
    [Tags]                  hello
    Log To Console          ${\n}Hello

Keyword Example 2
    [Tags]                  world           cms
    Log To Console          ${\n}World

Keyword Example 3
    [Tags]                  display
    Log To Console          ${\n}Display in log
```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Keyword Example 2                                                     
World
Keyword Example 2                                                     | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

**Note:** **Reserved Tags** are certain tags that have a predefined meaning for Robot Framework itself so using them for other purposes can have unexpected results. All special tags Robot Framework has and will have in the future have the ``robot:`` prefix. To avoid problems, users should not use any tag with this prefixes unless actually activating the special functionality. Listed below are the only special tag as of the moment of writing:
* ``robot:exit`` 
* ``robot:no-dry-run``

### [Arguments]

**[Arguments]** is used in keywords that need to take some arguments. Below is the syntax:
* [One Argument With Default Value](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#one-argument-with-default-value)
* [Two Arguments with Defaults](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#two-arguments-with-defaults)
* [Default Based On Earlier Argument](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#default-based-on-earlier-argument)

```robotframework
*** Keywords ***                   
Keyword Name
    [Arguments]         ${variable}             
    keyword             ${variable}
``` 

Applying it, the codes below shows two keywords: one passing the variable/s (Argument Example 1 ), and then the other receiving the variable/s and using them(Argument Taker).

### One Argument With Default Value

```robotframework
*** Keywords ***
Argument Taker
    [Arguments]             ${var1}
    Log To Console          ${\n}${var1}

*** Test Case ***
Argument Example 1
    Argument Taker         3
```
**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Argument Example 1                                                    
3
Argument Example 1                                                    | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

### Two Arguments With Defaults

```robotframework
*** Keywords ***
Argument Taker
    [Arguments]             ${var1}             ${var2}
    Log To Console          ${\n}${var1}
    Log To Console          ${\n}${var2}

*** Test Case ***
Argument Example 1
    Argument Taker         3                   2
```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Argument Example 1                                                    
3

2
Argument Example 1                                                    | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

### Default Based On Earlier Argument

```robotframework
*** Keywords ***
Argument Taker
    [Arguments]             ${var1}             ${var2}=${var1}         ${var3}=${var1} and ${var2}
    Should Be Equal         ${var1}             ${var2}
    Log To Console          ${\n}${var1}        ${\n}${var2}

    Should Be Equal         ${var3}             ${var1} and ${var2}
    Log To Console          ${\n}${var3}        ${\n}${var1} and ${var2}

*** Test Case ***
Argument Example 1
    Argument Taker            3
```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Argument Example 1                                                    
3

3 and 3
Argument Example 1                                                    | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

### [Return]


```robotframework
*** Keywords ***                   
Keyword Name             
    keyword          
``` 

### [Teardown]

```robotframework
*** Keywords ***                   
Keyword Name             
    keyword          
``` 

### [Timeout]

```robotframework
*** Keywords ***                   
Keyword Name             
    keyword          
``` 
