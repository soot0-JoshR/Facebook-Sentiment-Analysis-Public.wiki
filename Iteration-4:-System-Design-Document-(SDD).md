# 1. Introduction
### i. Purpose of the system
##### The purpose of the system is to collect data from sentiment analysis on various powertrains used by companies in the automotive industry. 
### ii. Design goals
##### Text is extracted from Facebook pages and sentiment analysis is performed on the information. Sentiment analysis is done using nltk with the VADER model and/or transformers using different BERT-based models. Data from sentiment analysis is then sorted, formatted and stored locally.
### iii. Definitions, acronyms, and abbreviations
* ##### sentiment analysis - The use of computers to process natural language in an attempt to identify and extract information about the writer's affective state. (https://en.wiktionary.org/wiki/sentiment_analysis)
* ##### nltk - A python library for natural language processing, stands for "natural language toolkit" (https://www.nltk.org/)
* ##### VADER - Valence Aware Dictionary for Sentiment Reasoning. A rule-based model for sentiment analysis. (https://www.nltk.org/_modules/nltk/sentiment/vader.html)
* ##### transformers - A python library for using machine learning models with PyTorch (in this case). (https://pypi.org/project/transformers/)
* ##### BERT - Bidirectional Encoder Representations from Transformers. A natural language processing model. (https://huggingface.co/docs/transformers/model_doc/bert)
### iv. References
### v. Overview

***

# 2. Current software architecture
Explain the existing system (if you do not have, skip).

***

# 3. Proposed software architecture
### i. Overview
### ii. Subsystem decomposition
A [UML Package Diagram](https://www.uml-diagrams.org/package-diagrams-overview.html) to depict the packages or subsystems in your system.
### iii. Hardware/software mapping
A [UML Deployment Diagram](https://www.conceptdraw.com/examples/online-shopping-hardware-software-mapping) to depict what software components are deployed on what kind of hardware components.
### iv. Persistent data management
A database model such as [Entity-Relationship Diagram](https://drawio-app.com/entity-relationship-diagrams-with-draw-io/) ([video](https://www.youtube.com/watch?v=lAtCySGDD48)) or a [NoSQL data model](https://docs.mongodb.com/manual/core/data-modeling-introduction/).
### v. Access control and security
Access matrix, which users access which parts of the software.
### vi. Global software control
##### User will select what company they want to extract the data from and that would make a token to access the data which will then be used to extract the post and comment data and be sent to get analyzed. Once analyzed it'll send out a .txt file with the analysis. 
### vii. Boundary conditions
##### 
List and describe the boundary conditions: startup, shutdown, and error behavior of the system.

***

# 4. Subsystem services
* UML Class Diagram for each subsystem in 3.ii

***

#### Glossary
#### Appendix. Project Plan
* Project tasks (product backlog) and time needed to implement with a deadline.
#### Reference.

[SDD explanations](https://www.cs.fsu.edu/~lacher/courses/COP3331/sdd.html).