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
* [Documentation](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#documentation)
* [Tags](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#tags)
    * [Include/Exclude](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#includeexclude)
* [Setup](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#setup)
* [Teardown](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#teardown)
* [Template](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#template)
* [Timeout](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#timeout)

***

### [Documentation]
 **[Documentation]** is exactly similar to how it is use in the [Keywords Area](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#documentation), just it is within a test case to further provide definition of what the test case does in case the test case name is not enough to fully tell its purpose or function. 

```robotframework

*** Test Cases ***
Documentation Test Case 1
    [Documentation]               This keyword shows how documentation
    ...                           can be used for the test cases.
    Log To Console                ${\n} Documentation Test Case 1 Run Complete.

```

**Output**:

```bash
==============================================================================
Key                                                                           
==============================================================================
Documentation Test Case 1 :: This keyword shows how documentation ... 
 Documentation Test Case 1 Run Complete.
Documentation Test Case 1 :: This keyword shows how documentation ... | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```


### [Tags]

**[Tags]**, as discussed in [Keywords](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#tags) is used for tagging test cases. ``Tags`` are free text and they can be used at least for the following purpose:
* Tags are shown in test reports, logs, and in the test data so tags provide metadata to test cases.
* Statistics about test cases (total, passed, failed are automatically collected based on tags).
* With tags, you can [include or exclude](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#by-tag-names) test cases to be executed.
* With tags, you can specify which test cases are considered [critical](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#setting-criticality). 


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

### [Setup]

**[Setup]** (also known as ``Test Setup``) is something that is executed first before a test case, which is the opposite of the [``[Teardown]``](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#teardown). It is, like the teardown, always a single keyword although there are other approaches when multiple keywords need to be used, and it is useful when certain actions need to be done and uniform for every run of every test case such as opening the browser as one example. Below is the syntax:

```robotframework
*** Settings ***
Test Setup          Keyword
```

Below is an example of a working code that opens the Google Chrome browser and searches certain strings. The code uses the keywords from the [``Selenium Library``](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html) with specific keywords such as: [``Open Browser``](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Open%20Browser) and [``Press Keys``](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Press%20Keys) are used. Also, it works similarly to [``Suite Setup``](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#suite-setup-and-teardown) except Suite Setup is for a suite.


> **Note:** Remember to install the Selenium Library by going to your ``terminal`` and typing ``pip3 install robotframework-seleniumlibrary`` in order to be able to use the keywords from the library.

```robotframework
*** Settings ***
Library                             SeleniumLibrary

Test Setup                          Open Browser
...                                 http://www.google.com
...                                 Chrome        


*** Variable ***
#css selector of the element
${googlebar}                        css= .gLFyf


*** Keywords ***
Type and Search
  [Documentation]                   Accepts an argument to search in google.
  [Arguments]                       ${search}
  Page Should Contain Element       ${googlebar}
  Input Text                        ${googlebar}            ${search}
  Press Keys                        none                    RETURN


*** Test Case ***
Search Robot Framework In Google
  [Documentation]                   Passes the 'Robot Framework' string as argument.
  [Tags]                            search-robot
  Type and Search                   Robot Framework

Search Selenium Library In Google
  [Documentation]                   Passes the 'Selenium Library' string as argument.
  [Tags]                            search-selenium
  Type and Search                   Selenium Library

```

**Output:**

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Search Robot Framework In Google :: Passes the 'Robot Framework' s... | PASS |
------------------------------------------------------------------------------
Search Selenium Library In Google :: Passes the 'Selenium Library'... | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
2 critical tests, 2 passed, 0 failed
2 tests total, 2 passed, 0 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
```

Notice how when you run the code, although the ``Open Browser`` keyword is written in the ``*** Settings ***`` area as the keyword after the ``Test Setup`` and not within the keyword ``Type and Search``, the Open Browser is run after every test case. Furthermore, regardless if the test case passes or fails, it will not affect the following test case to be run.


### [Teardown]

**[Teardown]** (also known as ``Test Teardown``) is executed when a test case fails so it can be used for clean-up activities regardless if the test passes or fails such as, for example, closing the application. Furthermore, all the keywords in teardown are executed even if one of them fails. Also, it works similarly to [``Suite Teardown``](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#suite-setup-and-teardown) except Suite Teardown is for a suite.

```robotframework
*** Settings ***
Test Teardown          Keyword
```

In this area, we will be using the previous code shown in [Test Setup](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#setup) but with the additional Selenium Library keyword [``Close Browser``](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Close%20Browser) after ``Test Teardown`` in order to close the browsers after a test case is run. 

```robotframework
*** Settings ***
Library                             SeleniumLibrary

Test Setup                          Open Browser
...                                 http://www.google.com
...                                 Chrome 

Test Teardown                       Close Browser


*** Variable ***
#css selector of the element
${googlebar}                        css= .gLFyf


*** Keywords ***
Type and Search
  [Documentation]                   Accepts an argument to search in google.
  [Arguments]                       ${search}
  Page Should Contain Element       ${googlebar}
  Input Text                        ${googlebar}            ${search}
  Press Keys                        none                    RETURN


*** Test Case ***
Search Robot Framework In Google
  [Documentation]                   Passes the 'Robot Framework' string as argument.
  [Tags]                            search-robot
  Type and Search                   Robot Framework

Search Selenium Library In Google
  [Documentation]                   Passes the 'Selenium Library' string as argument.
  [Tags]                            search-selenium
  Type and Search                   Selenium Library

```

**Output:**

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Search Robot Framework In Google :: Passes the 'Robot Framework' s... | PASS |
------------------------------------------------------------------------------
Search Selenium Library In Google :: Passes the 'Selenium Library'... | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
2 critical tests, 2 passed, 0 failed
2 tests total, 2 passed, 0 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
```

Now in this one, as stated previously, the ``Test Teardown`` will close the opened browser after every test case. 

### [Template]

**[Template]** converts a normal keyword-driven test cases into data-driven tests. A ``keyword-driven`` test case is constructed from keywords and their possible arguments. In using the template, instead of repeating the same keyword multiple times per test case, it is possible to use it only once per test or once per file. Template arguments can accept both normal positional and named arguments, as well as arguments embedded to the keyword name.  However, it is not possible to define a template using variable. Below is the syntax:

```robotframework
*** Test Case ***
Test case name
    [Template]       keyword name
    Argument
```

Below are examples where the same code used in Test Setup and Test Teardown is used, but with changes made to fit the syntax per category:
* [Templates per Test Case](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#template-per-test-case)
* [Template using several arguments for one keyword](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#template-using-several-arguments-for-one-keyword)
* [Template used with For Loop](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#template-used-with-for-loop)

### Template per Test Case

```robotframework
*** Settings ***
Library                             SeleniumLibrary

Test Setup                          Open Browser
...                                 http://www.google.com
...                                 Chrome 

Test Teardown                       Close Browser


*** Variable ***
#css selector of the element
${googlebar}                        css= .gLFyf


*** Keywords ***
Type and Search
  [Documentation]                   Accepts an argument to search in google.
  [Arguments]                       ${search}
  Page Should Contain Element       ${googlebar}
  Input Text                        ${googlebar}            ${search}
  Press Keys                        none                    RETURN


*** Test Case ***
Search Robot Framework In Google
  [Documentation]                   Passes the 'Robot Framework' string as argument.
  [Template]                        Type and Search
  Robot Framework

Search Selenium Library In Google
  [Documentation]                   Passes the 'Selenium Library' string as argument.
  [Template]                        Type and Search
  Selenium Library

```

**Output:**

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Search Robot Framework In Google :: Passes the 'Robot Framework' s... | PASS |
------------------------------------------------------------------------------
Search Selenium Library In Google :: Passes the 'Selenium Library'... | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
2 critical tests, 2 passed, 0 failed
2 tests total, 2 passed, 0 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
```

It still functions how it is supposed to function as shown in the previous examples, just in this one the syntax used is for the template setting.

### Template using several arguments for one keyword

```robotframework
*** Settings ***
Library                             SeleniumLibrary

Test Setup                          Open Browser
...                                 http://www.google.com
...                                 Chrome 

Test Teardown                       Close Browser


*** Variable ***
#css selector of the element
${googlebar}                        css= .gLFyf


*** Keywords ***
Passes the ${search} string as argument.
  Page Should Contain Element       ${googlebar}
  Input Text                        ${googlebar}            ${search}
  Press Keys                        none                    RETURN


*** Test Case ***
Template With Embedded Arguments
  [Template]                        Passes the ${search} string as argument.
  Robot Framework
  Selenium Library

```

**Output**:

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Template With Embedded Arguments                                      | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
```

In this one, two arguments: ``Robot Framework`` and ``Selenium Library`` were passed in a single test case. [Arguments] is omitted from the original code and the name of the keyword in the area ``*** Keywords ***`` is changed to something that accepts a variable. This reduces the amount of test case needed from 2 to just 1 to search both strings.

### Template used with For Loop

```robotframework
*** Settings ***
Library                             SeleniumLibrary

Test Setup                          Open Browser
...                                 http://www.google.com
...                                 Chrome 

Test Teardown                       Close Browser


*** Variable ***
#css selector of the element
${googlebar}                        css= .gLFyf

@{strings}                          Robot Framework         Selenium Library             

*** Keywords ***
Passes the ${search} string as argument.
  Page Should Contain Element       ${googlebar}
  Input Text                        ${googlebar}            ${search}
  Press Keys                        none                    RETURN


*** Test Case ***
Template and For Loops
  [Template]                        Passes the ${search} string as argument.
  FOR   ${item}   IN    @{strings}
    ${item}
  END

```

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Template and For                                                      | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
```

This approach is useful assuming there is a huge amount of strings we need to make the keyword search which reduces the need to specify everything again and again within the codes and it can just easily be edited in the variables itself.


### [Timeout]

**[Timeout]** sets the default timeout value for a test case or all test cases as there are two ways to write a timeout: ``Test Timeout`` which sets the value for all test cases, and ``[Timeout]`` which sets the value for that test case only. Below are the two syntax:

```robotframework
*** Settings ***
Test Timeout        2 minutes
```

or

```robotframework
*** Test Case ***                   
Test Case Name  
    [Timeout]      Argument        
``` 

Below are some examples for each of them:
* [Test Timeout](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#test-timeout)
* [[Timeout]](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#timeout-1)

### Test TImeout

```robotframework
*** Settings ***
Library                             SeleniumLibrary

Test Setup                          Open Browser
...                                 http://www.google.com
...                                 Chrome 

Test Teardown                       Close Browser

Test Timeout                        30 seconds

*** Variable ***
#css selector of the element
${googlebar}                        css= .gLFyf

@{strings}                          Robot Framework         Selenium Library         Appium             

*** Keywords ***
Passes the ${search} string as argument.
  Page Should Contain Element       ${googlebar}
  Input Text                        ${googlebar}            ${search}
  Press Keys                        none                    RETURN


*** Test Case ***
Template and For Loops
  [Template]                        Passes the ${search} string as argument.
  FOR   ${item}   IN    @{strings}
    ${item}
  END

```

**Output:**

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Template and For Loops                                                | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
```

If, say, the test somehow fails due to the timeout this is how things will be displayed(editing the code used where switching the timeout from 30 seconds to just 5 seconds to trigger an error and make the test fail):

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Template and For Loops                                                | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
``` 

### [Timeout]

```robotframework
*** Settings ***
Library                             SeleniumLibrary

Test Setup                          Open Browser
...                                 http://www.google.com
...                                 Chrome 

Test Teardown                       Close Browser

*** Variable ***
#css selector of the element
${googlebar}                        css= .gLFyf
${merriambar}                       css= #s-term

@{googlesearch}                     Robot Framework         Selenium Library             

@{definitionsearch}                 Framework definition    Library definition

*** Keywords ***
Passes the ${search} string as argument.
  Page Should Contain Element       ${googlebar}
  Input Text                        ${googlebar}            ${search}
  Press Keys                        none                    RETURN

Passes the ${word} to be searched with definition
  Page Should Contain Element       ${googlebar}
  Input Text                        ${googlebar}            ${word}
  Press Keys                        none                    RETURN


*** Test Case ***
Template and For Loops for Google
  [Template]                        Passes the ${search} string as argument.
  [Timeout]                         30 seconds
  FOR   ${item}   IN    @{googlesearch}
    ${item}
  END

Template and For Loops for the Definition of words
  [Template]                        Passes the ${word} to be searched with definition
  [Timeout]                         30 seconds
  FOR   ${item}   IN    @{definitionsearch}
    ${item}
  END

```

**Output:**

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Template and For Loops for Google                                     | PASS |
------------------------------------------------------------------------------
Template and For Loops for the Definition of words                    | PASS |
------------------------------------------------------------------------------
Wiki                                                                  | PASS |
2 critical tests, 2 passed, 0 failed
2 tests total, 2 passed, 0 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
```

The changes in the code above is the addition of another test case that searches the definition of some words, plus the application of the [Timeout] within the test cases. As previously done, if the test cases fail due to the timeout then something similar to this will be displyed(the timeout values per test cases are changed to ``2 seconds`` and ``3 seconds`` respectively.):

```bash
==============================================================================
Wiki                                                                          
==============================================================================
[ WARN ] Keyword 'Capture Page Screenshot' could not be run on failure: Test timeout 2 seconds exceeded.
Template and For Loops for Google                                     | FAIL |
Setup failed:
Test timeout 2 seconds exceeded.
------------------------------------------------------------------------------
[ WARN ] Keyword 'Capture Page Screenshot' could not be run on failure: Test timeout 3 seconds exceeded.
Template and For Loops for the Definition of words                    | FAIL |
Test timeout 3 seconds exceeded.
------------------------------------------------------------------------------
Wiki                                                                  | FAIL |
2 critical tests, 0 passed, 2 failed
2 tests total, 0 passed, 2 failed
==============================================================================
Output:  /home/lean/Desktop/4wiki/results/output.xml
Log:     /home/lean/Desktop/4wiki/results/log.html
Report:  /home/lean/Desktop/4wiki/results/report.html
```