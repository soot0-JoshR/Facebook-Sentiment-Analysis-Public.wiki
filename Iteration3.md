# Iteration 3: RAD and First Implementation

## Team Info

   ***Team Name:*** Facebook Sentiment Analysis
   
   ***Team Members:*** Joshua Ritter, Alessandro Rodriguez, Erick De La Rosa Campos

## 1. Introduction

### i. Purpose of the system
   A tool analyzing text from Facebook posts and determining sentiment for any alternative powertrains mentioned.
### ii. Scope of the system
   The Facebook pages of a list of companies provided by the client.
### iii. Objectives and success criteria

### iv. Definitions, acronyms, and abbreviations
* ##### sentiment analysis - The use of computers to process natural language in an attempt to identify and extract information about the writer's affective state. (https://en.wiktionary.org/wiki/sentiment_analysis)
* ##### nltk - A python library for natural language processing, stands for "natural language toolkit" (https://www.nltk.org/)
* ##### VADER - Valence Aware Dictionary for Sentiment Reasoning. A rule-based model for sentiment analysis. (https://www.nltk.org/_modules/nltk/sentiment/vader.html)
* ##### transformers - A python library for using machine learning models with PyTorch (in this case). (https://pypi.org/project/transformers/)
* ##### BERT - Bidirectional Encoder Representations from Transformers. A natural language processing model. (https://huggingface.co/docs/transformers/model_doc/bert)
   
### 3. Feature List
   - Gather information based on keywords
   - Get keywords straight from a file in order to add more in the future
   - Sorting of data gathered
   - UI for easy access

### 4. UML Use Case Diagram
![image](https://github.com/soot0-JoshR/Facebook-Sentiment-Analysis/blob/main/images/UML.drawio.png)

### 5. UI Sketches

  ![image](https://github.com/soot0-JoshR/Facebook-Sentiment-Analysis/blob/main/images/Sketchy_UI.png)
  
### 6. Key use-cases

- Searching for a company/keywords:
  - User selects companies and keywords and presses a button to get a request. Application sends warning to user
    showing amount of requests left since Facebook only allows for 200 * Number of users calls per hour. User will then either accept or decline
    and the data will be dumped to them.
- Sentiment Analysis
  - Runs sentiment analysis on text data extracted from posts and comments using the NLTK python library.
- Sorting Data
  - Sorting feedback data from sentiment analysis. Can be sorted by keyword, user/company name, date/time, and/or general sentiment.

### 7. Architecture

   Facebook's Graph API. PycURL for accesing Facebook's API. Python NLTK library for sentiment analysis.