## Building and Running New Texera Web GUI

#### Instructions for the new GUI (Recommended):

1. If you don't have Texera repository on your computer, follow [this setup guide](https://github.com/Texera/texera/wiki/Setup-Development-Environment) to install and set Texera.  
2. `cd` to the root of the texera folder (the folder contains texera sub projects and pom.xml):   
`cd texera/core/`
3. run `mvn clean install -DskipTests` to build the backend code.
4. go to the `new-gui` folder by typing `cd new-gui`, then run `npm install` to install the npm packages. After the packages are installed, run `ng serve` to run the front-end server. These steps will build the front-end code.
5. open another terminal / CMD and navigate to the texera folder `cd texera/core/`. Then, run `java -jar web/target/web-0.1.0.jar server web/sample-config.yml` to start the Texera Web Server.
6. Now open `localhost:4200` in your browser and you should be able to see the new Texera Webpage.


#### For Texera GUI Developers
When developing the Texera GUI, we need to frequently change the code and run the GUI. Manually run `ng build --prod` every time would be troublesome. 

Angular provides a convenient command `ng serve` to actively detect the changes and automatically reload the webpage every time you save the changes. `ng serve` will be the primary way to do GUI development. The development webpage for `ng serve` is `localhost:4200`. Follow the instructions to run the new Texera GUI above before you start developing.

## Using Texera GUI to run a workflow

#### Example of a simple keyword search
A table called `twitter_sample` is available to use.

1. Drag the `Source:Scan` operator from the `Source` section on the left and edit properties with table name `twitter_sample`.
2. Drag the `Keyword Search` operator from the `Search` section on the left and edit the properties with query `trump`, attributes `text`, matching type `scan`.
2. Drag the `View Results` operator from the `View Results` section.
3. Link `Source:Scan` with `Keyword Search`
4. Link `Keyword Search` with `View Results` 
5. Click "Run", you'll see the results displayed on the webpage.
6. You can also click the `?` icon next to `Run` button to start a tutorial that helps you get familiar with how to use the new Texera GUI.

#### Example of extracting zika information

1. Create a KeywordSourceOperator with keyword "zika", data source "promed", matching type "conjunction" and attribute "content"
2. Create a Projection with attribute `_id, content`
3. Create a RegexMatcher to find a person using regex   
`\b(A|a|(an)|(An))[^,.]{0,40} ((woman)|(man))\b`  
and attribute "content", link the Regex with KeywordSource
4. Create a NlpExtractor to find a location, with "location" and attribute "content", connect the NlpExtractor with KeywordSource
5. Create a Join with both inner and outer attribute "content", join type "CharacterDistance", and threshold 100, connect Join with RegexMatcher and NlpExtractor
6. Click "View Results" and link the TupleStreamSink with Join
7. Click "Run", wait some time to let the engine process the query (about 30 seconds, depends on your machine), then you'll see the results displayed on the webpage.

![Texera GUI Query Plan](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/pub?w=931&h=361)

## Building and Running Old Texera Web GUI
#### Instructions for the OLD GUI (not recommended):

1. If you don't have Texera repository on your computer, follow [this setup guide](https://github.com/Texera/texera/wiki/Setup-Development-Environment) to install and set Texera.  
2. `cd` to the root of the texera folder (the folder contains texera sub projects and pom.xml):   
`cd texera/core/`
3. For Mac/Linux Users:
  - run `./scripts/build.sh` This will build the frontend and backend code. It will take a relatively long time to download packages for the first time.
  - run `./scripts/server.sh` This will start the Texera Web Server. Wait until the server is started.
4. For Windows Users:
  - run `mvn clean install -DskipTests` This will build the backend code. It will take a relatively long time to download packages for the first time.
  - go to the `gui` folder by typing `cd gui`, then run `npm install` to install the npm packages. After the packages are installed, run `ng run compile`. These steps will build the front-end code.
  - Now, go back to the `core` folder `cd ..`. Then, run `java -jar web/target/web-0.1.0.jar server web/sample-config.yml` to start the Texera Web Server.
5. Now open `localhost:8080` in your browser and you should be able to see the Texera Webpage.