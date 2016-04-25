
##The purpose
(1) evaluate and include an embedded DB called "Derby" into textdb; 
(2) evaluate the Stanford NLP package; 
(3) study how to run Stanford NLP and store the annotation into TextDB using Derby.

- Implement as a wrapper to textdb system 
- Create views to store query results on disk

##Presentation Slides
4/11 Presentation: [Project Overview](https://docs.google.com/presentation/d/1vB-UmBq4jgRclfOiAJStLb2ZhP8nx_HaauVZ6F7w11U/edit?usp=sharing)

4/18 Presentation: [StanfordNPL introduction](https://docs.google.com/presentation/d/1YFapKofMvNy0wz_hhmunz7mUr5pjlb01LGcmGlnNP_0/edit?usp=sharing)

4/25 Presentation: [Status Report]
(https://docs.google.com/presentation/d/1ek18Zr0OqQ0RONj8D7W2aSGs9sz1etnf9bEnWTEA2ag/edit?usp=sharing)

##Stanford NLP Introduction:

[Sample Demo](http://corenlp.run/)

##Common usage:
1. Name Entities Recognition. For example, names(PERSON, LOCATION, ORGANIZATION, MISC), numerical (MONEY, NUMBER, ORDINAL, PERCENT), and temporal (DATE, TIME, DURATION, SET).
2. Lemmatization
3. Parts-of-Speech: Determine each word if it's noun, verb, adjective, etc


##License: 
[GNU General Public License](http://www.gnu.org/licenses/gpl-2.0.html)


##Stanford NPL environment setup:
1. Download and add dependencies of stanford-corenlp-3.x.0.jar
2. add tagger folder and tagger props based on the instructions [here](http://new.galalaly.me//2011/05/tagging-text-with-stanford-pos-tagger-in-java-applications/)
3. add other dependencies: google-collections (file object)




Author(s): Feng Hong, Yang Jiao

Reviewer(s): 