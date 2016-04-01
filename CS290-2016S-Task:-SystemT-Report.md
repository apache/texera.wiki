
Authors(s): Zuozhi Wang (zuozhi AT uci DOT com)

Reviewer(s): Chen Li (chenli AT gmail DOT com)

# SystemT Project Report
Conducted by Zuozhi Wang  
Advised by Professor Chen Li and PhD Jamshid Esmaelnezhad  
Jan 2016 - March 2016  
University of California, Irvine

## Introduction
SystemT is IBM’s text analytics product.

Different from traditional text analytics approaches, such as grammar based or machine-learning based approaches, SystemT takes a new algebraic approach.
It provides Annotation Query Language(AQL), a SQL-like declarative query language to extract structured data. It uses relational operators, as well as span extraction and aggregation operators to build complex models. 

During winter quarter 2016 at University of California, Irvine, I learned to use SystemT and evaluated its performance. Furthermore, I did experiments on using Lucene and Russ Cox’s Regex algorithm to pre-process the query.

## Getting Started with SystemT

#### Install SystemT
SystemT provides 3 ways to access its features:
* Web interface: install IBM biginsights on Virtual Box, requires 16 GB RAM
* Eclipse tooling package: run SystemT directly inside Eclipse
* Java API: use SystemT API in a Java program
I only used the Eclipse plugin due to my laptop limit.  
My version of SystemT plugin only works with Eclipse 4.4.2 (Luna).  
Please come to me (zuozhiw AT uci DOT edu) for SystemT software and detailed installation guide.

#### Create a SystemT Project in Eclipse
1. Create a new project. Right click in Project Explorer -> new -> other -> open BigInsights folder -> select BigInsights Text Analytics Project.  
![image of creating project](https://drive.google.com/uc?id=0Bxp0qxtbSGxYX0ZVNDR5VEpaMEU)
2. In the SytemT project created, the “textAnalytics” folder is used to store AQL programs. AQL files should be put in “textAnalytics/src”, compiled AQL binary should be put in textAnalytics/bin. Java programs go into the “src” folder.  
![image of a SystemT project](https://drive.google.com/uc?id=0Bxp0qxtbSGxYb0tOcEs1ZmQ4LTQ)
3. Create a new AQL module. Right click the “textAnalytics/src” folder -> new -> other -> BigInsights -> select AQL script. Give a module name and a AQL script name. One module can consist of several AQL files.  
![image of creating AQL module](https://drive.google.com/uc?id=0Bxp0qxtbSGxYazViOUs3VUlpcWc)

#### Sample AQL Queries
AQL stands for Annotation Query Language.  

Here I'm gonna cover some basics of AQL.

Extract regular expressions
```sql
create view DateFormat as
    extract regex /(\d|0\d|1[0-2])\/(\d|[0-2]\d|3[0-1])\/(19\d{2}|2\d{3}|d{2})/
    on D.text as Date from Document D;
```

Extract dictionaries
```sql
create dictionary symptom_dict
	from file '../../../resources/dictionaries/WebMD_symptoms.txt';

create view Symptoms as
	extract dictionary 'symptom_dict'
	on D.text as SymptomName from Document D;
```

Extract Patterns
```sql
create view DiseaseRelateSymptom as
	extract pattern <D.DiseaseNames> <Token>{0, 20} <S.SymptomNames>
		as match from Diseases D, Symptoms S;
```

#### References, Tutorials, and Papers
[General SystemT reference](http://www.ibm.com/support/knowledgecenter/SSPT3X_4.0.0/com.ibm.swg.im.infosphere.biginsights.text.doc/doc/ana_txtan_intro.html?lang=en)  
[AQL reference](http://www.ibm.com/support/knowledgecenter/SSPT3X_4.0.0/com.ibm.swg.im.infosphere.biginsights.aqlref.doc/doc/aql-overview.html)  
A few tutorials: [slide1](http://www.cs.uoregon.edu/Classes/15S/cis607nlpie/2015-04-10-SystemT-Overview.pptx), [slide2](http://www.cs.uoregon.edu/Classes/15S/cis607nlpie/Lecture3_AQL.ppt). I highly recommend you to read through these really helpful slides. If you have trouble downloading them, plesase contact me.  
If you want to know how SystemT works, there are a few papers you can read:  
[I Can Do Text Analytics - Designing Development Tools for Novice Developers](http://dl.acm.org/citation.cfm?id=2466212)  
[SystemT - A System for Declarative Information Extraction](http://dl.acm.org/citation.cfm?id=1519105)  
[More relevant publications](http://researcher.watson.ibm.com/researcher/view_group_pubs.php?grp=1264)  
(The papers can be downloaded when you connect to UCI network, or use the campus VPN.)



## Using SystemT in a Java program

All the code I wrote related to SystemT are available in [this github repo](https://github.com/zuozhi/MedExtract).

To use SystemT, check code in **MedExtraction/src/extractor** folder. **Extractor.java** is a wrapper program that does all the API calls and simplfies the process. **MyExtraction.java** is a sample program using the Extractor. Please see comments in the code for details. And here's a [complete API reference](http://www.ibm.com/support/knowledgecenter/SSPT3X_4.0.0/com.ibm.swg.im.infosphere.biginsights.text.doc/doc/ana_txtan_apis.html).

The dataset I use is mostly [iPubMed](http://ipubmed.ics.uci.edu/) data. The dictionary files are downloaded by the Python crawlers I wrote. The code is in **med_crawlers** folder in the github repo.  
Please come to me to get the data and dictionary files.  

Code in **MedExtraction/src/preprocessor** and **MedExtraction/src/test** folder are not directly related to SystemT. If you are interested see **Experiments in preprocessing dictionary and regex queries** section

#### SystemT Performance Evaluation
SystemT's running time on extracting small dictionary of 400 entries can be found [here](https://docs.google.com/spreadsheets/d/12Lan4foZwIf02EIUOBTqiCXXsbrD2Bs7lfd2ngkngHw/edit?usp=sharing)  
SystemT's running time on extracting datetime regexes can be found [here](https://docs.google.com/spreadsheets/d/1Le2AcUi1HU-GimdDkdAwLD0JJvsrV3hsnmSWqOc6uyw/edit?usp=sharing)****