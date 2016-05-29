
Author(s): [Zuozhi Wang](https://github.com/zuozhi), [Shuying Lai](https://github.com/laisycs)

Reviewer(s): [Chen Li](https://github.com/chenlica)



## Project Timeline

####week 2 (April 4 - April 10)
Get Familiar with Russ Cox's algorithm.
Finish [Initial Design Slides](https://docs.google.com/presentation/d/15_fq_7y_FAHDa8P7CzPP0y_5x3d4taZhNjmT5qwwbtc/edit?usp=sharing)


####week 3 (April 11 - April 17)
Come up with a few test cases, [pull request #62](https://github.com/TextDB/textdb/pull/62)


####week 4 (April 18 - April 24)
More test cases using Russ Cox's algorithm, [pull request #73](https://github.com/TextDB/textdb/pull/73)

Research on using Lucene trigram inverted index.

Currently, we send Lucene a query of a boolean expression of trigrams. We don't find ways to directly access the inverted index. This problem needs further research.

Performance on 100K records:

**Using Lucene trigram index analyzer:**

index takes: 67.61 seconds

query takes: 1.44 seconds


**Using Lucene standard analyzer:**

index takes: 31.96 seconds

query takes: 4.29 seconds

**Using java regex package:**

query takes: 3.88 seconds


Considering the performance results, we'll settle for querying Lucene instead of accessing index for now.


####week 5(April 25 - May 1) 

Prepare for our [**presentation**](https://docs.google.com/presentation/d/1F3Xboeb_azHSjWbJ2Cl36kGHpIeo_6-lI24XwXjq_hA/edit?usp=sharing) on Monday, week6.

####week 6(May 2 - May 8)
Integrate [re2j](https://github.com/google/re2j) into our module.

####week 7(May 9 - May 15)
Design implementation of Russ Cox's algorithm.

####week 8(May 16 - May 22)
Complete implementation of Russ Cox's algorithm.

####week 9(May 23 - May 29)
Performance test on medline data with translator on/off.

## Synopsys

**Use 1-2 sentences to describe the main purpose of this task.**

## Status
As of 5/29/2016: [IN PROGRESS]

## Modules

```
edu.uci.ics.textdb.dataflow.regexMatcher
```

## Related Issues

Issue #30, #99.


## Description
**Write the details of the task.**

## Presentation
[Russ Cox's algorithm] (https://docs.google.com/presentation/d/1F3Xboeb_azHSjWbJ2Cl36kGHpIeo_6-lI24XwXjq_hA/edit?usp=sharing) (Team 3)

## Performance Test

* Machine setting (CPU, memory, disk, etc)
* Data set
* Queries
* Performance results:

## TODOs

* Design and implement algorithm to compare two boolean expressions. The basic idea is to format boolean expressions into [DNF](https://en.wikipedia.org/wiki/Disjunctive_normal_form), and compare two DNFs.
* Use token position information to generate more selective query and reduce the number of candidate documents.
