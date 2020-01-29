
Authors(s): [Kishore Narendran](http://www.github.com/kishore-narendran) (kishore.narendran09 AT gmail DOT com), [Shiladitya Sen](http://www.github.com/shiladityasen) (shiladitya.sen256 AT gmail DOT com), [Zuozhi Wang](https://github.com/zuozhiw)

Reviewer(s): [Shiladitya Sen](http://www.github.com/shiladityasen) (shiladitya.sen256 AT gmail DOT com)  

# Install packages
## Install Java
Texera requires Java 1.8. If you are not familiar with Java or you are not sure which Java version you have on your machine, please follow this [Java 8 Installation Guide](https://www3.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html) to install the latest version of Java.

## Install an IDE
An IDE is necessary for Java development. You can choose to [install Eclipse](https://www.eclipse.org/downloads/eclipse-packages/?show_instructions=TRUE) or [install IntelliJ](https://www.jetbrains.com/help/idea/2017.1/installing-and-launching.html), both are good choices. Be sure to install the latest version.

## Installing Maven
Maven is used to build the project. IDEs like Eclipse and IntelliJ already contain maven, but you still need to install it because you will need to use maven in command line.  

Here's [Installation Guide for Windows](https://www.mkyong.com/maven/how-to-install-maven-in-windows/).  
If you are using mac, you can [install Homebrew](https://brew.sh/) first, and then install maven simply using `brew install maven`.  
If you are using Ubuntu, you can do `apt-get install maven`.

## Install Git
We use Git and Github as our version control tool. Install Git to your machine. Again if you are using Mac, you can use Homebrew and do `brew install git`.  

If you are not familiar with Git and Github, you can look at [this guide](http://product.hubspot.com/blog/git-and-github-tutorial-for-beginners) to learn them.  

We primarily use Git in command line. Optionally, there are also desktop applications for Git such as [Github Desktop](https://desktop.github.com/) or [SourceTree](https://www.sourcetreeapp.com/).

## Install Node.js and npm
To use the new GUI written in Angular, you need to install Node.js and npm. Install the latest stable version of NodeJS (Node 12 LTS as of 01/2020).
https://nodejs.org/en/
https://docs.npmjs.com/getting-started/installing-node

## Install Angular CLI
After you install NodeJS and npm, you need to install Angular CLI to build and run the new GUI. Install the latest version.
https://cli.angular.io/

# Setup Texera

## Clone Texera using Git
1. In command line, go to a directory where you want to put Texera into. 
2. Clone Texera's code from GitHub using 

`git clone https://github.com/Texera/texera.git`


## Setup Frontend Development Environment: Use VSCode
We use VSCode for GUI Development. Install VSCode, then open the `new-gui` folder under `core` in it. VSCode will prompt you that the workspace recommends installing some plugins, following the prompt to install those plugins. 


## Setup Backend Development: Import Maven Project in Eclipse
After cloning Texera from github, you can import it as an Eclipse project.

1. Go to **file->import** in eclipse (be sure to choose import, NOT new project)
2. Select **Maven -> Existing Maven Projects** (be sure to choose this, NOT java project, NOT git project).
![Eclipse Maven Window](https://docs.google.com/drawings/d/11ayMD9vbKqxT698B4qzAA2vYfLbbHyLtjD9Q-q71aE0/pub?w=688&h=729)
3. In the next window choose the path of the repository (texera folder you just cloned) in the RootDirectory field.
![Eclipse Maven Window 2](https://docs.google.com/drawings/d/1LlkgHdGq1p2vVfZ85YBzGE_kmSZIi4TQ0ayv9cFOsYY/pub?w=728&h=719)
4. Click finish to import the projects.
5. Wait for Maven to download all the dependencies and build the project. It may take a long time for the first time.

