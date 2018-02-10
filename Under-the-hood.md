We have two main NLU modules

## Intent classifier module
It uses scikit learn SVM for text classification and uses NLTK for preprocessing and feature extraction.

Following preprocessing tasks are performed for the classification,
- Tokenizing
-  stopwords removal
-  Stemming
-  Lemmatizing

## NER module
NER module uses PyCRF suite for Named Entity Recognition.
It takes following features,
- POS tags
- Word order
- Word position in the sentence