## 0. Dev Env Setup
Please follow [this guide](https://github.com/Texera/texera/wiki/Getting-Started) to install the required packages and obtain the codebase.

## 1. Setup Backend Development.

### Importing the Amber proejct into IntelliJ
Before you import the project, you need to have "Scala", "SBT Executor" and "Scalafmt" plugins installed in Intellij.

1. In Intellij, open `File -> New -> Project From Existing Source`, then choose the `amber` folder inside `core`. 
2. In the next window, select `Import Project from external model`, then select `sbt`. 
3. In the next window, make sure `Project JDK` is set. Click OK. 
4. IntelliJ should import and build this Scala project. 
5. When IntelliJ prompts "Scalafmt configuration detected in this project" in the bottom right corner, select "Use scalafmt formatted". Note: you PR needs to pass the format lint check; to check format, under `core/amber` run command `sbt scalafmtCheckAll`; to fix format, run `sbt scalafmtAll`.


### Run the backend engine in IntelliJ
The easiest way to run the webserver is in IntelliJ. Amber is a distributed engine. We need to run the controller process, and at least one worker process.


To run the controller process, go to `src/main/scala/web/TexeraWebApplication.scala`, then run the main function.
Wait for the process to start up. If you can find the following messages, then the controller process is successfully started. 
- `[main] [akka.remote.Remoting] Remoting now listens on addresses:`
- `org.eclipse.jetty.server.Server: Started`

To run the controller process, go to `src/main/scala/web/TexeraRunWorker.scala`, then run the main function. Wait for it to connect to the same cluster. If you see the following prompt, then it means you have successfully started the Texera server based on the Amber engine.

```
---------Now we have 1 node in the cluster---------
``` 

### Run the backend engine in the command line
If you want to run the backend engine in the command line instead of running it in IntelliJ, then you can run `scripts/server.sh`, and then `scripts/worker.sh` in a separate tab.

## 2. Developing Frontend

This is for developers that work on the frontend part of the project.  This step is NOT needed if you develop the backend only.


### Install Angular CLI
You need to install Angular CLI to build and run the new GUI. 
```
npm install -g @angular/cli
npm install
```
Ignore those warnings.

### Start the frontend development server
Navigate to the `core/new-gui` directory and start the frontend development server:
```
ng serve
```
Wait for some time and the server will get started. Open a browser and access `http://localhost:4200`. You should see the Texera UI with a canvas.


### Develop Frontend using VS Code

We use VS Code for GUI Development. 

Follow the instructions at https://code.visualstudio.com/download to install VS Code. 

In VS Code, open the `new-gui` folder. VS Code will recommend some plugins to install. Follow the prompt to install those plugins. 

Use VS Code to make changes to the frontend.  Every time you save the changes, the browser will automatically refresh to show the latest front end.  This auto-refresh is done by the process started by `ng serve`.


Difference between `ng serve` and `npm run build`
`ng serve` is the command for developers. Whenever the frontend code changes, it will automatically refresh the pages so that you can see the changes you just made.
`npm run build` is the command for users. It will optimize the frontend code so that it can run much faster. However, it won't refresh the pages when you change the code.
Thus, `ng serve` is recommended when you are developing the Texera frontend.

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




## 3. Setup Backend Development (Old Java Engine, Deprecated).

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

### Use IntelliJ or Eclipse to develop the backend.

Here are the instructions to import the backend project into Eclipse. Importing it into IntelliJ is very similar.
1. Go to **file->import** in eclipse (be sure to choose import, NOT new project)
2. Select **Maven -> Existing Maven Projects** (be sure to choose this, NOT java project, NOT git project).
![Eclipse Maven Window](https://docs.google.com/drawings/d/11ayMD9vbKqxT698B4qzAA2vYfLbbHyLtjD9Q-q71aE0/pub?w=688&h=729)
3. In the next window choose the path of the repository (texera folder you just cloned) in the RootDirectory field.
![Eclipse Maven Window 2](https://docs.google.com/drawings/d/1LlkgHdGq1p2vVfZ85YBzGE_kmSZIi4TQ0ayv9cFOsYY/pub?w=728&h=719)
4. Click finish to import the projects.
5. Wait for Maven to download all the dependencies and build the project. It may take a long time for the first time.


## 4. Related Links:
Texera Project: [https://github.com/Texera/texera](https://github.com/Texera/texera)

Texera Wiki: [https://github.com/Texera/texera/wiki](https://github.com/Texera/texera/wiki)