## Introduction:  
**Homebrew** is a free and open-source software package management system that simplifies the installation of software on Apple's macOS operating system and [Linux](https://en.wikipedia.org/wiki/Linux). The name is intended to suggest the idea of building software on the Mac depending on the user's taste. Originally written by Max Howell, the package manager has gained popularity in the Ruby on Rails community and earned praise for its extensibility. Homebrew has been recommended for its ease of use as well as its integration into the command line. Homebrew is a non-profit project member of the Software [Freedom Conservancy](https://en.wikipedia.org/wiki/Software_Freedom_Conservancy), and is run entirely by unpaid volunteers.

Homebrew is written in the [Ruby programming language](https://en.wikipedia.org/wiki/Ruby_(programming_language)) and it installs the stuff you need that Apple (or your Linux system) didn’t. Homebrew installs packages to their own directory and then symlinks their files into ``/usr/local``. For more information, check the [Homebrew Documentation here](https://docs.brew.sh/Homebrew-on-Linux).

***

## Installation:

### Step 1:

Instead of using ``sudo apt get update``, ``Homebrew`` can be used as a substitute. First, ``uninstall the node and npm``:
```
  $ sudo apt-get remove node js
```

### Step 2:

To install [Homebrew](https://github.com/Linuxbrew/brew), paste this at the terminal:
```
  $ sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"
```

![Imgur](https://i.imgur.com/Cs69XeN.png)

### Step 3:

Press ENTER to continue the download and installation of Homebrew. Then, follow the instructions after it mainly the following:

Install the Linuxbrew dependencies:
```
  $ sudo apt-get install build-essential
```

### Step 4:

Configure ``Linuxbrew`` in your ``~/.profile`` by running:
```
  $ echo 'eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)' >>~/.profile
```

### Step 5:

Add it to your ``PATH``:
```
  $ eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
```

### Step 6:
Finally, install ``GCC`` (``GNU Compiler Collection``) designed to support multiple programming languages and has been adopted as a standard compiler for Unix, Linux, and other OS of the BSD family:
```
  $ brew install gcc
```

### Step 7:

Now, install this package that contains essential tools for building most other packages from sources and may be needed in the future as part of another install:
```
  $ sudo apt-get install build-essential curl file git
```

### Step 8:

Then for the installation of node and npm:
```
  $ brew install node
```