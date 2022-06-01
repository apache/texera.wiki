# Synopsis

Texera is a system to support collaborative, ML-centric data analytics as a cloud-based service using GUI-based workflows.  It supports scalable computation with a parallel backend engine, and enables advanced AI/ML techniques.  "Collaboration" is a key focus, and we want to enable an experience similar to existing services such as Google Docs, but for data analytics, especially for people with different backgrounds, including IT developers and domain scientists with limited programming background. 

# Motivation

* Many data analysts need to spend a significant amount of effort on low-level computation to do data wrangling and preparation, and want to use latest AI/ML techniques. These tasks are especially tough for non-IT users. 

* Many workflow-based analysis systems are not parallel, making them not capable of dealing with big data sets. 

* Cloud-based services and technologies have emerged and advanced significantly in the past decade. Emerging browser-based techniques make it possible to develop powerful browser-based interfaces, which also benefit from high-speed networks.

* Existing big data systems support little interaction during the execution of a long running job, making them hard to manage once they are started.
 

# Goals

* Provide data analytics as cloud services;
* Provide a browser-based GUI to form a workflow without writing code;
* Allow non-IT people to do data analytics;
* Support collaborative data analytics;
* Allow users to interact with the execution of a job;
* Support huge volumes of data efficiently.

# Sample Workflow Plan

The following is a workflow formulated using the Texera GUI in a Web browser, which consists of operators such as regex search, sentiment analysis, user-defined function (UDF) in Python, and visualization.

![Sample Texera Workflow](https://user-images.githubusercontent.com/12926365/171457625-58c06099-b974-46b4-a030-a53344e31bdd.png)
sp=sharing)

![Texera GUI Query Plan](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/pub?w=931&h=361)

[Diagram Source](https://docs.google.com/drawings/d/1v58nQgdSbeuzrpS3C5BZ2N_mwNHRMGWHeaMUedmXr8o/edit?u


Check this [video](https://www.youtube.com/watch?v=NXfynBUwdVg) to see Texera in action!  (Texera was formally known as "TextDB" before August 28, 2017.)

# System Architecture

![Texera architecture](https://docs.google.com/drawings/d/e/2PACX-1vRMo8Tpft38snh5KhQ62P1_7lD_W-3o1pk7xp3RoAEtNmt5k9ang7DxsDvrB0FZAhIlvn8IumMGDmR_/pub?w=576&h=768)

[Diagram Source](https://docs.google.com/drawings/d/1laR-zKGGUScnqFXGAZyaP-7A_SHlfunMLyjKon59XX8/edit?usp=sharing)

# Getting Started

* For users, visit [Guide to Use Texera](https://github.com/Texera/texera/wiki/Getting-Started).
* For developers, visit [Guide to Develop Texera](https://github.com/Texera/texera/wiki/Guide-for-Developers).


# Acknowledgements

This project is supported by the <a href="http://www.nsf.gov">National Science Foundation<img src="https://www.nsf.gov/images/logos/NSF_4-Color_bitmap_Logo.png" alt="NSF" height="30"/></a> under the awards [III 1745673](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1745673), [III 2107150](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2107150), AWS Research Credits, and Google Cloud Platform Education Programs.

