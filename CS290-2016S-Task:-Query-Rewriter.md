Authors:
[Shiladitya Sen](http://github.com/shiladityasen), [Kishore Narendran](http://github.com/kishore-narendran)  

Reviewers:
[Akshay Jain](http://github.com/akshaybetala), [Prakul Agarwal](http://github.com/prakul)  

[Comments using Google Doc](https://drive.google.com/open?id=1RlBlnge4MMRENixDVnxR3HJbC4s6e6W1FKCxRpRmpDs)  

## Synopsis

The purpose of the QueryRewriter operator, is to correct errors of missing spaces in string queries, which leads to incorrect tokenization. The operator, can be used to return.

* A set of all valid rewritten queries
* The most likely rewritten queries, found using word-frequency map

## Status
As of 6/3/2016: **COMPLETED**

## Modules
`edu.uci.ics.textdb.dataflow.queryrewriter`

## Related Issues
Design: Query Rewriter Issue - https://github.com/TextDB/textdb/issues/29

## Description
The operator, inserts spaces to find likely missing spaces, in order to rewrite the search queries, to look at fix search query strings before using any of the other matcher operators. This is done in one of two ways:

1. A recursive algorithm, that uses an English dictionary, to find all combinations of valid tokenizations in a search string. This is a fairly naive algorithm that can be found [here](https://github.com/TextDB/textdb/blob/master/textdb/textdb-dataflow/src/main/java/edu/uci/ics/textdb/dataflow/queryrewriter/QuerySegmenter.java#L143)

2. Using a Dynamic Programming algorithm that uses, a word-frequency map, to find the most likely tokenization, that was missed due to a missing space. This was adopted from the Chinese characters tokenization, performed in [Srch2 Chinese Tokenization](https://github.com/SRCH2/srch2-ngn/blob/master/src/core/analyzer/ChineseTokenizer.cpp#L197).  
The word-frequency map was derived from [Google unigrams](http://storage.googleapis.com/books/ngrams/books/datasetsv2.html) and the [NLTK English dictionary](http://www.nltk.org/book/ch02.html). The score for each word used for the algorithm is a reciprocal of frequency.

## Presentation
[Query Rewriter Dynamic Programming Algorithm](https://docs.google.com/presentation/d/1-Ufi_1G2JYYdHCOWeSRxxchhKYXAP2AMHhBDOvTQyVw/pub?start=true&loop=true&delayms=10000)