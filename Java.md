Install java by using the command below:

``$ sudo apt-get install openjdk-7-jdk``

Since appium requires the JAVA_HOME variable and Java in your path, you need to edit the .bashrc file:

$ vim .bashrc
     export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64"
     export PATH="$PATH:$JAVA_HOME"
$ source .bashrc

In order to check the current version of java you have, copy the commands below and you should get the current version you have as an ouput along with the OpenJDK Runtime Environment and the OpenJDK 64-Bit Server VM:

$ java -version
