# Building and Running TextDB

1. Clone the TextDB repository onto your computer using - `git clone git@github.com:TextDB/textdb.git` or `git clone https://github.com/TextDB/textdb.git`
2. Change directories to the root of the textdb maven project - `cd textdb/textdb/`
3. Run the build command for TextDB - `mvn clean install`, use the optional argument `-DskipTests` to skip tests.
4. Change directories to the textdb-perftest module - `cd textdb-perftest/`
5. Start the TextDB Web Server using the following command - `java -jar ../textdb-web/target/textdb-web-1.0-SNAPSHOT.jar server ../textdb-web/sample-config.yml`
6. To open the GUI, open `../textdb-gui/index.html` in your browser of choice. 