**===Overview===**


AlchemyAPI provides a service that enables us to send data to their server and get returned results.
It does not allow us to send our own queries and search for corresponding records based on the queries. It's similar to StanfordNLP.


***


**AlchemyLanguage**: https://alchemy-language-demo.mybluemix.net


AlchemyLanguage is a collection of text analysis functions that derive semantic information from your content. You can input text, HTML, or a public URL and leverage sophisticated natural language processing techniques to get a quick high-level understanding of your content and obtain detailed insights such as directional sentiment from entity to object.


***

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


Before using the API, you have to make sure you have:


1. installed Python (version 3.0 or later)

2. installed request module (Enter the following command in command line)

   ```pip3.4 install requests``` / ```python3.4 -m pip install``` (Simply change 3.4 to version you are using if you are using version other than 3.4)
   
   If you don't have pip installed, you can read this installation guide and install pip: http://docs.python-guide.org/en/latest/starting/installation/
   


**Instructions**

Adapted from: http://www.alchemyapi.com/developers/getting-started-guide/using-alchemyapi-with-python#config-sdk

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
```python alchemyapi.py YOUR_API_KEY```


4) Run the example
```python example.py```
After typing the commands above, you should be able to see the sample format and outputs of the different functions.
![](http://www.alchemyapi.com/sites/default/files/python-sdk-example-output.png)


5) Write your own program
You can create a new .py file and start to write your own program using AlchemyAPI tools.
Be sure to create the API object before calling those methods.

```
from alchemyapi import AlchemyAPI

alchemyapi = AlchemyAPI()
```



**===Features Provided===**


I only included information about the function that I used in my pull request.
More functions can be found here: http://www.ibm.com/watson/developercloud/doc/alchemylanguage/



**Concepts** - identifies concepts with which the input text is associated, based on other concepts and entities that are present in that text. Concept-related API functions understand how concepts relate, and can identify concepts that are not directly referenced in the text. For example, if an article mentions CERN and the Higgs boson, the Concepts API functions will identify Large Hadron Collider as a concept even if that term is not mentioned explicitly in the page. Concept tagging enables higher level analysis of input content than just basic keyword identification.


**Entities** - returns items such as persons, places, and organizations that are present in the input text. Entity extraction adds semantic knowledge to content to help understand the subject and context of the text that is being analyzed. The entity extraction techniques used by the AlchemyLanguage service are based on sophisticated statistical algorithms and natural language processing technology, and are unique in the industry with their support for multilingual analysis, context-sensitive disambiguation, and quotations extraction. You can specify a custom model in your request to identify a custom set of entity types in your content, enabling domain-specific entity extraction.


**Keywords** - important topics in your content that are typically used when indexing data, generating tag clouds, or when searching. The AlchemyLanguage service automatically identifies supported languages (see the next bullet) in your input content, and then identifies and ranks keywords in that content. Sentiment can also be associated with each keyword by using the AlchemyLanguage sentiment analysis capabilities.


**Language** - detects the natural language in which input text, HTML, or web-based content is written. Language identification functions can identify English, German, French, Italian, Portuguese, Russian, Spanish and Swedish. These functions enable applications to categorize or filter content based on the language in which it was written.
Microformats - processes microformat information that is included in the HTML of some webpages to add semantic information and to enable easier scanning and processing of those pages by software. The information extracted from web pages by the Microformats method can be used for tasks such as webpage categorization and content discovery.