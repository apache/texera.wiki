# Synopsis

Texera is a system to support text analytics as a Web-based service by using declarative GUI-based workflows. 

# Motivation

 * Many text analysts need to spend a significant amount of effort on low-level computation such as keyword search, regular expressions, dictionary-based matching, and natural language processing (NLP).  They can also face the long running time and lack of debugging tools, and need to re-run the program after making just some minor changes. 
 * At the same time, cloud-based services and technologies have emerged and advanced significantly in the past decade. 

# Goals

* Provide text analytics as cloud services so users do not need to download software and do periodic updates and patches. Plus sharing becomes much easier;
* Provide a browser-based GUI for developers to form a workflow plan declaratively without writing code;
* Allow non-IT people to do text anlytics.
* Increase productivity of text analytics.

# Sample Workflow Plan

The following is a workflow formulated using the Texera GUI in a Web browser.  It consists of a workflow of basic operators, such as keyword search, sentiment analysis, and NLP.

![Texera GUI Query Plan](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/pub?w=931&h=361)

[Diagram Source](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/edit?usp=sharing)

Check this [video](https://www.youtube.com/watch?v=67RY2S0pE-o) to see Texera in action!  (Texera was formally known as "TextDB" before August 28, 2017.)

# System Architecture

![Texera architecture](https://docs.google.com/drawings/d/1XeI8x10F5a37YXakTjCh5TyGwO_qqF67tGCipl_25-U/pub?h=450)

[Diagram Source](https://docs.google.com/drawings/d/1XeI8x10F5a37YXakTjCh5TyGwO_qqF67tGCipl_25-U/edit?usp=sharing)

# Query Lifecycle

![Query Execution Flow](https://docs.google.com/drawings/d/e/2PACX-1vSyBYv8el98ngXZZZO-XOy5De_l7hTaZ8rriktMVYReql7TYuktDbmmUGFp-SbqaYu3K68TAKy4_met/pub?w=493&h=517)  

[Diagram Source](https://docs.google.com/drawings/d/1s2tn6_G6gXDzK08ZwBPIZ6nni6mwLB1bpCQhZRL5X_E/edit?usp=sharing)

# Getting Started

* For users, visit [Guide to Use Texera](https://github.com/Texera/texera/wiki/Using-Texera).
* For developers, visit [Guide to Develop Texera](https://github.com/Texera/texera/wiki/Guide-to-Develop-Texera).

# Development Tools

* Eclipse: <a href="https://eclipse.org/"><img src="https://eclipse.org/eclipse.org-common/themes/solstice/public/images/logo/eclipse-426x100.png" alt="Eclipse" height="30" /></a>
* Lucene: <a href="http://lucene.apache.org/"><img src="http://lucene.apache.org/images/lucene_logo_green_300.png" alt="Lucene" height="30"/></a>
* Maven: <a href="https://maven.apache.org/"><img src="https://maven.apache.org/images/maven-logo-black-on-white.png" alt="Maven" height="30" /></a>
* [Yourkit](https://www.yourkit.com/): <a href="http://www.yourkit.com"><img src="https://www.yourkit.com/images/yklogo.png" alt="Yourkit" height="30"/></a>

# Acknowledgements

This project is supported by the <a href="http://www.nsf.gov">National Science Foundation<img src="https://www.nsf.gov/images/logos/NSF_4-Color_bitmap_Logo.png" alt="NSF" height="30"/></a> under the grant [III 1745673](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1745673).

