# Building and Running TextDB

1. Change directories to the root of the textdb maven project - `cd textdb/`
2. Run the build command for TextDB - `mvn clean install`, use the optional argument `-DskipTests` to skip tests.
3. Change directories to the textdb-perftest module - `cd textdb-perftest/`
4. Start the TextDB Web Server using the following command - `java -jar ../textdb-web/target/textdb-web-1.0-SNAPSHOT.jar server ../textdb-web/sample-config.yml`
5. To open the GUI, open `../textdb-gui/index.html` in your browser of choice. 