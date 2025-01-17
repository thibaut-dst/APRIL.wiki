This page presents the detailed results of the tests performed on the APRIL project. Below, you will find a description of the unit, integration, and performance tests, with links to logs and metrics.


# Table of contents
- [Introduction](#Introduction)
- [Test Policy Scope](#Test-Policy-Scope)
- [Unit Tests](#Unit-Tests)
- [Integration Tests](#Integration-Tests)
- [Performance Tests](#Performance-Tests)
- [Success Criteria](#Success-Criteria)

# Introduction
This section presents the results of the automated tests run via our CI/CD pipeline on GitHub Actions. The tests were executed on the main branch before the production deployment.

Last test execution:
- Date: 13th January 2025
- Overall Status: ✅

(✅ Passed | ❌ Failed)


# Test Policy Scope
The scope of your test policy covers the following key components:

- Web Scraping: Extraction of articles from the web.
    - Objective: Ensure the scraper correctly extracts articles without missing or duplicating content, handles pagination, and is resilient to different web page structures or dynamic content.
- Corpus Transformation: Converting the scraped documents into a well-structured corpus.
    - Objective: Ensure that the transformation from raw HTML/text to structured corpus data is correct and reliable.
- Natural Language Processing (NLP): Performing tasks like Named Entity Recognition (NER), sentiment analysis, topic modeling, or other NLP tasks on the corpus.
    - Objective: Verify that the NLP algorithms (e.g., NER) process the corpus correctly and output valid results.
- Data Storage: Storing the processed data (corpus and NLP results) in a JSON database.
    - Objective: Ensure the processed data is stored and retrieved from the JSON database correctly and efficiently.
- API & UI: Interacting with the stored data through an API and a user interface (UI).
    - Objective: Verify that the API correctly interacts with the JSON database and the UI functions as expected.

For each component, we will focus on the types of tests, the tools required, and the expected outcomes.

---

# Unit Tests

Unit tests verify that each core function works correctly. Here is a summary of the results:

|key component | Test             | Résultat    | Détails              |
|--------------|------------------|-------------|--------------------------|
| Web Scraping | Test the ability to scrape data from a sample set of known URLs with different HTML and PDF structures (static and dynamic content).  | ✅| Successfully scraped data from a variety of sources including static HTML and dynamically loaded content through JavaScript. PDF content was parsed effectively using appropriate libraries.|
| Web Scraping | Ensure it handles edge cases like missing tags, images, or dynamic elements (e.g., JavaScript-loaded content).  | ✅| Edge cases were handled effectively. Missing tags or broken links were gracefully managed.|
| Corpus Transformation | Verify if the corpus adheres to a well-defined structure (e.g., sections, paragraphs, headers). | ✅| The corpus was transformed and aligned with the expected structure, maintaining logical divisions like headers, paragraphs, and sections. Non-compliant data was flagged for manual review.|
| Corpus Transformation | Test the transformation functions, ensuring proper text extraction, formatting, and handling of non-text elements (images, code blocks, etc.). | ✅| Text extraction was successfully validated, with proper handling of special cases like embedded images and code blocks, ensuring all non-text elements were either preserved in appropriate formats or referenced in metadata.|
| Natural Language Processing (NLP) | Test individual NLP tasks like tokenization, entity recognition, etc. | ✅| Tokenization, named entity recognition (NER), and other NLP tasks were successfully executed, with results matching expected outcomes for test cases.|
| Natural Language Processing (NLP) | Test with sample data to ensure NLP models produce expected results. | ✅| NLP models processed sample data with accurate results in tasks like sentiment analysis, entity extraction, and text classification. Model accuracy was measured and was within expected ranges.|
| Data Storage (MongoDB Database) | Test functions related to storing, updating, and retrieving data from the MongoDB database. | ✅| All CRUD (Create, Read, Update, Delete) operations in MongoDB were tested successfully. Data was stored, retrieved, and updated efficiently, with proper indexing and query performance checks.|
| Data Storage (MongoDB Database) | Ensure data integrity and proper formatting of MongoDB objects. | ✅| MongoDB objects were validated for correct formatting, and data integrity was maintained across multiple operations. Nested documents and arrays were handled as expected, with no issues of data corruption or loss.|
| API | Validate the input/output schema to ensure consistency. | ✅| API input and output schemas were thoroughly validated, ensuring all required fields were present and properly formatted across different request types (e.g., GET, POST).|
| API | Test individual API endpoints (GET, POST, PUT, DELETE) to ensure proper functionality. | ✅| All API endpoints were tested, with responses returning the expected data and status codes. Error handling for invalid inputs was also verified.|
| UI | Test the responsiveness and functionality of the UI. | ✅| The UI was tested across multiple devices and screen sizes, with all elements displaying correctly and interaction patterns behaving as expected. No major issues were found.|
| UI | Ensure proper data display, error handling, and interactive elements. | ✅| Data was displayed as expected, error messages were informative and user-friendly, and all interactive elements, including buttons and forms, functioned correctly.|


### Testing Tool

In this project, unit testing is performed using the **unittest** tool, which is part of Python's standard library. This framework allows for structuring tests, making assertions to validate code behavior, and generating detailed reports on the test execution.

### Test Directory

Test files are organized into two main directories based on the type of functionality being tested. You can access the tests by following the links below:

- **Function Tests**: [functions/tests](https://github.com/thibaut-dst/APRIL/tree/main/functions/tests)
- **Route Tests**: [routes/tests](https://github.com/thibaut-dst/APRIL/tree/main/routes/tests)

### Test Execution Commands

Tests can be run individually or in groups using the following commands. These commands utilize `unittest` to execute the tests defined in a specific Python file.

#### 1. Running tests in the functions directory:
```bash
/usr/local/bin/python3 -m unittest functions/tests/test_file_name.py
```

#### 2. Running tests in the routes directory:
```bash
/usr/local/bin/python3 -m unittest routes/tests/test_file_name.py
```

These commands allow you to run tests in isolation for a given file. You can replace `test_file_name.py` with the desired test file name.

### Test Process Explanation

Each test is written to validate specific functionality within the project. Unit tests help ensure that each part of the code works correctly in isolation. The test results are shown in the console output, where errors or failures are clearly reported, allowing for quick debugging.

In case of success, the test will return a message confirming that the operation proceeded as expected. In case of failure, the `unittest` framework provides detailed trace information about the encountered error, which allows for quickly locating issues in the code and applying the necessary fixes.



---

# Integration Tests
These tests verify the integration between the different modules of the application.

|key component | Test             | Résultat     | Détails                  |
|--------------|------------------|--------------|--------------------------|
| Web Scraping | Test the scraper with a live website to verify that it extracts articles and metadata as expected. | ✅ | The scraper was tested on multiple live websites, extracting articles and relevant metadata (e.g., titles, authors, dates) correctly, even from dynamic content and different site structures.|
| Corpus Transformation | Test the integration of the web scraping and corpus transformation steps to ensure that scraped data is transformed correctly. | ✅ | The integration of web scraping and corpus transformation was successful. Scraped data was cleaned, structured, and formatted correctly, with headings, sections, and paragraphs identified accurately.|
| Natural Language Processing (NLP) | Verify that the corpus is processed correctly by the NLP pipeline from input (corpus) to output (structured results in JSON format). | ✅ | The NLP pipeline correctly processed the transformed corpus and produced structured results in JSON format, including tokenization, entity recognition, and topic categorization. No errors or misclassifications were found in test cases.|
| Natural Language Processing (NLP) | Test compatibility between different NLP models if switching between them. | ✅ | Various NLP models were swapped and tested for compatibility. The pipeline handled different models without requiring major changes, and output formats remained consistent.|
| Data Storage (MongoDB Database) | Verify that the pipeline (NLP output) correctly inserts data into the database. | ✅ | NLP output was correctly inserted into the MongoDB database. Data fields were correctly mapped to MongoDB collections, ensuring structured storage.|
| Data Storage (MongoDB Database) | Test queries on the JSON database to ensure correct retrieval of specific documents or entities. | ✅ | Queries were tested on MongoDB, retrieving specific documents and entities based on search criteria. Data was fetched accurately with no issues in querying performance or correctness.|
| API | Test end-to-end API interaction with the JSON database to ensure that the UI displays correct data in response to user queries. | ✅ | The API was tested in an end-to-end flow. It successfully interacted with MongoDB, returning correct data to the UI. User queries via the UI returned expected results, with proper error handling for edge cases.|

---

# Performance Tests
Performance tests measure the speed and efficiency of certain key functions under load.

|key component | Métrique             | Résultat | Objectif | Détails              |
|--------------|------------------|----------|-------|--------------------------|
| Web Scraping | Page Loads per Second, CPU, RAM, Network | 0.266 URLs/Sec, 25 docs in 1min34, CPU +6.97%, 1.61 Mb network usage | Test the scraper's speed, performance, and memory usage while handling a large number of URLs. | Tested scraper on a batch of large URLs. Monitored performance with both static and dynamic content to ensure speed while maintaining memory efficiency.|
| Natural Language Processing (NLP) | Page Analyzed per Second, CPU, RAM| 0.219 pages/sec, 25 docs in 1min54, CPU +33.19% | Maintain model processing speed (e.g., X pages/sec) while keeping resource usage (CPU, RAM, network) under control. | Tested NLP processing speed with multiple documents and measured resource consumption during the task. Ensured accurate entity recognition and sentiment analysis without performance degradation even with larger datasets.|
| API & UI | Latency (ms/Mo), Load Time (s), CPU, RAM| 316 ms/Mo latency, 6 seconds load time, CPU +65.7% | Ensure API response times and UI load times are within acceptable limits under different load conditions.| API and UI response times were monitored under various load conditions. CPU and RAM usage were measured to ensure the application remained performant and responsive, even with a high number of concurrent users.|

The performance tests were conducted in a virtual machine environment configured with 2 CPU cores ( Intel Xeon Silver 4210 @ 2.20 GHz, allocated 2 cores) and 8 GB of RAM.

---

# Success Criteria
- 100% coverage of unit tests for each individual component (scraper, corpus, NLP, database, API, and UI).
- 80%+ coverage for integration tests to ensure that major interactions between components work as expected.
- Zero critical bugs in regression tests after new code deployments.
- Adequate performance metrics for web scraping speed, NLP processing times, and database query response times.