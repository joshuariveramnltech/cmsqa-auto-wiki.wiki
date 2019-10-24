In this part, you will learn the basics of RobotFramework and how to use its commands which can be found in the [**Robot Framework Library**](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html).

### Step 1:

Open your chosen editor such as [Visual Studio Code](https://code.visualstudio.com) in order to create a ``.robot`` file.

### Step 2:

Create a folder called ``Forwiki`` and create a new file called ``wiki.robot`` inside the new folder

```bash
4wiki/
 └──forwiki/ 
     ├──forresource.robot           
     └──wiki.robot        
```

### Step 3:

In Robot Framework, there are four(4) sections namely: 
* [Settings/Setting](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#settings)
* [Variables/Variable](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#variable)
* [Keywords/Keyword](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#keywords)
* [Test Case/Test Cases](https://github.com/joshuariveramnltech/cmsqa-auto-wiki/wiki/Print-To-Console#test-case)

#### Settings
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

Resource         .../forresource.robot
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

In this part, you may create a method with a specific function by combining a set of keywords that accomplishes a goal or purpose. The name of the keywords may be called in the Test Case area or by other keywords.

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

### Step 1:

Right click the folder and choose ``Open in Terminal``

![Imgur](https://i.imgur.com/CFUV6h8.png)

In the terminal, type ``robot -d results wiki.robot``. ``-d results`` creates a new folder called ``results`` that contains the following files: ``log.html``, ``output.xml``, and ``report.html``. Furthermore, screenshots taken during runtime will be stored in this folder as well. 

![Imgur](https://i.imgur.com/BaYZdSv.png)

Running the command will produce the following output:

![Imgur](https://i.imgur.com/gaxKhZF.png)

Another test of the output:

![Imgur](https://i.imgur.com/C0N35ox.png)

Another way of running it(using Ubuntu) can be done by following the steps below:

### Step 1:
Open to the root folder of where your files are:

![Imgur](https://i.imgur.com/qIJV7KD.png)

### Step 2:

Different from where the terminal was opened in Visual Studio Code, the folder where the terminal was opened here is the root folder: ``4wiki``. 

![Imgur](https://i.imgur.com/qIJV7KD.png)

### Step 3:

Once the terminal is open, type the ``robot -d results Forwiki/wiki.robot`` in it. The change in this command compared to the other command you used in Visual Studio Code is the addition of the folder: ``Forwiki`` in the path to get to ``wiki.robot``. 

![Imgur](https://i.imgur.com/fYaAQ6y.png)

The same output as the one shown in Visual Studio Code will appear:

![Imgur](https://i.imgur.com/u1OaUOk.png)




