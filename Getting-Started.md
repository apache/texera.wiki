# Texera Documentation
[https://github.com/Texera/texera](https://github.com/Texera/texera)

June 2019

Texera is an open-source system that allows users to formulate a data-analysis job as a workflow using a Web-based graphical user interface (GUI). 

## 1. Install packages:
1. Install `Java JDK 8 (Java Development Kit)` for running the backend engine of Texera and set JAVA_HOME in your path.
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

Note: (if `./scripts/worker.sh` gives permission denied error, just do `chmod 755 scripts/worker.sh` to grant execute permission to the file)

5. Open a browser and access `http://localhost:8080`.

## 4. Use Texera:
Following are detailed instructions to analyze data from a csv file using Texera system. We will be calculating the average sales per Item-type for Europe from the [Country Sales Data](https://github.com/Texera/texera/files/5610224/CountrySalesData.csv.txt). The sales data has been downloaded from [eforexcel.com](http://eforexcel.com/wp/downloads-18-sample-csv-files-data-sets-for-testing-sales/) and has 100 rows of data. 

 In particular we will be creating a workflow on Texera Web UI to - 1) reading data out of the file, 2) filtering relevant data using a keyword search, 3) doing the aggregation.

**1. Read Data** - Drag and drop the `CSV File Scan` operator from the `Source` operator type, onto the canvas. On the right hand side, the `Properties Editor Panel` for the `CSV File Scan` operator appears. Fill in the absolute file path of the downloaded `Sales Data` file on your system. The delimiter has been set to `,` by default for the user's ease. Check the `header` option to tell the system that the file has a header row at the top. At this point, your canvas looks like below.
![Screen Shot 2020-11-27 at 4 57 18 PM](https://user-images.githubusercontent.com/3867317/100490656-bea95a80-30d1-11eb-82e0-961ae4db07b6.png)

**2. Filter Relevant Data** - Add a `Regular Expression` operator from the `Search` operator type and add it next to the `CSV File Scan` operator. The two operators should get connected automatically. If not, please connect them. The connection signifies flow of data from the `CSV File Scan` operator to `Regular Experssion` operator. 

Now, let's edit the properties of the `Regular Expression` operator using the panel on the right. Set the data column on which you want to perform search, as the `Attribute`. The `Regex` property is the expression that you want to search. For our sales data analysis task, `Attribute` is `Region` and `Regex` is Europe. Check the `Case Insensitive` box for a case insensitive search. The canvas now looks like below. 
![Screen Shot 2020-11-27 at 5 09 35 PM](https://user-images.githubusercontent.com/3867317/100490811-578ca580-30d3-11eb-8209-65c25329686c.png)

**3. Aggregation** - Add an `Aggregate` operator from the `Utilities` type and connect it to the `Regular Expression` operator.  On the properties panel for the `Aggregate` operator, set the `Aggregation Function` to `average`. The data column to be averaged is `Units Sold` and is set in the `Attribute` property. We are doing the averaging per item-type. Hence, click the `+` under `Group By Keys` and select `Item Type` from the drop down. The canvas looks like below. 
![Screen Shot 2020-11-27 at 5 16 32 PM](https://user-images.githubusercontent.com/3867317/100490904-50b26280-30d4-11eb-8967-8e1db1957d03.png)

Lastly, add a `View Results` operator from the `View Results` type and the end of the workflow. Notice that the `Run` button now is enabled. Click it to Run the worklow. The results appear at the bottom.
![Screen Shot 2020-11-27 at 5 18 35 PM](https://user-images.githubusercontent.com/3867317/100490931-9a02b200-30d4-11eb-898b-25f60f1c8aa7.png)


If the user accidentally closes the browser, the system will automatically save the workflow and load it when the user visits the same site.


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

To run the controller process, go to `src/main/scala/web/TexeraRunWorker.scala`, then run the main function. Wait for it to connect to the same cluster. If you see the the following prompt, then it means you have succesfully started the Texera server based on Amber engine.

```
---------Now we have 1 nodes in the cluster---------
``` 

### Run the backend engine in the command line
If you want to run the backend engine in the command line instead of running it in intelliJ, then you can run `scripts/server.sh`, and then `scripts/worker.sh` in a separate tab.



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