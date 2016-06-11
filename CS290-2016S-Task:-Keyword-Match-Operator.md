Authors: [Akshay Jain](https://github.com/akshaybetala), [Prakul Agarwal](https://github.com/prakul)

Reviewers: [Chen Li](https://github.com/chenlica)

###Synopsis

Lucene already provides basic functionality for performing a Keyword and Phrase search. We created an operator around it, which exposes the Lucene's search capability.

The purpose of Keyword Operator is to provide an easy way for other operators to perform Keyword Search and phrase search.

###Status
As of 5/30/2016: COMPLETED

###Modules:
edu.uci.ics.textdb.dataflow.common

edu.uci.ics.textdb.dataflow.keywordmatch

###Related Issues:
Issues #31: Keyword match operator 4-keyword-matcher

###Description
Keyword Operator performs *Keyword Search* and *Phrase Search*. It implements an iterator based design, and the getNextTuple() should be used to get the next result.

**Keyword Search**:

It take as Keyword Predicate as input with query type as KeywordOperator.BASIC. It uses IndexBasedScanOperator, which return the super set of the desired results. It then does over a filtering over these results and updates the Span information accordingly.

**Phrase Search**:

It take as Keyword Predicate as input with query type as KeyWordOperator.PHRASE. It uses IndexBasedScanOperator. Using the results and Span information for the IndexBasedScanOperator, it extracts the exact text from the document and updates the Span information accordingly.

###Performance Test
Machine configuration : MacBook Pro (Early 2011), 2.3 GHz Intel Core i5, 4 GB 1333 MHz DDR3
* Dataset: 100k medline record
* Query : "medicine"
* Performance results for KeywordMatcher with KeywordOperatorType.BASIC : 

index time: 59.8610 seconds.

lucene Query time: 1.3160 seconds.

match time: 10.7240 seconds.

total: 539 results.

* Dataset: 1million medline record
* Query : "medicine"
* Performance results for KeywordMatcher with KeywordOperatorType.BASIC : 

index time: 655.8610 seconds

lucene Query time: 4.8050 seconds

match time: 7192.9650 seconds

total: 9114 results
