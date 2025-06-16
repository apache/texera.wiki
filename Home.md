
# Getting Started


* For users, visit [Step 1 - Guide to Use Texera](https://github.com/Texera/texera/wiki/Guide-for-how-to-use-Texera).
* For developers, visit [Step 2 - Guide to Develop Texera](https://github.com/Texera/texera/wiki/Guide-for-Developers).

***

# Implementing an Operator
Texera supports operators in Java and Python natively. Additionally, Python operators can be implemented as a Python UDF for a quick extension.
* [Step 3 - Guide to Implement a Java Native Operator](https://github.com/Texera/texera/wiki/Guide-to-Implement-a-Java-Native-Operator)
* [Step 4 - Guide to Use a Python UDF](https://github.com/Texera/texera/wiki/Guide-to-Use-a-Python-UDF)
* [Step 5 - Guide to Implement a Python Native Operator (converting from a Python UDF)](https://github.com/Texera/texera/wiki/Guide-to-Implement-a-Python-Native-Operator-(converting-from-a-Python-UDF))

***
# Contributing to the Project
* [Step 6 - Guide to Raise a Pull Request (PR)](https://github.com/Texera/texera/wiki/Guide-to-Raise-a-Pull-Request-(PR))

***
# Available Visualization Operator tasks
* Plotly, a Python graphing library, has a list of basic charts, which can be found at [Plotly Python Open Source Graphing Library Basic Charts](https://plotly.com/python/basic-charts/). By following the 6 steps, you should have enough information about implementing a new Python Native Operator and raise a PR successfully. Currently, we implemented several visualization operators for the them: Scatter Plots, Line Charts, Bar Charts (Horizontal as well), Pie Charts, Bubble Charts, Dots Plots, Filled Area Plots, Gantt Chart, Hierarchy Chart (TreeMap and Sunburst). To check the latest implemented operators, please refers to [this link](https://github.com/Texera/texera/tree/master/core/amber/src/main/scala/edu/uci/ics/texera/workflow/operators/visualization) that contains all the existing visualization operators.
