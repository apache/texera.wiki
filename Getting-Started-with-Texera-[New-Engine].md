Following are detailed instructions to analyze data from a csv file using Texera system. We will be calculating the average sales per Item-type for Europe from the [Country Sales Data](https://github.com/Texera/texera/files/5610224/CountrySalesData.csv.txt). The sales data has been downloaded from eforexcel.com and has 100 rows of data.

In particular we will be creating a workflow on Texera Web UI to - 1) reading data out of the file, 2) filtering relevant data using a keyword search, 3) doing the aggregation.

1. Read Data - Drag and drop the CSV File Scan operator from the Source operator type, onto the canvas. On the right hand side, the Properties Editor Panel for the CSV File Scan operator appears. Fill in the absolute file path of the downloaded Sales Data file on your system. The delimiter has been set to , by default for the user's ease. Check the header option to tell the system that the file has a header row at the top. At this point, your canvas looks like below.
![](https://user-images.githubusercontent.com/3867317/100490656-bea95a80-30d1-11eb-82e0-961ae4db07b6.png)

2. Filter Relevant Data - Add a Regular Expression operator from the Search operator type and add it next to the CSV File Scan operator. The two operators should get connected automatically. If not, please connect them. The connection signifies flow of data from the CSV File Scan operator to Regular Experssion operator.

Now, let's edit the properties of the Regular Expression operator using the panel on the right. Set the data column on which you want to perform search, as the Attribute. The Regex property is the expression that you want to search. For our sales data analysis task, Attribute is Region and Regex is Europe. Check the Case Insensitive box for a case insensitive 

![](https://user-images.githubusercontent.com/3867317/100490811-578ca580-30d3-11eb-8209-65c25329686c.png)

3. Aggregation - Add an Aggregate operator from the Utilities type and connect it to the Regular Expression operator. On the properties panel for the Aggregate operator, set the Aggregation Function to average. The data column to be averaged is Units Sold and is set in the Attribute property. We are doing the averaging per item-type. Hence, click the + under Group By Keys and select Item Type from the drop down. The canvas looks like below.

![](https://user-images.githubusercontent.com/3867317/100490904-50b26280-30d4-11eb-8967-8e1db1957d03.png)

Lastly, add a View Results operator from the View Results type and the end of the workflow. Notice that the Run button now is enabled. Click it to Run the worklow. The results appear at the bottom.

![](https://user-images.githubusercontent.com/3867317/100490931-9a02b200-30d4-11eb-898b-25f60f1c8aa7.png)