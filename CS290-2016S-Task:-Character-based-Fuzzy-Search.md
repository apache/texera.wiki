Authors:
[Shiladitya Sen](http://github.com/shiladityasen), [Kishore Narendran](http://github.com/kishore-narendran)  

Reviewers:
[Akshay Jain](http://github.com/akshaybetala), [Prakul Agarwal](http://github.com/prakul)  

[Comments using Google Doc](https://drive.google.com/open?id=1RlBlnge4MMRENixDVnxR3HJbC4s6e6W1FKCxRpRmpDs)  

#Introduction:  

The purpose of the character based fuzzy matcher is to enable users to perform queries that are robust enough to return relevant records even if there is not an exact match between the query terms and the record content. This removes significant rigidity on the kinds of queries performed and gives a more semantic sense to information retrieval.  

There are two kinds of fuzzy matching operations being considered:  
* Fuzzy Query Parser
* Acronym and Synonym Matcher  


##Fuzzy Query Parser  

The purpose of this feature is to allow relevant information retrieval for queries which may have potentially missing white spaces. Since most query parsers parse based on white spaces, a missing white space results in inability to parse and gives terms which will not be able to perform the required information retrieval  

The aim of this module would be implement a robust automata-based parser which would be able to identify potentially missing white spaces.  

###Examples  
1. `Newyork City` : If someone gives this query on a database, say storing information on cities in the United States, it will totally miss out on relevant documents with only **New York City** in their content. Having the required parser will allow us to search for not only the query `Newyork City` but also `New York City`.  

2. `horseshoe` : Potentially relevant to documents with **horse**, **shoe** and **horseshoe**