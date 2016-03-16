# CS290: Text Analytics in the Big Data Era  
Spring 2016, Department of Computer Science, UC Irvine  
Instructor: [Prof. Chen Li](http://www.ics.uci.edu/~chenli/)

**Goal**: 
* Gain hands-on experiences to build a system to manage large amounts of text information
* Study research challenges related to text and data management
* Do a group project to learn tools and skills to manage a software project.

**Course schedule:**
* Meet weekly with talks and project discussions;
* Form teams to work together;
* Evaluate existing packages such as [AsterixDB](http://asterixdb.ics.uci.edu) (UCI), [Flamingo](http://flamingo.ics.uci.edu) (UCI), [Lingpipe](http://alias-i.com/lingpipe/), [Lucene](https://lucene.apache.org/), [Stanford NLP](http://nlp.stanford.edu/), and [SystemT](http://researcher.watson.ibm.com/researcher/view_group.php?id=1264) (IBM);
* Design and implement a text-centric data-management system.

**Prerequisites:**
* Hands-on system-building experiences;
* Familiar with Java and C/C++;
* Desire to learn and build systems;
* Eager to solve open problems;
* (Optional but a big plus) Have taken [CS222](http://www.ics.uci.edu/~cs222) or [CS221](http://www.ics.uci.edu/~lopes/teaching/cs221W12/).

**Commitment**: 10 hours per week, 2 units

**Members**:

| Name        | Email           | Group  |
| ------------- |:-------------:| -----:|
| A      | B | C |


**Software Tools**:

* Java
* Maven
* Git
* Wiki
* Issue tracking
* Jenkins 

**Tasks**:

| Number | Task        | Rough Time Estimation     | Person  | Related Project
|------- | ------------------ |-------------| -----| --------- |
|  |  Page-Oriented File System (PFS)   | 2 weeks |  | [CS222, Project 1](https://grape.ics.uci.edu/wiki/public/wiki/cs222-2015-fall-project1) (C++), [AsterixDB](http://asterixdb.ics.uci.edu) (Java) |
| |  Document Manager (DM)   | 4 weeks |  | [CS222, Project 2](https://grape.ics.uci.edu/wiki/public/wiki/cs222-2015-fall-project2), [AsterixDB](http://asterixdb.ics.uci.edu) (Java) |
| |  Metadata Manager (MM)  | 5 weeks |  | [CS222, Project 2](https://grape.ics.uci.edu/wiki/public/wiki/cs222-2015-fall-project2) (C++), [AsterixDB](http://asterixdb.ics.uci.edu) (Java) |
| |  Analyzer Manager (TM)   | 6 weeks |  | [Lucene](https://lucene.apache.org/) (Java) |
| |  Inverted Index (IX_II)   | 6 weeks |  | [Lucene](https://lucene.apache.org/) (Java) |
| |  Fuzzy Index (IX_Fuzzy)   | 1 Quarter |  | [Flamingo](http://flamingo.ics.uci.edu) (C++) |
| |  Trie Index (IX_Trie)   | 1 Quarter |  | [SRCH2](https://github.com/SRCH2/srch2-ngn) (C++) |
| |  Regex Index (IX_RG)   | 1 Quarter |  | [RE2](https://github.com/google/re2) (C++) |
| |  Query Engine (QE)  | 1 Quarter |  | [CS222, Project 4](https://grape.ics.uci.edu/wiki/public/wiki/cs222-2015-fall-project4) (C++) |
| |  Query Parser (QP) | 1 Quarter |  | |
| |  Testing Framework (TESTING) | 4 weeks |  | |
| |  Setup Jenkins   | 2 weeks |  | |
| |  Evaluate Lingpipe | 4 weeks |  | [Lingpipe](http://alias-i.com/lingpipe/) (Java) |
| |  SystemT Parser (SP) | 1 Quarter |  | |


**Project Protocol**:

* Do not add large files to git.  Check [github guidance](https://help.github.com/articles/what-is-my-disk-quota/) for details.
* Write high-quality code.
* Do high-quality peer reviews.
* Write good documentations using github wiki. Each wiki page has authors and reviewers with email address.
* Drawing diagrams: Use Google Drawings. Add diagram source files to [Google Drive](https://drive.google.com/folderview?id=0B_b7l2bhyZTuNzN1UlM2WjRiZlE&usp=sharing) and change the ownership to "textdbproject AT gmail.com".  Add authors to each diagram, and include the source file link on the wiki.  Here is an [example](https://github.com/chenlica/textdb/wiki/Design-and-Architecture).
* Use the "sandbox/" folder on git for your only experiments.  Use the format of "[firstname]-[lastname]" (all lower case) for the name of your folder under "sandbox/".
* Use [Github Issues](https://github.com/chenlica/textdb/issues) to manage tasks and bugs.