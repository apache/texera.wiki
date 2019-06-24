# Texera Documentation
[https://github.com/Texera/texera](https://github.com/Texera/texera)

June 2019

Texera is an open-source system that allows users to formulate a data-analysis job as a workflow using a Web-based graphical user interface (GUI). 

## 1. Install packages:
1. Install `Java 1.8` for running the backend engine of Texera
2. Install `Maven` for managing the imported packages and building the project
* On Windows, follow this guide: [https://www.mkyong.com/maven/how-to-install-maven-in-windows/](https://www.mkyong.com/maven/how-to-install-maven-in-windows/)
* On Mac, first install Homebrew, then execute `brew install maven` in the terminal.
* On Ubuntu, execute `apt-get install maven`.
3. Install `Git` for installing the package from Github
4. Install `Node.js` and `npm` (Install a LTS version instead of the latest. Currently it’s version 10.x)     
[https://nodejs.org/en/](https://nodejs.org/en/)

## 2. Install:
1. Open a shell terminal and navigate to a directory where you want to install the Texera project.
2. Clone the project from GitHub by executing `git clone https://github.com/Texera/texera.git`

## 3. Start Texera:
1. Open a command line and navigate to the cloned repository.
2. Execute `cd core/` to navigate to the `core` directory and execute `mvn clean install -DskipTests` to build the project backend. This could take around 2 minutes to 6 minutes.
3. In the core folder, execute `cd new-gui/` to navigate to the `core/new-gui` directory and execute `npm install` to install all the packages for the frontend. Then execute `npm run build` to build the frontend. This could take some time, roughly about 5 minutes.
4. Execute `cd ..` to navigate back to the `core` directory and execute `java -jar web/target/web-0.1.0.jar server web/sample-config.yml` to start the Texera Web server.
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

## 5. Related Links:
Texera Project: [https://github.com/Texera/texera](https://github.com/Texera/texera)

Texera Wiki: [https://github.com/Texera/texera/wiki](https://github.com/Texera/texera/wiki)

![Texera GUI Query Plan](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/pub?w=931&h=361)