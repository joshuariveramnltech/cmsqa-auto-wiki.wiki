### Introduction:  
There are various ways of Generating a Keyword Documentation for your Robot Framework Library.  
This guide will only focus on **robotlibcore**, a wrapper for the builtin robot framework module for generating keyword documentations **Libdoc**.  

### Prerequisites:
* [Python 3.6+](https://www.python.org/downloads/)
* [robotframework](https://pypi.org/project/robotframework/)
* [robotlibcore](https://pypi.org/project/robotlibcore-temp/)

### Guide
Let's say for example we have a library with this structure
```bash
sample-library/
  ├────src/
  │     └───MyLibrary/
  |          ├────keywords/
  |          |     ├────__init__.py
  |          |     ├────keywords.py
  │          └────__init__.py
  └────setup.py         
```

The contents of `sample-library/src/MyLibrary/__init__.py`
```python

from MyLibrary.keywords import libraryOne, libraryTwo

from robotlibcore import HybridCore, keyword

class MyLibrary(HybridCore):
    """ Main Documentation """

    def __init__(self):
    """ Import Parameters """
        libraries = [
                 libraryOne(),
                 libraryTwo(),       
        ]
        HybridCore.__init__(self, libraries)
    
    @keyword
    def sample_keyword_from_main_class():
        pass

```
The contents of `sample-library/src/MyLibrary/keywords/__init__.py`
```python
from .keywords import libraryOne, libraryTwo
```

The contents of `sample-library/src/MyLibrary/keywords/keywords.py.`
```python
from robotlibcore import keyword


class libraryOne(object):
    
    @keyword
    def library_one_keyword(self):
        """
        Sample Keyword Documentation
        """
        pass

    @keyword('Override Keyword Name')
    def this_name_is_not_used(self):
        """
        The @keyword decorator overrides the name of this method.
        """
        pass 

class libraryTwo(object):
    
    @keyword(tags=['tag', 'another'])
    def keyword_with_tag(self):
        """
        This keyword has a tag implemented.
        """
```

Given this Library is installed on your machine. You can now generate your keyword documentation by running:
```bash
python -m robot.libdoc MyLibrary documentation.html
```
Assuming the name of your Module/Library is `MyLibrary` and your desired output documentation is `documentation.html`.

