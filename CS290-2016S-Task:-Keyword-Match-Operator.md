Authors: Akshay Jain(akshaybetala@gmail.com, Prakul Agarwal(prakula.iiita@gmail.com)
Reviewers:

Lucene already provides basic functionality for performing a keyword search. We plan to create to two operator at the top of this feature.

**Operator 1: Create a operator perform a semantic search instead of just the keyword search.**  
An important problem in the text analysis is to perform a semantic search. One way to achieve this it the query expansion. 

The first step is the go the mapping of Synonyms/Similar Words. We propose using Word2Vec for this.

**Word2Vec:**  
Word2vec is a group of related models that are used to produce so-called word embeddings. These models are shallow, two-layer neural networks, that are trained to reconstruct linguistic contexts of words: the network is shown a word, and must guess which words occurred in adjacent positions in an input text. The order of the remaining words is not important (bag-of-words assumption).After training, word2vec models can be used to map each word to a vector of typically several hundred elements, which represent that word's relation to other words. This vector is the neural network's hidden layer. Word2vec relies on either skip-grams or continuous bag of words (CBOW) to create neural word embeddings.

![](https://silvrback.s3.amazonaws.com/uploads/60a81cd5-5189-4550-9709-523b3feef3d1/sentiment_01_large.png)

These word vectors now capture the context of surrounding words. This can be seen by using basic algebra to find word relations (i.e. “king” – “man” + “woman” = “queen”).

**Approach:**  
i)  Train the model or use a pre-trained model, and use it the get the embedding of the tokens.  
ii) Perform a K-nearest neighbor to get neighbors of all the the token and maintain a dictionary of the mapping.  
iii)Pass this is dictionary to Lucene, which automatically appends the query with the words in the dictonary.  

**Operator 2:Document Similarity**  
Another very important feature in test analysis is given a document, find all the similar documents.

**Existing Approach in Lucene:**  
Given a Lucene document, the MoreLikeThis instance loops over the field names that are specified as parameter and retrieves a term vector for each of the fields in the document being analyzed. A term vector is a data structure that holds a list of all the words that were in the field and the number of times each word was used.

Next method throws out words in the vector if they don’t occur enough times (based on setMinTermFreq) and then it calculates the Inverse Document Frequency. Based on tf-idf score is calculated for each term in the vector and then this vector is used for generating similarity query, with each term being boosted by its score.
[MoreLikeThis](https://cwiki.apache.org/confluence/display/solr/MoreLikeThis)



**Doc2Vec**
Doc2Vec tries to take the idea of Word2Vec and extend it to perform with documents.Doc2Vec that represents not only words, but entire sentences and documents. 