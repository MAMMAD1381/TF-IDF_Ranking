# TF-IDF Ranking Project

This project represents the process of computing TF-IDF and ranking documents based on their similarity. The notebook uses Python libraries such as `BeautifulSoup` for web scraping, `nltk` for natural language processing, and `scikit-learn` for computing TF-IDF and cosine similarity.

## Table of Contents

1. [Introduction](#introduction)
2. [Setup](#setup)
3. [Project Structure](#project-structure)
4. [Usage](#usage)
5. [Results](#results)
6. [Dependencies](#dependencies)
7. [Important Functions](#important-functions)

## Introduction

This notebook's tasks:
1. Imports necessary libraries for text processing and TF-IDF computation.
2. Loads the project path .
3. Preprocesses the text data by removing stopwords and applying stemming.
4. Computes the TF-IDF matrix for the given documents.
5. Calculates cosine similarity to rank the documents.

## Setup

To run this notebook, we have used the following:
- Python 3.x
- Jupyter Notebook or Google Colab
- Necessary libraries (see Dependencies section)

## Project Structure

Our notebook is organized into the following sections:

1. **Imports**: Imports necessary libraries.
2. **Load Project Path**: Sets up the project directory.
3. **Utils**: Defines utility functions for text processing.
4. **Text Preprocessing**: Processes raw text data.
5. **TF-IDF Computation**: Computes the TF-IDF matrix.
6. **Cosine Similarity**: Calculates similarity scores and ranks documents.

### 1. Imports

In the first section in our project we import the necessary libraries:
```python
import os
from bs4 import BeautifulSoup
import nltk
from nltk.corpus import stopwords
from nltk.stem import PorterStemmer
import re
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
nltk.download('stopwords')
```
- `os`: For interacting with the operating system.
- `BeautifulSoup`: For parsing HTML and XML documents.
- `nltk`: For natural language processing tasks.
- `re`: For regular expressions.
- `TfidfVectorizer` and `cosine_similarity` from `scikit-learn`: For computing TF-IDF and cosine similarity.

### 2. Load Project Path

Now we set up the project directory:
```python
project_path = '/content/drive/MyDrive/Colab Notebooks/TF-IDF_Ranking'
```
This ensures that all file paths are relative to the project directory.

### 3. Utils

Defines utility functions for text processing.

### 4. Text Preprocessing

Processes raw text data using utility functions.

### 5. TF-IDF Computation

Computes the TF-IDF matrix for the preprocessed documents.

### 6. Cosine Similarity

Calculates cosine similarity to rank the documents.

## Usage

1. **Run the notebook**: Execute each cell in the notebook sequentially.
2. **Preprocess Text Data**: The text data is preprocessed to remove stopwords and apply stemming.
3. **Compute TF-IDF**: The TF-IDF matrix is computed for the preprocessed documents.
4. **Calculate Similarity**: Cosine similarity is calculated to rank the documents based on their relevance.

## Results

The notebook outputs the ranked list of documents based on their TF-IDF similarity scores.
### Average Precision and Recall

The average precision and recall were calculated for different queries, considering the top 10, 20, 50, 100, and 500 documents.

| Top N Documents | Average Precision | Average Recall |
|-----------------|--------------------|----------------|
| Top 10          | 0.08               | 0.09           |
| Top 20          | 0.07               | 0.15           |
| Top 50          | 0.05               | 0.24           |
| Top 100         | 0.04               | 0.33           |
| Top 500         | 0.01               | 0.51           |
### presision and recall evaluation
Precision: The percentage of retrieved documents that are relevant.
Recall: The percentage of relevant documents that are retrieved.
- Top 10 Documents:
For a small number of retrieved documents (10 documents), both Precision and Recall are relatively low. This implies that a small percentage of the retrieved documents are relevant, and a small percentage of the relevant documents have been retrieved. This might be due to the limited number of documents reviewed, reducing the chance of finding relevant ones.
- Top 20 Documents:
With the number of retrieved documents increasing to 20, Precision decreases while Recall increases. This indicates that as more documents are retrieved, more relevant documents are found, but the proportion of relevant documents to the total retrieved decreases.
- Top 50 Documents:
As the number of retrieved documents reaches 50, Precision continues to decrease and Recall increases. This trend shows that increasing the number of retrieved documents results in a higher percentage of relevant documents being retrieved, though the proportion of relevant documents to the total retrieved continues to decline.
- Top 100 Documents:
For 100 retrieved documents, Precision decreases further while Recall increases more significantly. This is consistent with the previous trends observed.
- Top 500 Documents:
In this case, Precision reaches has lowest value (0.01) while Recall reaches its highest value (0.51). This indicates that with a significant increase in the number of retrieved documents, a higher percentage of relevant documents are found, but the proportion of relevant documents to the total retrieved becomes very low because the relevance file has small number of documents.
in conclusion the precision decrease when we increase number of documents cause the relevence file has limited number of relevant document and recall increases cause فhe chance that the returned documents are relevant to the file increases. .

## Dependencies

- Python 3.x
- `nltk`
- `scikit-learn`
- `BeautifulSoup`
- `re`

install the required libraries:
```sh
pip install nltk scikit-learn beautifulsoup4
```
download the NLTK stopwords by running the following in the notebook:
```python
import nltk
nltk.download('stopwords')
```

## Important Functions

### preprocess_text

This function preprocesses the text by removing HTML tags, non-alphabetic characters, converting text to lowercase, removing stopwords, and applying stemming.

```python
def preprocess_text(text):
    text = BeautifulSoup(text, "html.parser").get_text()
    text = re.sub("[^a-zA-Z]", " ", text)
    text = text.lower()
    words = text.split()
    stop_words = set(stopwords.words("english"))
    words = [w for w in words if w not in stop_words]
    porter = PorterStemmer()
    words = [porter.stem(w) for w in words]
    return " ".join(words)
```
- **BeautifulSoup(text, "html.parser").get_text()**: Removes HTML tags from the text.
- **re.sub("[^a-zA-Z]", " ", text)**: Removes non-alphabetic characters.
- **text.lower()**: Converts text to lowercase.
- **words = text.split()**: Tokenizes the text into words.
- **stop_words = set(stopwords.words("english"))**: Defines a set of stopwords.
- **words = [w for w in words if w not in stop_words]**: Removes stopwords from the text.
- **porter = PorterStemmer()**: Initializes the Porter Stemmer.
- **words = [porter.stem(w) for w in words]**: Applies stemming to each word.
- **return " ".join(words)**: concatenate the processed words into a single string.

### compute_tfidf
TF-IDF, which stands for Term Frequency-Inverse Document Frequency, is a number that shows how important a word is in a document compared to a group of documents. It's often used in finding information and analyzing text.
This function in our code computes the TF-IDF matrix for the given documents.

- 1)Term Frequency (TF) measures how often a term shows up in a document
- 2)Inverse Document Frequency (IDF) measures how uncommon a term is throughout the entire collection of documents
- 3)TF-IDF Score: The TF-IDF score of a term in a document is found by multiplying its TF by its IDF.

```python
def compute_tfidf(documents):
    vectorizer = TfidfVectorizer()
    tfidf_matrix = vectorizer.fit_transform(documents)
    return tfidf_matrix
```
- **vectorizer = TfidfVectorizer()**: Initializes the TF-IDF Vectorizer.
- **tfidf_matrix = vectorizer.fit_transform(documents)**: Fits the vectorizer to the documents and transforms them into a TF-IDF matrix.
- **return tfidf_matrix**: Returns the TF-IDF matrix.

```python
def rank_documents(query):
  query_tfidf = process_and_vectorize_query(query)
  cosine_similarities = cosine_similarity(query_tfidf, tfidf_matrix).flatten()
  ranked_indices = cosine_similarities.argsort()[::-1]
  ranked_documents = [(list(preprocessed_documents.keys())[index], cosine_similarities[index]) for index in ranked_indices]
  return ranked_documents
```
- **query_tfidf = process_and_vectorize_query(query)**: Uses the `process_and_vectorize_query` function to preprocess the query and transform it into a TF-IDF vector.
- **cosine_similarities = cosine_similarity(query_tfidf, tfidf_matrix).flatten()**: Computes the cosine similarities between the query TF-IDF vector and the TF-IDF matrix of the documents, and flattens the result to a 1D array.
- **ranked_indices = cosine_similarities.argsort()[::-1]**: Sorts the indices of the cosine similarities in descending order(based on project task) to rank the documents from most to least similar to the query.
- **ranked_documents = [(list(preprocessed_documents.keys())[index], cosine_similarities[index]) for index in ranked_indices]**: Makes a list of tuples containing document identifiers and their corresponding similarity scores, ordered by similarity.
- **return ranked_documents**: Returns the list of ranked documents with their similarity scores.

```python
def process_and_vectorize_query(query):
  processed_query = preprocess_text(query)
  query_tfidf = vectorizer.transform([processed_query])
  return query_tfidf
```
- **processed_query = preprocess_text(query)**: Calls the `preprocess_text` function to preprocess the input query text.
- **query_tfidf = vectorizer.transform([processed_query])**: Uses the previously fitted `vectorizer` to transform the preprocessed query into a TF-IDF vector..
- **return query_tfidf**: Returns the TF-IDF vector representation of the processed query.

### calculate_cosine_similarity

This function calculates cosine similarity between the documents.

```python
def calculate_cosine_similarity(tfidf_matrix):
    cosine_similarities = cosine_similarity(tfidf_matrix)
    return cosine_similarities
```
- **cosine_similarities = cosine_similarity(tfidf_matrix)**: Computes the cosine similarity between the TF-IDF vectors.
- **return cosine_similarities**: Returns the cosine similarity matrix.

```python
def calculate_precision_recall(retrieved, relevant):
  precisions = []
  recalls = []

  for retrieved_set, relevant_set in zip(retrieved, relevant):
    if not retrieved_set:
      precision = 0.0
    else:
      precision = len(retrieved_set & relevant_set) / len(retrieved_set)

    if not relevant_set:
      recall = 0.0
    else:
      recall = len(retrieved_set & relevant_set) / len(relevant_set)

    precisions.append(precision)
    recalls.append(recall)

  return precisions, recalls
```
- **precisions = []**: Initializes an empty list to store precision values for each query.
- **recalls = []**: Initializes an empty list to store recall values for each query.
- **for retrieved_set, relevant_set in zip(retrieved, relevant)**: Iterates over pairs of retrieved and relevant document sets(one pair for each query).
-  **if block**: If the retrieved set is empty, sets precision to 0.0 since there are no relevant documents retrieved. otherwise, calculates precision as the ratio of the number of relevant documents retrieved to the total number of documents retrieved.
-  **if block**:  if the relevant set is empty, sets recall to 0.0 since there are no relevant documents to retrieve. otherwise, calculates recall as the ratio of the number of relevant documents retrieved to the total number of relevant documents.
- **precisions.append(precision)**: Appends the calculated precision for the current query to the precisions list.
- **recalls.append(recall)**: Appends the calculated recall for the current query to the recalls list.
- **return precisions, recalls**: Returns the lists of precision and recall values for all queries.

## Custome queries
We have provided these 5 queriese:
1. What research has been conducted on the interaction between shock waves and boundary layers in hypersonic flows?
2. Are there any studies exploring the influence of surface roughness on heat transfer rates in supersonic flow over blunt bodies?
3. Has there been any investigation into the impact of surface roughness on the aerodynamic performance of hypersonic vehicles?
4. What experimental or computational methods have been developed to predict the onset of boundary layer separation in high-speed flow over aerodynamic surfaces?
5. Are there any established methodologies for predicting the behavior of shock waves in transonic flow over airfoils with varying degrees of sweep angle?

and then we checked the results by the given code: 
```
ranked_docs_list = []
num_of_results = 20
for index, query in enumerate(custom_queries):
  ranked_docs = rank_documents(query)
  count = 0
  ranked_docs_list.append(set())
  for doc_id, score in ranked_docs:
    print(f'Query {index+1}: {query}')
    print(f"1st found doc: {documents[doc_id]['text']}")
    break
    print(f'query: {index + 1}, doc_id: {doc_id}')
    ranked_docs_list[index].add(doc_id)
    if count == num_of_results: break
    count += 1
  print('\n')
```
The documents related to the given queries were retrieved with a good degree of accuracy.

## Contributors
we all contributed in this project equally.

- **[Mohammad Mohammadian]** 
- **[Ghazale Chakane]** 
- **[Hiva Shahrokh]** 

