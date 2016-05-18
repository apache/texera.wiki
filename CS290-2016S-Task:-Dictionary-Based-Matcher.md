Authors: [Sandeep Reddy Madugala](https://github.com/sandeepreddy602) , [Sudeep Meduri](https://github.com/inkudo) and [Rajesh Yarlagadda](https://github.com/rajesh9625)

Reviewers: [Chen Li](https://github.com/chenlica)

**Lucene** already provides basic functionality for performing a **Keyword search** and a **Phrase search**. We created a **Dictionary Matcher** feature at the top of these existing features.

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

Dictionary entry refers to string of keywords to search for.
For Ex. New york if searched in TextField, we would consider both tokens
 New and York; if searched in String field we search for Exact string.

                
### Keyword Based
TO DO: what it does and few examples

### Phrase Based
TO DO: what it does and few examples

### Interface 

TO DO: small diagram implementation of Dictionary Matcher
