## Building and Running Texera Web GUI

1. If you don't have Texera repository on your computer, follow [this setup guide](https://github.com/Texera/texera/wiki/Setup-Development-Environment) to install and set Texera.  
2. `cd` to the root of the texer folder (the folder contains texera sub projects and pom.xml):   
`cd texera/core/` 
3. Run the build command for Texera:   
`mvn clean install -DskipTests`  
If it's your first time, it will take a relatively long time to download packages.
4. Change to the texera-web module:   
`cd web/`
5. Start the Texera Web Server using the following command:   
`java -jar ../web/target/web-0.1.0.jar server ../web/sample-config.yml`  
Wait until the server is started.     
(If you want to run server in debug mode, use `java -Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,address=8587,server=y,suspend=n -jar target/web-0.1.0.jar server sample-config.yml` and use your IDE to connect to debug process at 8587.)
6. Open a new tab in the terminal, go to the `new-gui` folder.
7. You should already have NodeJS, npm, and Angular CLI installed. First do `npm install`, this will also take relatively long time. Then do `ng build --prod`.
8. Now open `localhost:8080` and you should be able to see the Texera Webpage.


#### For Texera GUI Developers
When developing the Texera GUI, we need to frequently change the code and run the GUI. Manually run `ng build --prod` every time would be troublesome. 

Angular provides a convenient command `ng serve` to actively detect the changes and automatically reload the webpage every time you save the changes. `ng serve` will be the primary way to do GUI development. The development webpage for `ng serve` is `localhost:4200`.

## Using Texera GUI to run a workflow

#### Example of a simple keyword search
A table called `promed` is available to use. The main information is in an attribute called `content`.

1. Drag the `KeywordSource` operator and edit properties with keyword "zika", attribute "content", lucene analyzer and matching type with default values, table name `promed`, and a span list name, for example `zika results`.
2. Drag the `Result` operator and link `KeywordSource` with `View Results`. 
3. Click "Run", you'll see the results displayed on the webpage

![screen shot 2017-04-27 at 4 22 38 pm](https://cloud.githubusercontent.com/assets/12578068/25508281/cf466c68-2b65-11e7-8b9d-aa02522b379b.png)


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

