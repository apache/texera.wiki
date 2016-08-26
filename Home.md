
The goal of the TextDB project is to develop a text-centric data-management system to store, index, query, and analyze large amounts of text data.

* [CS290: "Text Analytics in the Big Data Era", Spring 2016, UC Irvine](https://github.com/chenlica/textdb/wiki/CS290-Spring-2016)
* [Prof. Chen Li's Talk at IBM Almaden, July 21, 2016](https://docs.google.com/presentation/d/1hidPB6ubWjfVe_wYolDz22etyNz8zQXxYhPicRtTpVo/edit#slide=id.p)
* [Prof. Chen Li's Talk at a UCI CALIT2 SURF-IoT Seminar, August 2, 2016, on using TextDB to analyze Zika data](https://docs.google.com/presentation/d/1Kt8eFyuVRt_VnOpXdW-HQkpRzc4Qhxnm6x4EpvmF4X0/edit#slide=id.p)
* [Zuozhi Wang's Presentation at UCI CALIT2 SURF-IoT Final Symposium, August 25, 2016, on extracting Zika virus case reports using TextDB]
(https://drive.google.com/open?id=14OPXRjZYqH3G-3iwmeoaqVs9KR4QrOjPOTSWPq3Sp9Y)

![TextDB architecture](https://docs.google.com/drawings/d/1XeI8x10F5a37YXakTjCh5TyGwO_qqF67tGCipl_25-U/pub?h=450)
[Diagram Source](https://docs.google.com/drawings/d/1XeI8x10F5a37YXakTjCh5TyGwO_qqF67tGCipl_25-U/edit?usp=sharing)


**Features:**
* Disk-based storage of text documents
* Keyword search
* Index-based regex evaluation
* Index-based dictionary lookups
* Index-based fuzzy search
* Query processor
* Library
* Use Lucene for document storage, indexing, and query processing

**Optional Features:**
* Declarative query language "TextQL"
* Results persistent in a DB for future queries
* Use an embedded DB ([Derby](https://db.apache.org/derby/)) to store query results
