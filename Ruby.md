## Introduction:  
**Ruby** is a simple and powerful object-oriented programming language, created by Yukihiro Matsumoto (who goes by the handle “Matz” in [this](https://www.ruby-lang.org/en/documentation/faq/1/) document and on the mailing lists). Like Perl, Ruby is good at text processing. Like Smalltalk, everything in Ruby is an object, and Ruby has blocks, iterators, meta-classes and other good stuff. You can use Ruby to write servers, experiment with prototypes, and for everyday programming tasks. As a fully-integrated object-oriented language, Ruby scales well.

The best way to install npm on Linux is to use brew (the Mac OS package manager for Linux). Do not install nodejs via apt-get, which will need sudo rights and appium will not work if node is installed as sudo user.

***

## Installation:

### Step 1:

To install the required dependencies,  paste the command below to the terminal and press enter:
```
  $ sudo apt-get install build-essential curl git python-setuptools ruby
```

### Step 2:

To install linuxbrew with ruby, paste the command below to the terminal:

```
$ ruby -e “$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install)"
```

### Step 3:

In order to set a path for brew, type the command below at the terminal:
```
  $ Gedit .bashrc 
```

### Step 4:

A ``.bashrc`` file will open and paste the commands below at the bottom part of the file:

```
  $ export PATH="$HOME/.linuxbrew/bin:$PATH"
  $ export MANPATH="$HOME/.linuxbrew/share/man:$MANPATH"
  $ export INFOPATH="$HOME/.linuxbrew/share/info:$INFOPATH"
```

### Step 5:

Now install the node and npm by putting the commands below:
```
  $ brew update
  $ brew install node
  $ brew link node
```

### Step 6:

Now update ``RubyGems`` and ``Bundler`` by using these commands:
```
  $ gem update --system
```
If told you do not have enough permission, type: ``sudo gem update --system``

![Imgur](https://i.imgur.com/WAQOdm8.png)

![Imgur](https://i.imgur.com/uSb76XE.png)


### Step 7:

```
  $ gem install --no-document bundler
```
If the following shows up, do ``sudo gem install --no-document bundler``

![Imgur](https://i.imgur.com/Bp6ztKJ.png)

If successful, this should be the result:

![Imgur](https://i.imgur.com/bJNTh1j.png)

### Step 8:

```
  $ gem update
```
If the following shows up, do ``sudo gem update``:

![Imgur](https://i.imgur.com/Xafe1p5.png)

If successful, this should be the result:

![Imgur](https://i.imgur.com/uwMtAEz.png)

![Imgur](https://i.imgur.com/dsiAXRt.png)

### Step 9:

```
  $ gem cleanup
```
If shown you have no permission, do ``sudo gem cleanup``:

![Imgur](https://i.imgur.com/nMRgheO.png)

