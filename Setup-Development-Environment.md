
Authors(s): [Kishore Narendran](http://www.github.com/kishore-narendran) (kishore.narendran09 AT gmail DOT com), [Shiladitya Sen](http://www.github.com/shiladityasen) (shiladitya.sen256 AT gmail DOT com)

Reviewer(s): [Shiladitya Sen](http://www.github.com/shiladityasen) (shiladitya.sen256 AT gmail DOT com)  

#Project requisites:  
1. Java SDK v1.8  
2. Maven v2.2+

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


## Linux
1. Download the IntelliJ IDE [here](https://www.jetbrains.com/idea/download/#section=linux). If you have signed up for the student licenses as mentioned earlier, then pick the [ultimate edition](https://www.jetbrains.com/idea/download/download-thanks.html?platform=linux), if not pick the [community edition](https://www.jetbrains.com/idea/download/download-thanks.html?platform=linux&code=IIC).  
Depending on which option is chosen, the file downloaded will be `ideaIU-2016.1.1.tar.gz` or `ideaIC-2016.1.1.tar.gz` respectively. The rest of the steps will assume the ultimate edition has been downloaded, but the same steps will hold valid for the community edition by replacing the "U" by "C" in the name of the downloaded file.  
2. From the Terminal, perform the following steps:  
`cd ~/Downloads`  
`tar xzvf ideaIU-2016.1.1.tar.gz`  
`rm ideaIU-2016.1.1.tar.gz`  
`sudo mv idea-IU-145.597.3 /usr/bin`  
`cd /usr/bin/idea-IU-145.597.3/bin`  
`./idea.sh`  
3. This will launch a GUI which will complete the installation by choosing the appropriate options as required by you.  
![IntelliJ GUI Linux](https://docs.google.com/drawings/d/1MPQ_EtMuAuPXhvmWu6kZ4sE4bYAmnJhTIlhJYcdC3Qo/pub?w=616&h=204)  

4. If you have installed the ultimate edition for IntelliJ, you will have to register using your JetBrains account credentials - the `.edu` email id and password.  
![IntelliJ-U Registration Linux](https://docs.google.com/drawings/d/1buTwuh7U61sBE2tzC705-A7K0zaNY7lUMXbkNQgyTj4/pub?w=494&h=420)  

5. During installation, it is recommended to opt for a Desktop Entry. This will allow you to launch IntelliJ from the dashboard.  
![IntelliJ Desktop Linux](https://docs.google.com/drawings/d/1Ied6kJtVP0Ga44l4LqYAjUMNFl07D9AjhYDg2gaprJA/pub?w=706&h=190)  

6. It is also recommended to opt for the creation of a Launcher Script. This will allow you to launch IntelliJ from the command line using the command `idea`, provided the path specified by you to place the script is included in `$PATH` variable of your shell.  
![IntelliJ Launcher Script Linux](https://docs.google.com/drawings/d/1NKcy6SKm-wc5OyPtBbbK-8TVotSC7P8f9H47_Z6h4Pw/pub?w=710&h=212)  
 
7. If none of the options 5 or 6 are taken, the alternative would be to open the shell configuration file, which might be `~/.bashrc` or `~/.zshrc` or something else depending on your shell and including the following lines into the file:  
`#setting up IDEA_HOME`  
`IDEA_HOME=/usr/bin/idea-IU-145.597.3`  
`export PATH=$PATH:$IDEA_HOME/bin`  
Save the file, exit the editor and restart the terminal. IntelliJ should be launched upon executing the command `./idea.sh`  

# Installing Maven
NOTE - Maven comes preinstalled with IDEs like IntelliJ and Eclipse. You do not need to install and setup Maven if you are using either IDE.

## Mac OSX
1. Download the latest version of Maven [here](https://maven.apache.org/download.cgi). Pick the Binary tar.gz option. 
2. Open your terminal and execute these commands in sequence. (3.3.9 is the latest version of Maven).  
`mkdir ~/mylibs`  
`cd ~/Downloads`  
`tar xzvf apache-maven-3.3.9-bin.tar.gz`  
`rm apache-maven-3.3.9-bin.tar.gz`  
`mv apache-maven-3.3.9 ~/mylibs`  
4. Add the following line to your `.bash_profile` file in `~/'  
`export PATH=~/mylibs/apache-maven-3.3.9/bin:$PATH`  

NOTE - Ensure that the `~/mylibs` directory is never removed. 

##Setting up Maven Project in Eclipse
If anyone is using Eclipse, I suggest you to use the latest version of eclipse with inbuilt maven and git plugins. This way we need not run maven build everytime we make changes to pom.xml. Also git plugin for eclipse is very useful to see the changes about to be committed. Git GUI is also there for this purpose, but it is very convenient to do it in the environment where you are developing.
1. Clone the git repository into your file system.

2. Import the repository into eclipse.
3. Go to file->import in eclipse. It opens a eclipse import window.
4. Select Maven -> Existing Maven Projects.
![Eclipse Maven Window](https://docs.google.com/drawings/d/11ayMD9vbKqxT698B4qzAA2vYfLbbHyLtjD9Q-q71aE0/pub?w=688&h=729)
5. In the next window give the path of the repository (textdb folder which has pom.xml) in the RootDirectory field.
![Eclipse Maven Window 2](https://docs.google.com/drawings/d/1LlkgHdGq1p2vVfZ85YBzGE_kmSZIi4TQ0ayv9cFOsYY/pub?w=728&h=719)
6. Click finish to import the projects.
7. If git plugin is already available in the eclipse, the project gets automatically connected to the repository.

##Organizing Data files in the project:
Here are some guidelines on where to put the data files.

1. All the data files should go into the directories present in `src/main/resources` or `src/test/resources`. Please create them if they are not already present. By default these folders are made into source folders when maven build happens. Please create the directories inside these source folders, so that the files are organized properly.
2. If the data files are used by the test classes, put them in `src/test/resources` folder. If the data files are used by the main classes, put them in `src/main/resources` folder. 
3. As an example if `DictionaryMatcher` is using a file `dictionary.txt`, that file should be put in `src/main/resources/dictionatyMatcher` folder. If `DictionaryMatcherTest` is reading some sample data from `dmTest.txt`, then that file should go to `src/test/resources/dictionaryMatcher` folder.

One more important thing is, maven doesn't preserve the structure of `src/main/resources` or `src/main/java` when it packages the files into jar or war. So it is important not to use the path "src/main/resources" while opening the files. The relative path should start from the classpath. We can use the methods `getResource()` or `getResourceAsStream()` present in `java.util.Class` for reading the files.
