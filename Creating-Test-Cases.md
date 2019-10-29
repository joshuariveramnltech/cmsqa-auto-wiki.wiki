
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