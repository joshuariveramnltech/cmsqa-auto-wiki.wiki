A keyword has an identical syntax with a test case such that the user keyword names are in the first column like in a test case, and the keywords used within it are either from keywords in test libraries or other user keywords created. To have a clearer idea:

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
    Log To Console          ${\n}This is the interger: ${value}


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

This is the interger: 65450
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

The same thing can also be achieved if we substitute the code under the ```*** Test Case ***`` area:

```robotframework
*** Variable ***
${value}                    20

*** Keywords ***
#convert  200 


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
    Log To Console          ${\n}This is the interger: ${value}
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
This is the interger: 65450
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

***

### Settings in the Keyword Table
* [Documentation](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#documentation)
* [Tags](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#tags)
* [Arguments](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#arguments)
* [Return](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#return)
* [Teardown](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#teardown)
* [Timeout](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Creating-Keyword#timeout)

***

Same with ``Test Cases``, user keywords have similar settings namely the following:

### [Documentation]

```robotframework
*** Keywords ***                   
Keyword Name             
    keyword          
``` 

### [Tags]

```robotframework
*** Keywords ***                   
Keyword Name             
    keyword          
``` 

### [Arguments]

```robotframework
*** Keywords ***                   
Keyword Name             
    keyword          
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