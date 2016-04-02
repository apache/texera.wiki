
Authors(s): [Kishore Narendran](http://www.github.com/kishore-narendran) (kishore.narendran09 AT gmail DOT com), [Shiladitya Sen](http://www.github.com/shiladityasen) (shiladitya.sen256 AT gmail DOT com)

Reviewer(s): [Shiladitya Sen](http://www.github.com/shiladityasen) (shiladitya.sen256 AT gmail DOT com)

# Installing Java
## Mac OSX

1. Download JDK from the [Java SE Development Kit Downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) for Mac OSX. You will obtain a `jdk-8u77-macosx-x64.dmg` file. 
2. Double click the `.dmg` file to launch it. A Finder window appears containing an icon of an open box and the name of the `.pkg` file.
3. Double click the package icon to launch the Install app. Proceed to complete the installation by following the on screen instructions. 
4. Verify the Java installation by typing `java -version` in your terminal.

## Linux  

1. Download JDK from [Java SE Development Kit Downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) for Linux by choosing the option for `Linux x64` with the `.tar.gz` file.  
You will obtain a `jdk-8u77-linux-x64.tar.gz` file.  
![Linux Oracle JDK download](https://docs.google.com/drawings/d/18UvpR2Y6fRqpqChfEpC4lyiMd4FfVhBj1n-UbiJvD9A/pub?w=533&h=205)  
[Diagram Source](https://docs.google.com/drawings/d/18UvpR2Y6fRqpqChfEpC4lyiMd4FfVhBj1n-UbiJvD9A/pub?w=266&h=103)  
2. Open your terminal and perform the following commands:  
`cd ~/Downloads`  
`sudo mv jdk-8u77-linux-x64.tar.gz /usr/bin`  
`cd /usr/bin`  
`sudo tar -xvzf jdk-8u77-linux-x64.tar.gz`  
`sudo rm jdk-8u77-linux-x64.tar.gz`  
3. Depending on the shell you are using, you will have a configuration file in your home directory. For example, if you are using `bash`, it will be `~/.bashrc`; for `zsh`, it will be `~/.zshrc`. The following steps will assume you are using bash, but if you are not, the same steps would hold for any other shell by replacing `.bashrc` by your shell's configuration file name, such as `.zshrc`  
From the terminal, open the shell configuration file by doing
`sudo vi ~/.bashrc` or `sudo nano ~/.bashrc`  
4. Inside the configuration file, add the following lines:  
`#setting up JAVA_HOME`  
`JAVA_HOME=/usr/bin/jdk1.8.0_77`  
`export $PATH=$PATH:$JAVA_HOME/bin`  
5. Save the document, exit the editor and restart the terminal.  
6. Ensure correct installation of JDK by running the command `java -version`

# Installing IntelliJ
[IntelliJ IDEA](https://www.jetbrains.com/idea/) and all other JetBrains IDEs are free to use for students. You can sign up for the student account/licenses by following the instructions [here](https://www.jetbrains.com/student/). Please ensure to sign up using a `.edu` email ID.  
[NOTE: IntelliJ comes with its own native Java setup. The Java compiler and JVM used while compiling or running a program from IntelliJ might be different from the setup used from a different environment, say the terminal shell]

## Mac OSX
1. Download the IntelliJ IDE [here](https://www.jetbrains.com/idea/download/). If you have signed up for the student licenses as mentioned earlier, then pick the [ultimate edition](https://www.jetbrains.com/idea/download/download-thanks.html?platform=mac), if not pick the [community edition](https://www.jetbrains.com/idea/download/download-thanks.html?platform=mac&code=IIC).

2. Open the `ideaIU-2016.1.dmg` or the `ideaIC-2016.1.dmg` depending on which option you downloaded in step 1. Mount the `.dmg` file by double clicking on it.
![Download dmg file](https://docs.google.com/drawings/d/1hB2dB6Tp-xkGc9B-b0rAt54fc0idyI_N--lpLGwhgxU/pub?w=314&h=147)  
[Diagram Source](https://docs.google.com/drawings/d/1xzotuF3SKjsNTZtOQ5B7PedmwPzffoBw5592q7Fr3RY/edit)

3. Drag and drop IntelliJ into the Applications folder of your Mac.
![Drag and drop into Applications](https://docs.google.com/drawings/d/1xzotuF3SKjsNTZtOQ5B7PedmwPzffoBw5592q7Fr3RY/pub?w=253&h=361)  
[Diagram Source](https://docs.google.com/drawings/d/1xzotuF3SKjsNTZtOQ5B7PedmwPzffoBw5592q7Fr3RY/edit)

4. Open IntelliJ from Launcher or Spotlight Search. You might have to give a one-time permission to allow your Mac to open the software.

5. If you have installed the ultimate edition for IntelliJ, you will have to register using your JetBrains account credentials - the `.edu` email id and password.
![Register](https://docs.google.com/drawings/d/1zOuBH0gAhP-Z3HG59-pzTb96GpwYTlzaVlMNqsMTK30/pub?w=450&h=310)  
[Diagram Source](https://docs.google.com/drawings/d/1zOuBH0gAhP-Z3HG59-pzTb96GpwYTlzaVlMNqsMTK30/edit)

6. IntelliJ is now ready to use on your Mac.