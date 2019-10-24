A basic ``For Loop`` in the Robot Framework can be implemented using the basic format:

```robotframework
FOR    ${variable}    IN    ${value1}    ${value2}
    Keyword
END
```

Some actual working loops can be seen below:

1. Logs the word, 'Hi', in the console four times.

```robotframework
  FOR    ${var}    IN RANGE  1     5
    Log To Console    Hi
  END
```

**Output**
```robotframework
==============================================================================
Wiki                                                                          
==============================================================================
Testing                                                               Hi
Hi
Hi
Hi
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

