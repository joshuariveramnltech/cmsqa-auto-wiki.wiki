### Prerequisites:
* A Code editor
> Preferred: Visual Studio Code. 
* Python 3
* Robotframework

---
## For Loop
* [FOR-IN](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Using-For-Loop#for-in)
* [FOR-IN-RANGE](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Using-For-Loop#for-in-range)
* [FOR-IN-ENUMERATE](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Using-For-Loop#for-in)
* [FOR-IN-ZIP](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Using-For-Loop#for-in-zip)
* [NESTED LOOP](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Using-For-Loop#nested-loop)

A basic ``For Loop`` in the Robot Framework can be implemented using the format:

```robotframework
FOR    ${variable}    IN    ${value1}    ${value2}
    Keyword
END
```

Some actual working loops can be seen below:

### FOR-IN
1. ``FOR-IN`` is the first example that lets you go through the contents of the given variables or contents of a list.

```robotframework
*** Keywords ***
Show log
  FOR    ${var}    IN   cat     dog
    Log To Console    ${var}
  END


*** Test Case ***
Testing
    Show log
```

```bash
Wiki                                                                          
==============================================================================
Testing                                                               cat
dog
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

2. Displaying the contents of a list ``@{variable}``

```robotframework
*** Variable ***
@{list1}         This
...              is
...              a
...              Test
...              Run


*** Keywords ***
Show log
  FOR    ${var}    IN     @{list1}
    Log To Console    ${var}
  END



*** Test Case ***
Testing
    Show log
```

```bash
==============================================================================
Loop                                                                          
==============================================================================
Testing                                                               This
is
a
Test
Run
Testing                                                               | PASS |
------------------------------------------------------------------------------
Loop                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

### FOR-IN-RANGE
3. ``FOR-IN-RANGE``, the code runs according to the range given.

```robotframework
  FOR    ${var}    IN RANGE  1     5
    Log To Console    Hello World
  END
```

**Output**
```bash
==============================================================================
Wiki                                                                          
==============================================================================
Testing                                                               Hello World
Hello World
Hello World
Hello World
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
4.  You can leave the maximum limit as blank if you are unsure how many loops it will take to finish the task at hand.

```robotframework
*** Keywords ***
InRange
    FOR     ${x}        IN RANGE        1       
        Log To Console      ${x}
    END

*** Test Case ***
Testing
  InRange
```

```bash
==============================================================================
Conloop                                                                       
==============================================================================
Testing                                                               0
Testing                                                               | PASS |
------------------------------------------------------------------------------
Conloop                                                               | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```

### FOR-IN-ENUMERATE

5. Using ``IN ENUMERATE`` inside a loop:

```robotframework

*** Keywords ***
Show log
  FOR    ${var}   ${upp}  ${low}   IN ENUMERATE
  ...   FOO     foo 
  ...   BAR     bar
  ...   BAZ     baz
    Log To Console    ${\n}"${upp}"'s lowercase version is "${low}"
  END


*** Test Case ***
Testing
    Show log
```

```bash
==============================================================================
Loop                                                                          
==============================================================================
Testing
"FOO"'s lowercase version is "foo"

"BAR"'s lowercase version is "bar"

"BAZ"'s lowercase version is "baz"
Testing                                                               | PASS |
------------------------------------------------------------------------------
Loop                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

**Note:** ``${\n}`` denotes a new line in your output.



### FOR-IN-ZIP

6. ``FOR-IN-ZIP`` allows you to go through several lists without manually having to code to go through each one individually.

```robotframework
*** Settings ***

*** Variable ***
@{NUM}         ${1}    ${2}   ${3}
@{LETTER}      a       b      c

*** Keywords ***
For-in-Zip
    FOR     ${num}      ${letter}       IN ZIP      ${NUM}      ${LETTER}
        Log To Console                  ${\n}The letter is ${letter} and the number is ${num}.
    END


*** Test Case ***
Testing
  For-in-Zip
```

**OUTPUT**

```bash
robot -d results Forwiki/Conloop.robot
==============================================================================
Conloop                                                                       
==============================================================================
Testing                                                               
The letter is a and the number is 1.

The letter is b and the number is 2.

The letter is c and the number is 3.
Testing                                                               | PASS |
------------------------------------------------------------------------------
Conloop                                                               | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/results/report.html
```
### NESTED LOOP

7. Nested Loops:

Robot Framework does not support nested loops so a workaround implementation to achieve the same approach can be seen below:

```robotframework
*** Keywords ***
Show log
  FOR    ${var}    IN RANGE  1     5
    Eval    ${var}
  END

Eval
  [Arguments]        ${varr}
  FOR    ${x}    IN RANGE  1     
    Log To Console    ${\n} The passed number is: ${varr}
  END

*** Test Case ***
Testing
    Show log
```

```bash
==============================================================================
Loop                                                                          
==============================================================================
Testing                                                               
 The passed number is: 1

 The passed number is: 2

 The passed number is: 3

 The passed number is: 4
Testing                                                               | PASS |
------------------------------------------------------------------------------
Loop                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

**Note:** The ``[Argument]`` denotes a variable that can be passed to another keyword. In the example above, the keyword ``Eval`` has the code ``[Argument]    ${varr}`` which allows ``Show Log`` to throw a value to ``Eval`` for Eval to use within its loop.  


***

### TRY:

1. Log to console the contents of a list called @{letters} that contains a to e.

**Output expected:**
```bash
==============================================================================
Loop                                                                          
==============================================================================
Testing                                                               
 a

 b

 c

 d

 e
Testing                                                               | PASS |
------------------------------------------------------------------------------
Loop                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

2. Log to console the contents of a list called @{letters} that contains a to e, but this time in a matrix format:

**Output expected:**
```bash
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
cmsojtqa01@spiral:~/Desktop/4wiki/Forwiki$ robot -d results loop.robot
==============================================================================
Loop                                                                          
==============================================================================
Testing                                                               
['a', 'b', 'c', 'd', 'e']

['a', 'b', 'c', 'd', 'e']

['a', 'b', 'c', 'd', 'e']

['a', 'b', 'c', 'd', 'e']

['a', 'b', 'c', 'd', 'e']
Testing                                                               | PASS |
------------------------------------------------------------------------------
Loop                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

3. Using a nested loop, display: the number of iterations, and the sum by adding the iteration and another value where one is added to the current iteration.

**Output expected:**

```bash
==============================================================================
Wiki                                                                          
==============================================================================
Testing                                                               
 1: 3

 2: 5

 3: 7

 4: 9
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

4. Using a nested loop, display the whole list twice.

**Output Expected:**

```bash
==============================================================================
Loop                                                                          
==============================================================================
Testing                                                               
 Display

 this

 output.
- - - - - -

 Display

 this

 output.
- - - - - -
Testing                                                               | PASS |
------------------------------------------------------------------------------
Loop                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```

5. Using three loops: one for the main loop, one for the english, and then one for the mirrored, display an output of the words ``ONE, TWO, THREE`` (should be in uppercase in your code) with their mirrored version (can be hardcoded).

Both mirrored and original version should be displayed in lowercase, no hardcoded output.

***Output Expected:***

```bash
==============================================================================
Loop                                                                          
==============================================================================
Testing                                                               
 Eng: one

 Opposite: eno

 Eng: two

 Opposite: owt

 Eng: three

 Opposite: eerht
Testing                                                               | PASS |
------------------------------------------------------------------------------
Loop                                                                  | PASS |
1 critical test, 1 passed, 0 failed
1 test total, 1 passed, 0 failed
==============================================================================
Output:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/output.xml
Log:     /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/log.html
Report:  /home/cmsojtqa01/Desktop/4wiki/Forwiki/results/report.html
```
 