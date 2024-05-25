## Cranfield Collection Retrieval

### Overview

This Python script implements a document retrieval system. The system takes a set of queries as input and ranks the documents in the collection based on their relevance to each query by TF-IDF technique. 
The script also calculates the precision and recall for each query for different number of queries.

### Code Details

The script is divided into the following sections:
- Loading Documents: This section loads the documents from the cranfieldDocs folder.
- Preprocessing Documents: This section preprocesses the documents by removing stop words and stemming the words.
- Vectorization: This section vectorizes the documents using the TF-IDF vectorizer.
- Loading Queries: This section loads the queries from the queries.txt file.
- Ranking Documents: This section ranks the documents for each query using the cosine similarity measure.
- Loading Relevance Judgments: This section loads the relevance judgments from the relevance.txt
- 
### Custom Functions
The script uses the following custom functions:
- load_documents_from_folder(): This function loads the documents from a specified folder.
- preprocess_text(): This function preprocesses the text by removing stop words and stemming the words.
- load_queries_from_file(): This function loads the queries from a specified file.
- rank_documents(): This function ranks the documents for a given query.
- load_relevance_judgments(): This function loads the relevance judgments from a specified file.
- calculate_precision_recall(): This function calculates the precision and recall for a given set of ranked documents and relevance judgments.
### Results

The following table shows the precision and recall for each query for first 10 chosen queries:
Query 1: Precision = 0.00, Recall = 0.00
Query 2: Precision = 0.00, Recall = 0.00
Query 3: Precision = 0.00, Recall = 0.00
Query 4: Precision = 0.09, Recall = 0.06
Query 5: Precision = 0.00, Recall = 0.00
Query 6: Precision = 0.18, Recall = 0.11
Query 7: Precision = 0.36, Recall = 0.44
Query 8: Precision = 0.09, Recall = 0.25
Query 9: Precision = 0.00, Recall = 0.00
Query 10: Precision = 0.09, Recall = 0.04

file.
- Calculating Precision and Recall: This section calculates the precision and recall for each query.



### Debugging Statements

The script includes the following debugging statements:

- print(preprocessed_documents['1312']['text'])
- print('1111111111111')
- print(documents['1398']['text'])
- print('1111111111111')
- print(documents['0400']['text'])

These statements can be used to help debug the script if needed
