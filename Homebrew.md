Instead of using ``sudo apt get update``, ``Homebrew`` can be used as a substitute. First, ``uninstall the node and npm``:
```
  $ sudo apt-get remove node js
```
To install [Homebrew](https://github.com/Linuxbrew/brew), paste this at the terminal:
```
  $ sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"
```

![Imgur](https://i.imgur.com/Cs69XeN.png)

Press ENTER to continue the download and installation of Homebrew. Then, follow the instructions after it mainly the following:

Install the Linuxbrew dependencies:
```
  $ sudo apt-get install build-essential
```

Configure ``Linuxbrew`` in your ``~/.profile`` by running:
```
  $ echo 'eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)' >>~/.profile
```
Then add it to your ``PATH``:
```
  $ eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
```

Finally, install ``GCC`` (``GNU Compiler Collection``) designed to support multiple programming languages and has been adopted as a standard compiler for Unix, Linux, and other OS of the BSD family:
```
  $ brew install gcc
```
Now, install this package that contains essential tools for building most other packages from sources and may be needed in the future as part of another install:
```
  $ sudo apt-get install build-essential curl file git
```
Then for the installation of node and npm:
```
  $ brew install node
```