## Building and Running TextDB Web GUI

1. Clone the TextDB repository onto your computer using:   
`git clone https://github.com/TextDB/textdb.git`  
or  `git clone git@github.com:TextDB/textdb.git` 
2. Change to the root of the textdb maven project:   
`cd textdb/textdb/`
3. Switch to the demo branch:   
`git checkout zuozhi-demo-1`
4. Run the build command for TextDB:   
`mvn clean install -DskipTests`  
This step would take a long time (usually 15-30 minutes, depends on your internet), as it will download lots of packages.
5. Change to the textdb-web module:   
`cd textdb-web/`
6. Start the TextDB Web Server using the following command:   
`java -jar ../textdb-web/target/textdb-web-1.0-SNAPSHOT.jar server ../textdb-web/sample-config.yml`.   
The server needs to write sample data into a table and initialize the Stanford NLP package, so please wait until you see the following message `Stanford NLP successfully initialized`
7. To open the GUI, open `../textdb-gui/index.html` in your browser
8. A table called `promed` is available to use. The extracted information is in an attribute called `content`.