# Texera Documentation
[https://github.com/Texera/texera](https://github.com/Texera/texera)

June 2019

Texera is an open-source system that allows users to formulate a data-analysis job as a workflow using a Web-based graphical user interface (GUI). 

## 1. Install packages:
1. Install `Java JDK 8 (Java Development Kit)` for running the backend engine of Texera
2. Install `Maven` for building the project
* On Windows, follow this guide: [https://www.mkyong.com/maven/how-to-install-maven-in-windows/](https://www.mkyong.com/maven/how-to-install-maven-in-windows/)
* On Mac, install Homebrew, then execute `brew install maven` in the terminal.
* On Ubuntu, execute `apt-get install maven`.
3. Install `sbt` for building the project, check https://www.scala-sbt.org/1.x/docs/Setup.html
4. Install `Git`.
* On Windows, install the software from https://gitforwindows.org/
* On Mac and Linux, see https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
5. Install `Node.js` and `npm` (Install a LTS version instead of the latest. Currently it’s version 12.x)     
[https://nodejs.org/en/](https://nodejs.org/en/)

## 2. Install:
1. Open a command line and navigate to a directory where you want to install the Texera project.
On windows, `Git Bash` is available after installing git.
2. Clone the project from GitHub by executing 
```console
git clone https://github.com/Texera/texera.git
```

## 3. Start Texera:
1. Open a command line and navigate to the cloned repository. If you are on Windows, you need to use [Git Bash](https://gitforwindows.org/) as a Linux bash shell in order to run shell scripts.

2. Navigate to the `core` directory
```console
cd core
```
Then build the project. 
```console
./scripts/build.sh
```
This could take around 2 minutes to 6 minutes.

3. Start the Texera Web server. In the `core` directory:
```console
./scripts/server.sh
```
Wait until you see the message `org.eclipse.jetty.server.Server: Started`

4. Start the Texera worker process. Open a new terminal window. In the `core` directory:
```console
./scripts/worker.sh
```
Wait until you see the message `---------Now we have 1 nodes in the cluster---------`

5. Open a browser and access `http://localhost:8080`.

## 4. Use Texera:
Please follow the following video on how to use the system: 
[https://www.youtube.com/watch?v=LTyCfVSVRjs&feature=youtu.be](https://www.youtube.com/watch?v=LTyCfVSVRjs&feature=youtu.be)

### The following are the detailed instructions.
1. Click the “_Source_” tab on the left. Drag the “_Source:Scan_” operator to create a source for the workflow. On the right will be the properties that need to be filled for the selected operator. We can choose “_twitter_sample_” as the table name. ![Picture1](https://user-images.githubusercontent.com/29085090/60057477-7f373d00-9699-11e9-9c16-4365b94a2061.png)
The operator is red currently because it’s incomplete. As we finish its property and connect it with another operator, the red warning will be gone.

2. Drag other operators to filter the data coming from the source operator. Click the “_Search_” tab, then drag the “_Keyword Search_” operator. Connect the link from “_Source: Scan_” to “_Keyword Search_”. Put “_trump_” in the _query_ field, select “_text_” in the _attribute list_, select “_scan_” in _matching type_, and type in “trump result” in _span list name_. You can either leave the _lucene analyzer_ field empty, or type in “_standard_”.
There are many other operators that the user can use to filter out / analyze the data. Some popular ones are “_Projection_” operator to filter out the columns or “_Sentiment Analysis_” to compute the sentiment of the data.
![Picture1](https://user-images.githubusercontent.com/29085090/60057522-bc9bca80-9699-11e9-905b-66a7cb414531.png)

3. To complete the workflow, click “View Results” tab, drag the “_View Result_” operator, and connect it to the output of the last operator in the workflow. Then run the workflow by clicking **Run** on the top-right-hand corner in the browser. After the execution has been completed, your result will be available at the result panel on the bottom. ![Picture1](https://user-images.githubusercontent.com/29085090/60057562-e1903d80-9699-11e9-90db-2a9852a543da.png)
The user can also click on each of the rows inside the result panel to view the detail of the execution result. ![Picture1](https://user-images.githubusercontent.com/29085090/60057610-0edceb80-969a-11e9-848f-967cb909d25c.png)

4. If the user accidentally closes the browser, the system will automatically save the workflow and load it when the user visits the same site.


## 5. Developing Frontend.
This is for developers that work on the frontend part of the project. 
### Install Angular CLI
You need to install Angular CLI to build and run the new GUI. Install the latest version.
https://cli.angular.io/
### Start the frontend development server
Navigate to the `core/new-gui` directory and start the frontend development server:
```
ng serve
```
Wait for some time and the server will get started. Open a browser and access `http://localhost:4200`.
In order for the frontend to work properly, you also need to start the backend server, see the instructions in the next section.
### Develop Frontend using VS Code
We use VSCode for GUI Development. Install VSCode, then open the `new-gui` folder under `core` in it. VSCode will prompt you that the workspace recommends installing some plugins, following the prompt to install those plugins. 

Difference between `ng serve` and `npm run build`
`ng serve` is the command for developers. Whenever the frontend code changes, it will automatically refresh the pages so that you can see the changes you just made.
`npm run build` is the command for users. It will optimize the frontend code so that it can run much faster. However, it won't refresh the pages when you change the code.
Thus, `ng serve` is recommended when you are developing Texera frontend.

### Testing the frontend. 
Before merging your code to the master branch, you need to pass the previous unit tests first.
1. Open a command line and navigate to the repository.
2. Navigate to the `core/new-gui` directory
3. start the test
```
ng test
```
4. wait for some time and the test will get started.
You should also write some unit tests to cover your code. When others need to change your code, they will have to pass these unit tests so that you can keep your features safe.
The unit tests should be written inside `.spec.ts` file.


## 6. Setup Backend Development (Amber Engine).

### Importing the Amber proejct into IntelliJ
Before you import the project, you need to have "Scala", "SBT Executor" and "Scalafmt" plugins installed in Intellij.

1. In Intellij, open `File -> New -> Project From Existing Source`, then choose the `amber` folder inside `core`. 
2. In the next window, select `Import Project from external model`, then select `sbt`. 
3. In the next window, make sure `Project JDK` is set. Click OK. 
4. IntelliJ should import and build this Scala project. 
5. When IntelliJ prompts "Scalafmt configuration detected in this project" in the bottom right corner, select "Use scalafmt formatter".


### Run the backend engine in IntelliJ
The easiest way to run the web server is in IntelliJ. Amber is a distributed engine. We need to run the controller process, and at least one worker process.


To run the controller process, go to `src/main/scala/web/TexeraWebApplication.scala`, then run the main function.
Wait for the process to start up. If you can find the following messages, then the controller process is succesfully started. 
- `[main] [akka.remote.Remoting] Remoting now listens on addresses:`
- `org.eclipse.jetty.server.Server: Started`

Then, to run the worker process: 
1. add a new run configuration as shown below.
<img width="374" alt="Screen Shot 2020-08-21 at 1 22 12 AM" src="https://user-images.githubusercontent.com/12578068/90946009-d344cb00-e3dd-11ea-866f-67811aa3d01e.png">

![image](https://user-images.githubusercontent.com/12578068/94982841-dfe73380-04f2-11eb-9749-7ed7d9f5b660.png)

2. Fill in the configuration as the screenshot below. 

In the `program arguments` section, fill in `--main-node-addr your_local_ip_address`. Check the previous message `[main] [akka.remote.Remoting] Remoting now listens on addresses:`for your local IP address. For example, if the log message is `[akka.tcp://Amber@192.168.1.2:2552]`, your `program arguments` should be `--main-node-addr 192.168.1.2`.

<img width="1063" alt="Screen Shot 2020-08-21 at 1 22 40 AM" src="https://user-images.githubusercontent.com/12578068/90946061-37678f00-e3de-11ea-9fd1-f77c24e9551e.png">

In the new window, create a new configuration for the `App` class with program arguments `--main-node-addr your_local_ip_address`. 
To find out what's your local IP address, in Mac/Linux, use `ifconfig` in terminal, in Windows, use `ipconfig` in command prompt, and look for your LAN address. Note that `localhost` or `127.0.0.1` will not work. 

3. After complete the configuration, click OK. Then run the new `AppWorker` configuration to start the worker process. Wait for them to connect to the same cluster. If you see the the following prompt, then it means you have succesfully started the Texera server based on Amber engine.

```
---------Now we have 1 nodes in the cluster---------
``` 

### Run the backend engine in sbt
This is an alternative method to run the server without IntelliJ. You can also run the controller and worker process in command line using `sbt`. You should install `sbt` first https://www.scala-sbt.org/.

1. To run the controller process: inside `amber` folder, type in `sbt`, in the sbt console, type in `runMain  web.TexeraWebApplication`
2. To run the worker process: in a new terminal window, inside `amber` folder, type in `sbt`, in the sbt console, type in `runMain App --main-node-addr your_local_ip_address`. 


## 7. Setup Backend Development (Old Java Engine, Deprecated).

### Building and Running the backend server. 
1. Navigate to the `core` directory.
2. If you have changed the code in the backend, then you should rebuild the backend. You can skip this if you don't make changes to the frontend.
```
mvn clean install
```
3. To start the backend server, run:
```
java -jar web/target/web-0.1.0.jar server web/sample-config.yml
```

### Use IntelliJ or Eclipse to develop backend.

Here are the instructions to import the backend project into Eclipse. Importing it into IntelliJ is very similar.
1. Go to **file->import** in eclipse (be sure to choose import, NOT new project)
2. Select **Maven -> Existing Maven Projects** (be sure to choose this, NOT java project, NOT git project).
![Eclipse Maven Window](https://docs.google.com/drawings/d/11ayMD9vbKqxT698B4qzAA2vYfLbbHyLtjD9Q-q71aE0/pub?w=688&h=729)
3. In the next window choose the path of the repository (texera folder you just cloned) in the RootDirectory field.
![Eclipse Maven Window 2](https://docs.google.com/drawings/d/1LlkgHdGq1p2vVfZ85YBzGE_kmSZIi4TQ0ayv9cFOsYY/pub?w=728&h=719)
4. Click finish to import the projects.
5. Wait for Maven to download all the dependencies and build the project. It may take a long time for the first time.


## 7. Related Links:
Texera Project: [https://github.com/Texera/texera](https://github.com/Texera/texera)

Texera Wiki: [https://github.com/Texera/texera/wiki](https://github.com/Texera/texera/wiki)