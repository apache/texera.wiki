Author(s): [Feng Hong](https://github.com/sam0227), Yang Jiao

##Synopsys
Stanford NLP package is a very powerful Java software for natural language processing. The goal is to integrate some of its features as an operator to allow users to extract Named Entities or Part of speeches. 


## Status
As of 6/13/2016: **MOSTLY FINISHED**

## Modules

```
edu.uci.ics.textdb.dataflow.nlpextractor
```

## Related Issues
https://github.com/TextDB/textdb/issues/33

##Stanford NLP package

Stanford CoreNLP is a set of natural language analysis tools written in Java, which annotate raw human language tokens and output forms of words, their part of speech (whether they are names of companies, people, location, etc.), and many other useful functions. Developed by the Stanford NLP Group, the package includes a POS tagger, a syntactic parser, and a named entity recognizer. Its analyses provide the foundational building blocks for higher-level and domain-specific text understanding applications. 

The purpose of using Stanford NLP is that we want implement Stanford NLP as an extractor in TextDB, to analyze nominal and entity of input text. We allow users to specify the NLP constant including 7 Named Entity classes and 4 types of Part of Speech entity: Number, Location, Person, Organization, Money, Percent, Date, Time, Adjective, Adverb, Noun, Verb.

* Common usage of Stanford NLP package:

1. Name Entity Recognition. For example, names(PERSON, LOCATION, ORGANIZATION, MISC), numerical (MONEY, NUMBER, ORDINAL, PERCENT), and temporal (DATE, TIME, DURATION, SET).
2. Lemmatization
3. Parts-of-Speech: Determine each word if it's noun, verb, adjective, etc

##Presentation Slides

4/11/2016 Presentation: [Project Overview](https://docs.google.com/presentation/d/1vB-UmBq4jgRclfOiAJStLb2ZhP8nx_HaauVZ6F7w11U/edit?usp=sharing)

4/18/2016 Presentation: [StanfordNPL introduction](https://docs.google.com/presentation/d/1YFapKofMvNy0wz_hhmunz7mUr5pjlb01LGcmGlnNP_0/edit?usp=sharing)

4/25/2016 Presentation: [Status Report]
(https://docs.google.com/presentation/d/1ek18Zr0OqQ0RONj8D7W2aSGs9sz1etnf9bEnWTEA2ag/edit?usp=sharing)

## Performance Test

Machine setting: Macbook Pro (Late-2015), Intel Core i5, SSD hard drive, 8GB memory.

* Data set: 100k Medline records, about 150 MB
* Performance results (average time reported in seconds):

|               | All NamedEntities | Part of Speech |
| ------------- | ----------- | ---------- |
| NlpExtractor |    2937    |  209  |

* On average:  340 Documents/sec for Named Entities Recognition and 4800 Docs/sec for Part of Speech Recognition

* Data set: 1M Medline records, about 1.5G 

|               | All NamedEntities | Part of Speech |
| ------------- | ----------- | ---------- |
| NlpExtractor |    Too Slow    |  2110  |

* On average:  Still providing around  5k Docs/sec for Part of Speech Recognition and expected slow on Named Entities Recognition.


## TODOs

* According to the performance test, the Named Entities extraction runs really slow. Future optimization is needed to make it faster. 

##Stanford NLP package License: 
[GNU General Public License](http://www.gnu.org/licenses/gpl-2.0.html)

