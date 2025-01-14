This page presents the detailed features of the APRIL project. Below, you will find a description of each functionality of the product and the corresponding features.

# Overview of the Pipeline

![overview of the pipeline](https://github.com/user-attachments/assets/a3b70c9a-8406-42a5-8aa2-8dede453ac4c)

# Feature List

## 1. Web Scraping

**Description:**

- Automated extraction of data from diverse web sources using user-defined keywords.
- Supports multiple data formats: **HTML**, **PDF**, and **TXT**.

**Key Features:**

- Real-time data acquisition from government websites, news articles, research papers, and more.
- Possibility to Configure keyword and geographic search parameters by replacing/editing the data/Vocabulaire\_Expert\_CSV.csv file following its 3 column format.

**Benefits:**

- Minimizes manual data collection efforts.
- Ensures continuous and updated data retrieval.

**Example Usage:**

- Input: Keyword "coastal erosion".
- Output: Relevant documents from environmental reports and news sites.

---

## 2. Data Filtering and Cleaning

**Description:**

- Ensures high-quality datasets by removing irrelevant, duplicate, and noisy data.

**Key Features:**

- Automatic detection and removal of advertisements and unrelated content.
- Deduplication of documents.
- Extraction of relevant paragraphs and formatting for NLP processing.

**Benefits:**

- Improves analysis accuracy by eliminating noise.
- Provides clean, structured data for enrichment.

**Example Usage:**

- Input: Raw scraped documents.
- Output: Cleaned text files, free from ads and duplicates.

---

## 3. Data Enrichment with NLP

**Description:**

- Enhances documents through advanced Natural Language Processing (NLP) techniques.

**Key Features:**

- **Keyword Extraction**: Identifies important terms.
- **Named Entity Recognition (NER)**: Detects entities like organizations, locations, and people.
- **Sentiment Analysis**: Assesses emotional tone.
- **Pertinence Scoring**: Measures document relevance based on the keyword occurences 

**Benefits:**

- Provides meaningful context to raw data.
- Prepares data for deeper analysis and visualization.

**Example Usage:**

- Input: Cleaned documents.
- Output: Enriched files with metadata (e.g., keywords, entities, sentiment scores).

---

## 4. Interactive User Interface (UI)

**Description:**

- User-friendly interface for searching, sorting, and exploring datasets.

**Key Features:**

- Keyword-based search and dynamic filtering.
- Sorting by relevance, date, location, or title.
- Interactive visualizations (charts and tables).
- Semantic Scoring: Measures document relevance based on the keyword used  to search the corpus

**Benefits:**

- Simplifies navigation through large datasets.
- Offers an intuitive platform for data exploration.

**Example Usage:**

- Input: Search for "coastal vulnerability."
- Output: Sorted and filtered results with interactive displays.

---

## 5. Data Storage and Management

**Description:**

- Scalable storage of processed data using MongoDB for efficient retrieval.

**Key Features:**

- Indexed storage for quick searches.
- Categorization by location, keyword, and relevance.
- Backup and archival capabilities.

**Benefits:**

- Ensures long-term data accessibility.
- Provides scalable and organized data management.

**Example Usage:**

- Input: Enriched documents.
- Output: Structured, searchable datasets stored in the database.


---

## 6. Error Handling and Failed URL Logging

**Description:**

In addition to automated extraction, the scraper now logs URLs where data extraction fails. [link](https://github.com/thibaut-dst/APRIL/blob/main/data/url_errors.log)

**Key Features:**

- Failed Scraping Log: Automatically logs URLs when a scraping attempt does not succeed due to issues like network errors, invalid content format, or other scraping challenges.
- Reason for Failure: Logs the reason for failure (e.g., 404 error, invalid content structure).
- Visualization of Failed URLs: Failed URLs are displayed in the UI for user review and potential manual follow-up.


**Benefits:**

- Improved Scraping Transparency: The feature provides users with insight into the scraping process by listing URLs that did not work, making troubleshooting easier.
- Easy Recovery: Users can manually investigate or retry failed URLs through the UI, improving the robustness of the scraping pipeline.
- Comprehensive Data Collection: Ensures no data source is missed by highlighting scraping failures.

**Example Usage:**

- Input: Keyword "coastal erosion" with 100 URLs for scraping.
- Output: Relevant documents from successful scraping and a list of failed URLs with reasons.
