### Prerequisites:
* A Code editor
> Preferred: Visual Studio Code. 
* Python 3
* Robotframework

### Content:
* [Keywords](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#test-cases)
* [Settings in the Keywords Table](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#introduction)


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
robot -d results Forwiki/wikiii/key.robot
[ ERROR ] Parsing 'Forwiki/wikiii/key.robot' failed: File has no tests or tasks.

Try --help for usage information.
```

***

## Introduction:

Test cases can also have their own settings. Setting names are always in the second column, where keywords normally are, and their values are in the subsequent columns. Setting names have square brackets around them to distinguish them from keywords

***

### Settings in the Keyword Table
* [Documentation](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#documentation)
* [Tags](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#tags)
    * [Include/Exclude](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#includeexclude)
* [Arguments](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#arguments)
* [Return](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#return)
* [Teardown](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#teardown)
* [Timeout](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#timeout)

***

### [Documentation]

**[Documentation]** is used for specifying a keyword documentation in which if the keyword name is not enough to describe the function of a keyword, the documentation may contain a more detailed explanation.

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

**[Tags]** is used for tagging keywords. ``Tags`` are free text and they can be used at least for the following purpose:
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

**[Return]** is used for specifying user keyword return values. Check the syntax below:

```robotframework
*** Keywords ***                   
Keyword Name
    [Return]        foo    bar    zap             
``` 

**Note:** ``foo``,``bar``, and ``zap`` are common placeholder values used in giving examples.

Below is a simple example of the use of the [Return] setting:

```robotframework
*** Keywords ***
Return Keyword Test 1
    [Return]            foo

Return Keyword Test 2
    ${a}=               Return Keyword Test 1
    Log To Console      ${\n}${\n}${a}${\n}


*** Test Cases ***
Return Test
    Return Keyword Test 2

```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Return Test                                                           

foo

Return Test                                                           | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

Below is another example when returning a list:

```robotframework 
*** Keywords ***
Return Keyword Test 1
    @{list1}=           Create List         foo         bar         zap
    [Return]            @{list1}

Return Keyword Test 2
    ${a}=               Return Keyword Test 1
    FOR     ${item}  IN     ${a}
        Log To Console      ${\n}${item}
    END

*** Test Cases ***
Return Test
    Return Keyword Test 2
```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Return Test                                                           
['foo', 'bar', 'zap']
Return Test                                                           | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

### Using Special Keywords
*  ``Return From Keyword`` returns from the enclosing user keyword. This keyword can be used to return from a user keyword with PASS status without executing fully and can also return values similarly as with the ``[Return]`` setting. More details on how to use [here](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Return%20From%20Keyword).
*  ``Return From Keyword If`` returns from the enclosing keyword if condition is true and is a wrapper for ``Return From Keyword`` to return based on the given condition. More details on how to use [here](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Return%20From%20Keyword).

### [Teardown]

**[Teardown]** in keywords works pretty much the same way as a [test case teardown](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#teardown). Furthermore, the teardown is always a single keyword(user keyword or not) and the name of the keyword to be executed as a teardown can also be a variable. It gets executed when the keyword fails and all steps of the teardown are executed even if one of them fails. However, the failure in the keyword teardown will fail the test case and subsequent steps in the tests are not run. Below are the possible syntax:

```robotframework
*** Keywords ***                   
Keyword Name             
    [Teardown]          keyword         argument
``` 

or

```robotframework
*** Keywords ***                   
Keyword Name             
    [Teardown]          ${TEARDOWN}
``` 

Below are some examples:
* [Keyword has the teardown declared within itself.](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#keyword-has-the-teardown-declared-within-itself)
* [Keyword has the teardown declared outside of itself and is used as a variable.](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#keyword-has-the-teardown-declared-outside-of-itself-and-is-used-as-a-variable)

### Keyword has the teardown declared within itself.

```robotframework
*** Variables ***
@{list}     Hello       World       !


*** Keywords ***
Teardown Keyword Test3
    [Documentation]         This keyword has the teardown written directly
    ...                     in the same keyword.
    [Teardown]              Log To Console      ${\n}Teardown in Keyword Test3 is run.${\n}
    FOR     ${index}    IN      @{list}
        Log To Console      ${\n}${index}
    END


*** Test Cases ***
Teardown Test
    Teardown Keyword Test 3
    
```

**Output**:

```bash
==============================================================================
Key                                                                           
==============================================================================
Teardown Test                                                         
Hello

World

!

Teardown in Keyword Test3 is run.

Teardown Test                                                         | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

### Keyword has the teardown declared outside of itself and is used as a variable.

```robotframework
*** Variables ***
@{list}     Hello       World       !


*** Keywords ***
Teardown Keyword Test 1
    [Documentation]         This keyword is to be used as a teardown.
    Log To Console          ${\n}${\n}Keyword teardown for teardown Keyword test 2 is run.${\n}

Teardown Keyword Test 2
    [Documentation]         This keyword sets the other keyword as a variable and uses it.
    ${a}=                   Teardown Keyword Test 1
    FOR     ${index}    IN      @{list}
        Log To Console      ${\n}${index}
    END
    [Teardown]              ${a}


*** Test Cases ***
Teardown Test
    Teardown Keyword Test 2

```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Teardown Test                                                         

Keyword teardown for teardown Keyword test 2 is run.


Hello

World

!
Teardown Test                                                         | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```


### [Timeout]

**[Timeout]** in the settings table for the keywords area is identical to the syntax used with the [test case timeouts](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Test-Cases#timeout). As of Robot Framework 3.0.1, custom timeout messages are deprecated. Below is the syntax for [Timeout]:

```robotframework
*** Keywords ***                   
Keyword Name 
    [Timeout]    Time argument    
    keyword          
``` 

Below are a few examples:
* [Only Time Argument is provided as text.](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#only-time-argument-is-provided-as-text)
* [Only Time Argument is provided as variable.](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#only-time-argument-is-provided-as-variable)

### Only Time Argument is provided as text.

```robotframework
*** Keywords ***
Timeout Keyword Test3
    [Documentation]         This keyword has the Timeout written directly
    ...                     in the same keyword.
    [Timeout]               30 seconds
    Log To Console          ${\n}The timeout specified within the keyword is 30 seconds.

*** Test Cases ***
Timeout Test
    Timeout Keyword Test 3

```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Timeout Test                                                          
The timeout specified within the keyword is 30 seconds.
Timeout Test                                                          | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```


### Only Time Argument is provided as variable.

```robotframework
*** Keywords ***
Timeout Keyword Test 1
    [Documentation]         This keyword is to be used as a Timeout.
    [Arguments]             ${timeout}
    [Timeout]               ${timeout}
    Log To Console          ${\n}${\n}Timeout is ${timeout}${\n}


Timeout Keyword Test 2
    [Documentation]         This keyword sets the other keyword as a variable and uses it.
    Timeout Keyword Test 1  5 seconds  
 


*** Test Cases ***
Timeout Test
    Timeout Keyword Test 2

```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Timeout Test                                                          

Timeout is 5 seconds

Timeout Test                                                          | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

Another example:

```robotframework
*** Variables ***
${timeout}                 1 minute 10 seconds

*** Keywords ***
Timeout Keyword Test3
    [Documentation]         This keyword has the Timeout written directly
    ...                     in the same keyword.
    [Timeout]               ${timeout}

    Log To Console          ${\n}${\n}Timeout is ${timeout}${\n}

*** Test Cases ***
Timeout Test
    Timeout Keyword Test 3

```

**Output:**

```bash
==============================================================================
Key                                                                           
==============================================================================
Timeout Test                                                          

Timeout is 1 minute 10 seconds

Timeout Test                                                          | PASS |
------------------------------------------------------------------------------
Key                                                                   | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```