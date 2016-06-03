
Author(s): [Zuozhi Wang](https://github.com/zuozhi), [Shuying Lai](https://github.com/laisycs)

Reviewer(s): [Chen Li](https://github.com/chenlica)

## Synopsys

**Regular Expressions(Regex)**

## Status
As of 6/02/2016: [MOSTLY FINISHED]

## Modules

```
edu.uci.ics.textdb.dataflow.regexmatch
com.google.re2j
```

## Related Issues

Issue #30, #99.


## Description
We build an index for faster regular expression search in the database. The detailed steps are as follow.
* Build trigram index for document with Lucene.
* Translate regular expression to boolean expressions using Russ Cox's algorithm.
* Get candidates documents with the boolean query from Lucene.
* Scan candidates documents to search for matches.

## Presentation
[Russ Cox's algorithm] (https://docs.google.com/presentation/d/1F3Xboeb_azHSjWbJ2Cl36kGHpIeo_6-lI24XwXjq_hA/edit?usp=sharing) (Team 3)

## Performance Test

* Machine setting (CPU, memory, disk, etc)
* Data set: 1 million Medline records, about 1.53 GB
* Queries: \bmedic(ine|al|ation|are|aid)?\b (medicine or medical or medication or medicare or medicaid)
* Performance results: (average time reported in seconds)

|               | Index Based | Scan Based |
| ------------- | ----------- | ---------- |
| Regex Matcher |    7.43     |   67.65    |
|     RE2J      |    11.88    |   99.05    |

* Machine setting (CPU, memory, disk, etc)
* Data set: 1 million Medline records, about 7.8 GB
* Queries: \bmedic(ine|al|ation|are|aid)?\b (medicine or medical or medication or medicare or medicaid)
* Performance results: (average time reported in seconds)

|               | Index Based | Scan Based |
| ------------- | ----------- | ---------- |
| Regex Matcher |    28.11    |  330.754   |
|     RE2J      |    44.72    |  506.34    |

## TODOs

* Design and implement algorithm to compare two boolean expressions. The basic idea is to format boolean expressions into [DNF](https://en.wikipedia.org/wiki/Disjunctive_normal_form), and compare two DNFs.
* Use token position information to generate more selective query and reduce the number of candidate documents.


## Project Timeline

- week 2 (April 4 - April 10)
    - Get Familiar with Russ Cox's algorithm.
    - Finish the [Initial Design Slides](https://docs.google.com/presentation/d/15_fq_7y_FAHDa8P7CzPP0y_5x3d4taZhNjmT5qwwbtc/edit?usp=sharing)

- week 3 (April 11 - April 17)
    - Initial test cases in [pull request #62](https://github.com/TextDB/textdb/pull/62).

- week 4 (April 18 - April 24)
    - More test cases using Russ Cox's algorithm, [pull request #73](https://github.com/TextDB/textdb/pull/73).
    - Research on using Lucene trigram inverted index. We don't find ways to directly access Lucene's inverted index list. So we'll settle for sending Lucene a query.

- week 5 (April 25 - May 1) 

    - Prepare for our [**presentation**](https://docs.google.com/presentation/d/1F3Xboeb_azHSjWbJ2Cl36kGHpIeo_6-lI24XwXjq_hA/edit?usp=sharing) on May 2.

- week 6 (May 2 - May 8)
    - Integrate [re2j](https://github.com/google/re2j) into our module. See how we organize the import in [pull request #91](https://github.com/TextDB/textdb/pull/91) and [pull request #93](https://github.com/TextDB/textdb/pull/93).

- week 7 (May 9 - May 15)
    - Design implementation of Russ Cox's algorithm.

- week 8 (May 16 - May 22)
    - Complete implementation of Russ Cox's algorithm.

- week 9 (May 23 - May 29)
    - Performance test on Medline data.


