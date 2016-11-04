LingPipe is tool kit for processing text using computational linguistics. 
LingPipe is used to do tasks like:
- Named-enetity recognition
- Automatically classify Twitter search results into categories
- Suggest correct spellings of queries

LingPipe uses statistically trained model to extract a given text query. One trained model can only focus on one kind of extraction. For example, below are some of the results extractd from our dataset, abstract_100.txt by an English genes model trained for Named-entity recognition.This model can only recognize the names of genes, so it tagged every chunk from the dataset as GENE. 

This example can be found in 
textdb/textdb/textdb-sandbox/src/main/java/edu/uci/ics/textdb/sandbox/lingpipeexample/LingpipeExample.java

text= "pmid" type=GENE
text= title" type=GENE
text= issue" type=GENE
text= title" type=GENE
text= gentlemen type=GENE
text= Epoch type=GENE
text= struggles type=GENE
text= Gentlemen type=GENE
text= "zipf type=GENE

Reference <br></br>
http://alias-i.com/lingpipe/demos/tutorial/read-me.html
