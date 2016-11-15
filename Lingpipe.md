LingPipe is tool kit for processing text using computational linguistics. 
LingPipe is used to do tasks like:
- Named-enetity recognition
- Automatically classify Twitter search results into categories
- Suggest correct spellings of queries

The JAR is available for download at http://alias-i.com/lingpipe/web/download.html.

LingPipe uses statistically trained model to extract a given text query. One trained model can only focus on one kind of extraction. For example, below are some of the results extracted from our dataset, abstract_100.txt by an English genes model trained for Named-entity recognition.This model can only recognize the names of genes, so it tagged every chunk from the dataset as GENE. 

This example can be found in 
`textdb/textdb/textdb-sandbox/src/main/java/edu/uci/ics/textdb/sandbox/lingpipeexample/LingpipeExample.java`

text= "pmid" type=GENE<br></br>
text= title" type=GENE<br></br>
text= issue" type=GENE<br></br>
text= title" type=GENE<br></br>
text= gentlemen type=GENE<br></br>
text= Epoch type=GENE<br></br>
text= struggles type=GENE<br></br>
text= Gentlemen type=GENE<br></br>
text= "zipf type=GENE<br></br>

<h3>Reference</h3> <br></br>
http://alias-i.com/lingpipe/demos/tutorial/read-me.html
