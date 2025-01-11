This page presents the detailed features of the APRIL project. Below, you will find a description of each functionality of the product and the corresponding features.

# Table of contents
- [Introduction](#Introduction)
- [Feature List](#Feature-List)
- [Architecture Diagram](#Architecture-Diagram)
- [Installation and Setup](#Installation-and-Setup)
- [Usage Guide](#Usage-Guide)
- [Troubleshooting and FAQ](#Troubleshooting-and-FAQ)


# Introduction
- Overview of the Pipeline: 
![overview of the pipeline](https://github.com/user-attachments/assets/a3b70c9a-8406-42a5-8aa2-8dede453ac4c)


# Feature List

# APRIL Project - Feature Overview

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

