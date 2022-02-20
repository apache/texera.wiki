# Synopsis

Texera is a system to support collaborative data analytics as a cloud-based service using GUI-based workflows.  It supports scalable computation with a parallel backend engine, and enables advanced AI/ML techniques.  "Collaboration" a key focus, and we want to enable an experience similar to existing services such as Google Docs, but for data analytics. 

# Motivation

 * Many data analysts need to spend a significant amount of effort on low-level computation to do data manipulation and preparation, and want to use latest AI/ML techniques. These tasks are especially tough for non-IT community due to their lack of IT background. 

* Many workflow-based analysis systems are not scalable. They are mostly software systems that run on a single machine and their architecture doesn't support huge amounts of data. Also, the existing systems support little or no interaction during the execution of the workflow. They face the long running time and lack of debugging tools, and need to re-run the program after making just some minor changes.
 
 * Cloud-based services and technologies have emerged and advanced significantly in the past decade. Emerging browser-based techniques make it possible to develop powerful browser-based interfaces, which also benefit from high-speed networks.

# Goals

* Provide data analytics as cloud services;
* Provide a browser-based GUI to form a workflow without writing code;
* Allow non-IT people to do data analytics;
* Support sharing for productive collaboration;
* Allow users to interact with the execution of a workflow by debugging;
* Support huge volumes of data efficiently.

# Sample Workflow Plan

The following is a workflow formulated using the Texera GUI in a Web browser.  It consists of a workflow of basic operators, such as keyword search, sentiment analysis, and NLP.

![Texera GUI Query Plan](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/pub?w=931&h=361)

[Diagram Source](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/edit?usp=sharing)

Check this [video](https://www.youtube.com/watch?v=NXfynBUwdVg) to see Texera in action!  (Texera was formally known as "TextDB" before August 28, 2017.)

# System Architecture

![Texera architecture](https://docs.google.com/drawings/d/e/2PACX-1vRMo8Tpft38snh5KhQ62P1_7lD_W-3o1pk7xp3RoAEtNmt5k9ang7DxsDvrB0FZAhIlvn8IumMGDmR_/pub?w=576&h=768)

[Diagram Source](https://docs.google.com/drawings/d/1laR-zKGGUScnqFXGAZyaP-7A_SHlfunMLyjKon59XX8/edit?usp=sharing)

# Getting Started

* For users, visit [Guide to Use Texera](https://github.com/Texera/texera/wiki/Getting-Started).
* For developers, visit [Guide to Develop Texera](https://github.com/Texera/texera/wiki/Guide-for-Developers).

# Development Tools

* Eclipse: <a href="https://eclipse.org/"><img src="https://eclipse.org/eclipse.org-common/themes/solstice/public/images/logo/eclipse-426x100.png" alt="Eclipse" height="30" /></a>
* Lucene: <a href="http://lucene.apache.org/"><img src="http://lucene.apache.org/images/lucene_logo_green_300.png" alt="Lucene" height="30"/></a>
* Maven: <a href="https://maven.apache.org/"><img src="https://maven.apache.org/images/maven-logo-black-on-white.png" alt="Maven" height="30" /></a>
* [Yourkit](https://www.yourkit.com/): <a href="http://www.yourkit.com"><img src="https://www.yourkit.com/images/yklogo.png" alt="Yourkit" height="30"/></a>

# Acknowledgements

This project is supported by the <a href="http://www.nsf.gov">National Science Foundation<img src="https://www.nsf.gov/images/logos/NSF_4-Color_bitmap_Logo.png" alt="NSF" height="30"/></a> under the awards [III 1745673](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1745673), [III 2107150](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2107150), AWS Research Credits, and Google Cloud Platform Education Programs.

