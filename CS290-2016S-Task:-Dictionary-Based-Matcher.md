Authors: [Sandeep Reddy Madugala](https://github.com/sandeepreddy602) , [Sudeep Meduri](https://github.com/inkudo) and [Rajesh Yarlagadda](https://github.com/rajesh9625)

Reviewers: [Chen Li](https://github.com/chenlica)

## Synopsys 
**Lucene** already provides basic functionality for performing a **Keyword search** and a **Phrase search**. We created a **Dictionary Matcher** feature at the top of these existing features.

## Status
As of 5/25/2016: COMPLETED

## Modules
`edu.uci.ics.textdb.dataflow.dictionarymatcher`

`edu.uci.ics.textdb.dataflow.common`

## Related Issues
[Issue #90] (Team -1) - Add Keyword based and Phrase Based Dictionary Matcher

[Issue #53] (Team -1) - Design a Dictionary class for the DictionaryMatcher

[Issue #52] (Team -1) - Implement a "Span" class

[Issue #37] (Team -1) - Design: Dictionary Matcher Operator

## Introduction

The purpose of the Dictionary Matcher is to enable users to perform multiple phrase searches at a time.

There are three kinds of Dictionary matcher operators being considered:
* Scan Based 
* Keyword Based
* Phrase Based 

### Scan Based
TO DO: what it does and few examples

Scan based operator gets a dictionary value and scans all the documents for matches. It loops through the dictionary entries. For each dictionary entry, loops through the tuples in the operator. For each tuple, loop
through all the fields. For each field, loop through all the matches. Returns only one tuple per document. If there are multiple matches, all spans are included in a list. 

Java Regex is used to match word boundaries. 

Ex : If text is "Lin is Angelina's friend" and the dictionary word is "Lin", matches should include Lin but not Angelina.

Dictionary entry refers to string of keywords to search for and StringField search is case sensitive where as TextField is case insensitive.

Ex. "New York" if searched in TextField, we would consider the phrase irrespective of the case of the phrase in the documents ; if searched in StringField we search for Exact string("New York").

                
### Keyword Based
TO DO: what it does and few examples

### Phrase Based
TO DO: what it does and few examples

### Interface 

TO DO: small diagram implementation of Dictionary Matcher