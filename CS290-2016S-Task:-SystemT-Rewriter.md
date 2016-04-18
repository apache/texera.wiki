**Authors:** Qing Tang (qingt AT uci dot edu), Jinggang Diao Flavio Bayer

**Reviewers:**


Progress:

![](https://drive.google.com/drive/u/1/my-drive)
4/17: We have completed a simple parser model, codes will be uploaded before Monday lecture. I am trying to figure out a way to manage the relationship between each view at this time. During weekends, I downloaded and unzipped JavaCC files to my computer, but I failed to do setup of JavaCC for me (Qing). I have tried many ways to move the files to my home PATH, I will discuss the issues with Jinggang and Flavio to find if we can solve and learn some basic examples using JavaCC. Besides, I am trying to get familiar with OperatorGraph.
 
4/11: https://docs.google.com/presentation/d/1RAxF3ZyBCPOwrOvOqM5iQhJCnjw2iLVKg1qiyviT_UA/edit#slide=id.p

[SystemT](http://researcher.watson.ibm.com/researcher/view_group.php?id=1264) is a software package developed by IBM to support powerful information extraction.

The purpose of this task is to write a parser for the SystemT language so that we can translate a SystemT query to a query that can be answered efficiently by our TextDB system that utilize its available indexing and query-processing capabilities.

**Resources:** 

* SystemT is available externally as BigInsights Text Analytics. You can get a copy of BigInsights from the following link: [http://www-01.ibm.com/support/docview.wss?uid=swg24040517](http://www-01.ibm.com/support/docview.wss?uid=swg24040517).

* The full specification of AQL can be found at [http://www.ibm.com/support/knowledgecenter/SSPT3X_4.0.0/com.ibm.swg.im.infosphere.biginsights.aqlref.doc/doc/aql-overview.html](http://www.ibm.com/support/knowledgecenter/SSPT3X_4.0.0/com.ibm.swg.im.infosphere.biginsights.aqlref.doc/doc/aql-overview.html).

* For students who are interested in building extractors via UI, via BlueMix as instructed here: http://researcher.watson.ibm.com/researcher/view_group_subpage.php?id=6335

* SystemT is a proprietary product of IBM.  With the kind support from our IBM colleagues, we can access it for education purposes. If you want to access the package, please contact the instructor (Prof. Chen Li).