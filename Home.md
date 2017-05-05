# Synopsis

TextDB is a data-analysis system to support declarative and GUI-based text processing.  

# Motivation and Goal

Many text analysts need to spend a significant amount of effort on low-level computation such as keyword search, regular expressions, dictionary-based matching, and natural language processing (NLP).  They can also face the long running time and lack of debugging tools, and need to re-run the program after making just some minor changes.

Our goal:

* Modularize common computation as basic operators (view them as legos);
* Provide a GUI for developers to form a workflow plan declaratively without writing code;
* Allow developers to debug the plan by pausing/resuming its execution, exploring and tracing intermediate results;
* Support indexing whatever possible to improve performance;
* Allow other packages in various languages (e.g., Python, R) to be wrapped and integrated;
* Support text analytics as a Web-based service.

The vision is to free developers from low-level computation so that they can focus on their main business logic. Our current focus is information extraction, and will broaden the scope to other domains.

# Sample GUI Plan

The following figure is a plan formulated using the TextDB GUI.  It consists of a workflow of basic operators, such as keyword search, regex, NLP, and join, to extract Zika-related information from a collection of news articles.

![TextDB GUI Query Plan](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/pub?w=931&h=361)

[Diagram Source](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/edit?usp=sharing)

Check a [video](https://github.com/TextDB/textdb/wiki/Video) to see TextDB in action!

# System Architecture

![TextDB architecture](https://docs.google.com/drawings/d/1XeI8x10F5a37YXakTjCh5TyGwO_qqF67tGCipl_25-U/pub?h=450)

[Diagram Source](https://docs.google.com/drawings/d/1XeI8x10F5a37YXakTjCh5TyGwO_qqF67tGCipl_25-U/edit?usp=sharing)


# Query Lifecycle

![Query Execution Flow](https://docs.google.com/drawings/d/e/2PACX-1vSyBYv8el98ngXZZZO-XOy5De_l7hTaZ8rriktMVYReql7TYuktDbmmUGFp-SbqaYu3K68TAKy4_met/pub?w=493&h=517)  

[Diagram Source](https://docs.google.com/drawings/d/1s2tn6_G6gXDzK08ZwBPIZ6nni6mwLB1bpCQhZRL5X_E/edit?usp=sharing)

# Getting Started

* For users, visit [Guide to Use TextDB](https://github.com/TextDB/textdb/wiki/Using-TextDB).
* For developers, visit [Guide to Develop TextDB](https://github.com/TextDB/textdb/wiki/Guide-to-Develop-TextDB).

# Development Tools

* Eclipse: <a href="https://eclipse.org/"><img src="https://eclipse.org/eclipse.org-common/themes/solstice/public/images/logo/eclipse-426x100.png" alt="Eclipse" height="30" /></a>
* Lucene: <a href="http://lucene.apache.org/"><img src="http://lucene.apache.org/images/lucene_logo_green_300.png" alt="Lucene" height="30"/></a>
* Maven: <a href="https://maven.apache.org/"><img src="https://maven.apache.org/images/maven-logo-black-on-white.png" alt="Maven" height="30" /></a>
* Yourkit: <a href="http://www.yourkit.com"><img src="https://www.yourkit.com/images/yklogo.png" alt="Yourkit" height="30"/></a>
