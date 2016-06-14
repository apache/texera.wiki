Author(s): [Feng Hong](https://github.com/sam0227), Yang Jiao

Reviewer(s):  

##The purpose

(1) evaluate and include an embedded DB called "Derby" into textdb (Optional); 
(2) evaluate the Stanford NLP package; 
(3) study how to run Stanford NLP
(4) store the annotation into TextDB using Derby (Optional).

- Implement as a wrapper to textdb system 
- Create views to store query results on disk

## Status
As of 6/13/2016: **MOSTLY FINISHED**

## Modules

```
edu.uci.ics.textdb.dataflow.nlpextractor
```

## Related Issues
https://github.com/TextDB/textdb/issues/33

##Presentation Slides

4/11 Presentation: [Project Overview](https://docs.google.com/presentation/d/1vB-UmBq4jgRclfOiAJStLb2ZhP8nx_HaauVZ6F7w11U/edit?usp=sharing)

4/18 Presentation: [StanfordNPL introduction](https://docs.google.com/presentation/d/1YFapKofMvNy0wz_hhmunz7mUr5pjlb01LGcmGlnNP_0/edit?usp=sharing)

4/25 Presentation: [Status Report]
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




##Introduction:

Stanford CoreNLP is a set of natural language analysis tools written in Java which annotate raw human language tokens and output the forms of words, their parts of speech(whether they are names of companies, people, location, etc.), and many other useful functions. Developed by The Stanford NLP Group, the tool includes a POS tagger, a syntactic parser, and a named entity recognizer. Its analyses provide the foundational building blocks for higher-level and domain-specific text understanding applications. 

The purpose of using Stanford NLP is that we want implement Stanford NLP as a extractor in the system, to analysis nominal and entity of the input token. We allow users to specify the NLP constant including 7 Named Entity classes and 4 types of Part of Speech entity: Number, Location, Person, Organization, Money, Percent, Date, Time, Adjective, Adverb, Noun, Verb.


##Examples
Given tuple with two fields: sentence1, sentence2,  specify to extract all Named Entities.
Source Tuple: ["Google is an organization.", "Its headquarter is in Mountain View."]
The extractor will append a list of spans as a field for the return tuple in the order format of fieldName, start, end, key, value. ["sentence1, 0, 6, Google, Organization", "sentence2, 22, 25, Mountain View, Location"]


##Common usage:

1. Name Entities Recognition. For example, names(PERSON, LOCATION, ORGANIZATION, MISC), numerical (MONEY, NUMBER, ORDINAL, PERCENT), and temporal (DATE, TIME, DURATION, SET).
2. Lemmatization
3. Parts-of-Speech: Determine each word if it's noun, verb, adjective, etc

##License: 
[GNU General Public License](http://www.gnu.org/licenses/gpl-2.0.html)

