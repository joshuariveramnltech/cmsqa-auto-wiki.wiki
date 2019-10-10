To install ``Ruby``, paste the command below to the terminal and press enter:
```
  $ sudo apt-get install build-essential curl git m4 ruby texinfo libbz2-dev libcurl4-openssl-dev libexpat-dev libncurses-dev zlib1g-dev
```
In order to set a path for brew, type the command below at the terminal:
```
  $ Gedit .bashrc 
```
A ``.bashrc`` file will open and paste the commands below at the bottom part of the file:

```
  $ export PATH="$HOME/.linuxbrew/bin:$PATH"
  $ export MANPATH="$HOME/.linuxbrew/share/man:$MANPATH"
  $ export INFOPATH="$HOME/.linuxbrew/share/info:$INFOPATH"
```

Now install the node and npm by putting the commands below:
```
  $ brew update
  $ brew install node
  $ brew link node
```

Now update ``RubyGems`` and ``Bundler`` by using these commands:
```
  $ gem update --system
  $ gem install --no-document bundler
  $ gem update
  $ gem cleanup
```