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

## Description

The purpose of the Dictionary Matcher is to enable users to perform multiple phrase searches at a time.

DictionaryMatcher performs a scan, keyword or a phrase based search depending on the sourceoperator type, gets the dictionary value and scans the documents for matches. Presently 2 types of KeywordOperatorTypes are supported. 

There are three kinds of source operators being considered.
* SCANOPERATOR 
* KEYWORDOPERATOR
* PHRASEOPERATOR

SourceOperatorType.SCANOPERATOR:
      
             Loop through the dictionary entries. For each dictionary entry,
             loop through the tuples in the operator. For each tuple, loop
             through the fields in the attributelist. For each field, loop
             through all the matches. Returns only one tuple per document. If
             there are multiple matches, all spans are included in a list. Java
             Regex is used to match word boundaries.
      
             Ex: If dictionary word is "Lin", and text is
             "Lin is Angelina's friend", matches should include Lin but not
             Angelina.
      
             SourceOperatorType.KEYWORDOPERATOR:
      
             Loop through the dictionary entries. For each dictionary entry,
             keywordmatcher's getNextTuple is called using
             KeyWordOperator.BASIC. Updates span information at the end of the
             tuple.
      
             SourceOperatorType.PHRASEOPERATOR:
      
             Loop through the dictionary entries. For each dictionary entry,
             keywordmatcher's getNextTuple is called using
             KeyWordOperator.PHRASE. The span returned is the span information
             provided by the keywordmatcher's phrase operator.
      
     

## Performance Test