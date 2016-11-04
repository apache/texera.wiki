**AlchemyLanguage**: https://alchemy-language-demo.mybluemix.net

AlchemyLanguage is a collection of text analysis functions that derive semantic information from your content. You can input text, HTML, or a public URL and leverage sophisticated natural language processing techniques to get a quick high-level understanding of your content and obtain detailed insights such as directional sentiment from entity to object.

**===How to use===**

_PART 1 : Online DEMO_

Tutorial: http://www.ibm.com/watson/developercloud/doc/alchemylanguage/tutorials.shtml

You can do the search by copying the body of text to the box, or copy the URL of the website.
<img width="978" alt="screen shot 2016-10-14 at 10 50 02 am" src="https://cloud.githubusercontent.com/assets/12639190/19397296/197015cc-91fc-11e6-8ff2-a020be5bc275.png">

Then select either public or custom model ("public" is trained with English websites and News content/ "custom" is trained on traffic incident reports), and click on " Analyze", the system will show you the results.

AlchemyLangugae uses entities, keywords, concepts, taxonomy, document emotion, targeted emotion, document sentiment, targeted sentiment, typed relations, relations to display the results in different ways, and title, authors, publication date, language, text extraction and feeds are for URL analysis only.

Results are displayed in JSON format.

------------------------
PART 2: Using Python

1) Get your API key
* Register an account on IBM Bluemix and go to the Catalog, and find Watson under Services.
* Click into AlchemyAPI and create an instance by clicking on "create" button at the right bottom.
* Go to your dashboard and find AlchemyAPI under Services. Click on it.
* Go to "Service Credentials" section and create a new credential. You will see a new credential that you created under "Service Credentials". Click on "View Credentials".
* Copy or write down your API key.


2) Clone Python SDK from GitHub
* Go to the github page of alchemyapi_python: https://github.com/alchemyapi/alchemyapi_python
* Clone the project


3) Configure the Python SDK to use your API Key
Be sure to run the following command before you use this tool. YOUR_API_KEY is the key that you copied from step 1.
_python alchemyapi.py YOUR_API_KEY_


4) Run the example
_python example.py_
After typing the commands above, you should be able to see the sample format and outputs of the different functions.
![](http://www.alchemyapi.com/sites/default/files/python-sdk-example-output.png)

---Similar methods---
Keywords: Determines important keywords in the text, ranks them by relevance, and optionally detects the sentiment of each keyword.

Entities: Extracts people, companies, organizations, cities, geographic features, and other entities from your content, and optionally detects the sentiment of each entity.

Concepts: Identifies general concepts that aren’t necessarily directly referenced in the text. For example, analysis of an article about BMW, Audi, and Porsche is likely to return the "Automotive industry" concept.