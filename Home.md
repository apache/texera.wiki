TextDB is a data-analysis system to support declarative and GUI-based text processing.  The motivation is based on the observation that many text analysts need to spend a significant amount of effort on low-level computation such as keyword search, regular expression matching, dictionary-based extraction, and natural language processing (NLP).  In addition, the developers often need to face the long running time and lack of tools to debug the program, as well as the long wait to re-run the program after making just some minor changes.

**Features:**
* Disk-based storage and indexing of text documents
* Various text-centric operators, e.g., keyword search, regex, dictionary-based lookups, fuzzy search, and NLP
* Index-based query processing
* Query engine to execute plans consisting of operators
* GUI for easy query formulation
* Declarative query language "TextQL" (under development)


Our current focus is information extraction, and the solution can be used in a broader domain.

For users, visit [Guide to Use TextDB ](https://github.com/TextDB/textdb/wiki/Using-TextDB).

For developers, visit [Guide to Develop TextDB](https://github.com/TextDB/textdb/wiki/Guide-to-Develop-TextDB).

![TextDB architecture](https://docs.google.com/drawings/d/1XeI8x10F5a37YXakTjCh5TyGwO_qqF67tGCipl_25-U/pub?h=450)

[Diagram Source](https://docs.google.com/drawings/d/1XeI8x10F5a37YXakTjCh5TyGwO_qqF67tGCipl_25-U/edit?usp=sharing)

**Query Execution Flow:**<br>
![Query Execution Flow](https://docs.google.com/drawings/d/e/2PACX-1vSyBYv8el98ngXZZZO-XOy5De_l7hTaZ8rriktMVYReql7TYuktDbmmUGFp-SbqaYu3K68TAKy4_met/pub?w=493&h=517)  

[Diagram Source](https://docs.google.com/drawings/d/1s2tn6_G6gXDzK08ZwBPIZ6nni6mwLB1bpCQhZRL5X_E/edit?usp=sharing)

**Sample TextDB GUI Query Plan:**<br>
![TextDB GUI Query Plan](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/pub?w=931&h=361)

[Diagram Source](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/edit?usp=sharing)

**Development Tools:**<br>

* Eclipse: <a href="https://eclipse.org/"><img src="https://eclipse.org/eclipse.org-common/themes/solstice/public/images/logo/eclipse-426x100.png" alt="Eclipse" height="30" /></a>
* Lucene: <a href="http://lucene.apache.org/"><img src="http://lucene.apache.org/images/lucene_logo_green_300.png" alt="Lucene" height="30"/></a>
* Maven: <a href="https://maven.apache.org/"><img src="https://maven.apache.org/images/maven-logo-black-on-white.png" alt="Maven" height="30" /></a>
* Yourkit: <a href="http://www.yourkit.com"><img src="https://www.yourkit.com/images/yklogo.png" alt="Yourkit" height="30"/></a>
