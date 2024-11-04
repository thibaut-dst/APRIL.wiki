Cette page présente les résultats détaillés des tests effectués sur le projet APRIL. Vous trouverez ci-dessous une description des tests unitaires, d'intégration, et de performance, avec des liens vers les logs et métriques.

# Table des Matières
- [Introduction](#Introduction)
- [Scope](#Test-Policy-Scope)
- [Tests Unitaires](#Tests-unitaires)
- [Tests d'Intégration](#Tests-d'intégration)
- [Tests de Performance](#Tests-de-Performance)
- [Environnement de test & outils](#Environnement-de-test-&-outils)
- [Critère de succès](#Critère-de-succès)

# Introduction
Cette section présente les résultats des tests automatiques exécutés via notre pipeline CI/CD sur GitHub Actions. Les tests ont été réalisés sur la branche main avant le déploiement en production.

Dernière exécution des tests :
- Date : 
- Statut global : 

(✅ Réussi | ❌ Échoué)


# Test Policy Scope
The scope of your test policy covers the following key components:

- Web Scraping: Extraction of articles from the web.
    - Objective: Ensure the scraper correctly extracts articles without missing or duplicating content, handles pagination, and is resilient to different web page structures or dynamic content.
- Corpus Transformation: Converting the scraped documents into a well-structured corpus.
    - Objective: Ensure that the transformation from raw HTML/text to structured corpus data is correct and reliable.
- Natural Language Processing (NLP): Performing tasks like Named Entity Recognition (NER), sentiment analysis, topic modeling, or other NLP tasks on the corpus.
    - Objective: Verify that the NLP algorithms (e.g., NER, sentiment analysis) process the corpus correctly and output valid results.
- Data Storage: Storing the processed data (corpus and NLP results) in a JSON database.
    - Objective: Ensure the processed data is stored and retrieved from the JSON database correctly and efficiently.
- API & UI: Interacting with the stored data through an API and a user interface (UI).
    - Objective: Verify that the API correctly interacts with the JSON database and the UI functions as expected.

For each component, we will focus on the types of tests, the tools required, and the expected outcomes.


# Tests-unitaires
Les tests unitaires vérifient que chaque fonction de base fonctionne correctement. Voici un résumé des résultats :

|key component | Test             | Résultat    | Durée | Détails              |
|--------------|------------------|-------------|-------|--------------------------|
| Web Scraping | Test the ability to scrape data from a sample set of known URLs with different HTML structures (static and dynamic content).  | | | |
| Web Scraping | Ensure it handles edge cases like missing tags, images, or dynamic elements (e.g., JavaScript-loaded content).  | | | |
| Corpus Transformation | Verify if the corpus adheres to a well-defined structure (e.g., sections, paragraphs, headers). | | | |
| Corpus Transformation | Test the transformation functions, ensuring proper text extraction, formatting, and handling of non-text elements (images, code blocks, etc.). | | | |
| Natural Language Processing (NLP) | Test individual NLP tasks like tokenization, part-of-speech tagging, entity recognition, etc. ||||
| Natural Language Processing (NLP) | Test with sample data to ensure NLP models produce expected results. | | | |
| Data Storage (JSON Database) | Test functions related to storing, updating, and retrieving data from the JSON database. | | | |
| Data Storage (JSON Database) | Ensure data integrity and proper formatting of JSON objects. | | | |
| API | Validate the input/output schema to ensure consistency. | | | |
| API | Test individual API endpoints (GET, POST, PUT, DELETE) to ensure proper functionality. | | | |
| UI | Test the responsiveness and functionality of the UI. | | | |
| UI | Ensure proper data display, error handling, and interactive elements. | | | |


# Tests-d'intégration
Ces tests vérifient l'intégration entre les différents modules de l'application.

|key component | Test             | Résultat    | Durée | Détails                  |
|--------------|------------------|-------------|-------|--------------------------|
| Web Scraping | Test the scraper with a live website to verify that it extracts articles and metadata as expected. | | | |
| Corpus Transformation | Test the integration of the web scraping and corpus transformation steps to ensure that scraped data is transformed correctly. | | | |
| Natural Language Processing (NLP) | Verify that the corpus is processed correctly by the NLP pipeline from input (corpus) to output (structured results in JSON format). | | | |
| Natural Language Processing (NLP) | Test compatibility between different NLP models if switching between them. | | | |
| Data Storage (JSON Database) | Verify that the pipeline (NLP output) correctly inserts data into the database. | | | |
| Data Storage (JSON Database) | Test queries on the JSON database to ensure correct retrieval of specific documents or entities. | | | |
| API | Test end-to-end API interaction with the JSON database to ensure that the UI displays correct data in response to user queries. | | | |


# Tests-de-Performance
Les tests de performance mesurent la rapidité et l'efficacité de certaines fonctions clés sous charge.

|key component | Métrique             | Résultat | Objectif | Détails              |
|--------------|------------------|----------|-------|--------------------------|
| Web Scraping | | | Test the scraper's speed, performance, and memory usage while handling a large number of URLs. |  |
| Corpus Transformation | | | Ensure that future changes do not break the corpus structure or cause loss of critical data. | |
| Natural Language Processing (NLP) | | | Test the accuracy of the NLP models with annotated benchmark datasets (compare predicted entities or sentiment with ground truth). | |
| Data Storage (JSON Database) | | | Test the database's ability to handle large volumes of data and concurrent requests. | |
| API & UI | | | Test API latency and UI load times under different load conditions. | |


# Environnement de test & outils
- Unit Testing Framework: pytest, unittest, or Jest (for JavaScript-based projects).
- Integration Testing: Use tools like Postman, Selenium, mock APIs to simulate real-life conditions.
- CI/CD Integration: Implement automated testing using CI/CD tools like Jenkins, GitLab CI, or CircleCI to run tests on code commits.
- Load/Stress Testing: Tools like JMeter for performance testing (API and scraper performance).
- Version Control: Ensure tests are version-controlled alongside your code (using Git or other tools).


# Critère de succès
- 100% coverage of unit tests for each individual component (scraper, corpus, NLP, database, API, and UI).
- 80%+ coverage for integration tests to ensure that major interactions between components work as expected.
- Zero critical bugs in regression tests after new code deployments.
- Adequate performance metrics for web scraping speed, NLP processing times, and database query response times.