Authors:
[Shiladitya Sen](http://github.com/shiladityasen), [Kishore Narendran](http://github.com/kishore-narendran)  

Reviewers:
[Akshay Jain](http://github.com/akshaybetala), [Prakul Agarwal](http://github.com/prakul)  

[Comments using Google Doc](https://drive.google.com/open?id=1RlBlnge4MMRENixDVnxR3HJbC4s6e6W1FKCxRpRmpDs)  

#Introduction:  

The purpose of the query rewriter is to enable users to perform queries that are robust enough to return relevant records even if there is not an exact match between the query terms and the record content. This removes significant rigidity on the kinds of queries performed and gives a more semantic sense to information retrieval.  

There are two kinds of fuzzy matching operations being considered:  
* Fuzzy Query Parser
* Acronym and Synonym Matcher  


##Fuzzy Query Parser  

The purpose of this feature is to allow relevant information retrieval for queries which may have potentially missing white spaces. Since most query parsers parse based on white spaces, a missing white space results in inability to parse and gives terms which will not be able to perform the required information retrieval  

The aim of this module would be implement a robust automata-based parser which would be able to identify potentially missing white spaces.  

###Examples  
1. `Newyork City` : If someone gives this query on a database, say storing information on cities in the United States, it will totally miss out on relevant documents with only `New York City` in their content. Having the required parser will allow us to search for not only the query `Newyork City` but also `New York City`.  

2. `horseshoe` : Potentially relevant to documents with `horse`, `shoe` and `horseshoe`  


##Acronym and Synonym Matcher  

This feature will allow users to perform text searches which will take into consideration acronyms and synonyms of a term while returning search results. This operator will require the user to provide a dictionary with recorded acronyms and synonyms.  
The way the operator is implemented is that upon receiving a query, it will map the query to possible acronym and synonym relations as per the user-provided dictionary. After this, it creates a dictionary of these related terms and perform the search using the Dictionary Matcher operator.

###Examples  
1. `UC Irvine` : This query should also return documents which might only contain `University of California Irvine`, `UCI`, `Univ of Cal Irvine`, etc.  
2. `NYC` : Possible relevant documents may only contain `New York City`, `Big Apple` and so on.  

**NOTE**: The important thing to be understood here is that whether or not two phrases are related by an acronym or synonym relation **have** to be provided by the user before using this operator  


#Interface:

The QueryRewriter class has the following modular design:  
![Query Rewriter module scheme](https://docs.google.com/drawings/d/1tm2M_vu3Gx1CA3Cwoftqx5BrUsF_3uyVLNmxcgeIXNM/pub?w=709&h=475)  
[Diagram Source](https://docs.google.com/drawings/d/1tm2M_vu3Gx1CA3Cwoftqx5BrUsF_3uyVLNmxcgeIXNM/edit)  

The `Fuzzy Parser` class comes with a built-in version of the English dictionary of words. This dictionary may later be given features to be extended or modified by a user. The purpose of this class is to receive a query string and then run an algorithm to discover possible token matches with the words in the inbuilt dictionary.  
For now we are only considering implementing the `Fuzzy Parser` functionality.  

The `Query Rewriter` module extends `IOperator` and is constructed with a `Fuzzy Parser` instance. The `open` method receives a query string and sets up the parser.  
Upon calling `getNextTuple`, the parser is called with the given query string and returns a list of prospective query strings that might be versions of the input strings with added whitespaces for tokenization into multiple words (For example, Newyork City would return a list comprising of [new york city, newyork city] ). `getNextTuple` will then return this list as an `ITuple` instance to be used by the caller module for performing search.  


#Dynamic Programming Algorithm for Fuzzy Parser  
[Srch2 Source Code](https://github.com/SRCH2/srch2-ngn/blob/master/src/core/analyzer/ChineseTokenizer.cpp#L197)  
[Slides](https://docs.google.com/presentation/d/1-Ufi_1G2JYYdHCOWeSRxxchhKYXAP2AMHhBDOvTQyVw/pub?start=true&loop=true&delayms=10000)