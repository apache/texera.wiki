# Synopsis

Texera is a system to support big text analytics as a Web-based service by using declarative GUI-based interactive workflows. 

# Motivation

 * Many text analysts need to spend a significant amount of effort on low-level computation such as keyword search, regular expressions and dictionary-based matching.  and natural language processing (NLP). There are new ML and NLP algorithms and packages available for text analysis, resulting in a higher demand
for analysts to use these techniques in their domain. These tasks are especially tough for non-IT community due to their lack of IT background, limited programming skills, and no knowledge to set up and maintain a computing infrastructure for large-scale text analytics. 

* The available workflow based analysis systems are not scalable. They are mostly softwares that run on a single machine and their architecture doesn't support huge data. Also, the existing systems support little or no interaction during the execution of the workflow. They face the long running time and lack of debugging tools, and need to re-run the program after making just some minor changes. 
 * Cloud-based services and technologies have emerged and advanced significantly in the past decade. Emerging browser-based techniques including Javascript and its libraries such as Angular and JQuery make it possible to develop powerful browser-based interfaces, which also benefit from high-speed networks.

# Goals

* Provide text analytics as cloud services so users do not need to download software and do periodic updates and patches. Plus sharing becomes much easier;
* Provide a browser-based GUI for developers to form a workflow plan declaratively without writing code;
* Allow non-IT people to do text anlytics.
* Increase productivity of text analytics.
* Support huge volumes of data efficiently.
* Allow users to interact with the workflow, pause/resume and debug it during the execution.

# Sample Workflow Plan

The following is a workflow formulated using the Texera GUI in a Web browser.  It consists of a workflow of basic operators, such as keyword search, sentiment analysis, and NLP.

![Texera GUI Query Plan](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/pub?w=931&h=361)

[Diagram Source](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/edit?usp=sharing)

Check this [video](https://www.youtube.com/watch?v=67RY2S0pE-o) to see Texera in action!  (Texera was formally known as "TextDB" before August 28, 2017.)

# System Architecture

![Texera architecture](https://docs.google.com/drawings/d/e/2PACX-1vRMo8Tpft38snh5KhQ62P1_7lD_W-3o1pk7xp3RoAEtNmt5k9ang7DxsDvrB0FZAhIlvn8IumMGDmR_/pub?w=576&h=768)

[Diagram Source](https://docs.google.com/drawings/d/1laR-zKGGUScnqFXGAZyaP-7A_SHlfunMLyjKon59XX8/edit?usp=sharing)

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

