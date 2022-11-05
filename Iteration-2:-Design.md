# Iteration 2: Design

## 1. Team Info:

### Team Name:
#### Facebook Sentiment Analysis

### Team Members:
* **Joshua Ritter**
* **Alessandro Rodrigue**
* **Erick De La Rosa Campos**

## 2. Vision Statement

A tool that searches for keywords in Facebook posts and comments and performs sentiment analysis on text data extracted from the user feed(s). The user of the application selects filters from a list of companies and a list of keywords and then requests text data from the Facebook feeds of those companies' profiles. The request is carried out with a button press that sends an API call for authorization and then the application begins extracting the text data. Once the text is extracted from the Facebook users' (the companies) feeds, sentiment analysis is performed on the text. The user can then sort the results by keyword, user/company name, date/time, and/or general sentiment toward a given powertrain.
***


## 3. Feature List
* Easy to use UI presents user with filters; options for companies and keywords to select from.
* Gathering information based on keywords and company.
* Performing sentiment analysis on extracted text data.
* Sorting of data gathered.

## 4. UML Use Case Diagram
![UML drawio](https://user-images.githubusercontent.com/50445055/195932799-e30c0405-6bc5-4d75-ba37-e8bc802b0c79.png)

## 5. UI Sketches
![Sketchy_UI](https://user-images.githubusercontent.com/50445055/195934311-ecf92b19-5c96-4d9b-8783-f8cc3eec1727.png)

## 6. Key use-cases
* Searching for a company/keywords:
* User selects companies and keywords and presses a button to get a request. The application sends a warning to the user showing amount of requests left since Facebook only allows for 200 * Number of users calls per hour. User will then either accept or decline and the data will be dumped to them.
* Sentiment Analysis
* Runs sentiment analysis on text data extracted from posts and comments using the NLTK python library.
* Sorting Data
* Sorting feedback data from sentiment analysis. Can be sorted by keyword, user/company name, date/time, and/or general sentiment.

## 7. Sequence Diagrams:
![Sequence_Diagram drawio](https://user-images.githubusercontent.com/50445055/195959691-e893dc86-9dfb-40fe-83af-524f375c65eb.png)


## 8. Architecture
* Facebook's Graph API accessed through facebook python library.
* NLTK library for sentiment analysis.

## 9. Timeline
![Project_Timeline](https://user-images.githubusercontent.com/50445055/200101220-21c80470-c93a-4cbe-a490-77cfbfc167e2.png)

