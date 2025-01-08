This page presents the detailed features of the APRIL project. Below, you will find a description of each functionality of the product and the corresponding features.

# Table of contents
- [Introduction](#Introduction)
- [Feature List](#Feature-List-(High-Level-Overview))
- [Detailed Feature Descriptions](#Detailed-Feature-Descriptions)
- [Architecture Diagram](#Architecture-Diagram)
- [Installation and Setup](#Installation-and-Setup)
- [Usage Guide](#Usage-Guide)
- [Troubleshooting and FAQ](#Troubleshooting-and-FAQ)


# Introduction
- Overview of the Pipeline: 
![overview of the pipeline](https://github.com/user-attachments/assets/a3b70c9a-8406-42a5-8aa2-8dede453ac4c)

- Use Case Scenarios: 

# Feature List (High-Level Overview)
- Web Scraping:

  Supports multiple data types: HTML, PDF, TXT.

  Retrieves data using keyword-based searches.
- Data Cleaning:

  Filters advertisements, duplicate content, and irrelevant files.

  Extracts meaningful paragraphs for further analysis.

- Natural Language Processing (NLP):

  Scores document relevance based on keyword frequency.

  Highlights key phrases and extracts metadata (e.g., author, publication date).

- Data Storage:

  Stores data in MongoDB for scalability and easy retrieval.

  Categorizes documents by location, keywords, and relevance.

- Interactive User Interface:

  Enables users to search, sort, and filter documents.

  Visualizes results with charts and tables.

# Detailed Feature Descriptions

**- Feature 1: Web Scraping**
- Description: 

  Automates the extraction of data from the web using keywords provided by users.

- Supported Data Formats: 

  HTML

  PDF

  TXT

- Configuration: 

  Keywords and geographic locations are configurable via the UI.

- Benefits:

  Reduces manual data collection efforts.

  Ensures real-time data acquisition.

- Example Usage:

  Input keyword: "coastal erosion."

  The system retrieves documents from government websites and research papers.

**- Feature 2: Data Filtering and Cleaning**

- Description:

Removes irrelevant, duplicate, or noisy data to ensure high-quality datasets.

- Supported Features:

Detection of irrelevant data (e.g., advertisements).

Deduplication of content.

Formatting of raw text for NLP compatibility.

- Configuration:

Allows users to define custom filtering rules based on keywords, phrases, or formats.

- Benefits:

Ensures clean and standardized data for downstream processing.

Improves the accuracy of analyses by removing noise.

- Example Usage:

Input: Raw scraped documents.

Output: Filtered and cleaned text files ready for enrichment.


**- Feature 3: Enrichment with NLP**

- Description:

Enhances documents with metadata, named entity recognition (NER), and semantic analysis.

- Supported Features:

Keyword extraction.

Named entity recognition.

Sentiment analysis.

- Configuration:

Allows users to define which NLP processes should be applied to the dataset.

- Benefits:

Adds meaningful context to raw data.

Prepares datasets for advanced analytics or visualization.

- Example Usage:

Input: Cleaned documents.

Output: Documents enriched with metadata such as identified organizations, locations, and keywords.

**- Feature 4: User Interface for Search and Sorting**

- Description:

Provides a responsive interface for users to search, sort, and explore documents.

- Supported Features:

Keyword-based search.

Sorting by relevance, location, or title.

Interactive visualizations.

- Configuration:

Customizable sorting options and filters based on user needs.

- Benefits:

Simplifies the exploration of large datasets.

Provides a user-friendly environment for data discovery.

- Example Usage:

Input: Search query for "coastal vulnerability."

Output: A list of sorted and filtered documents displayed on the UI.

**- Feature 5: Storage and Archival**

- Description:

Stores cleaned and enriched documents in a database for future retrieval.

- Supported Features:

MongoDB integration for document storage.

Indexed search for quick access.

Backup and archival of processed datasets.

- Configuration:

Configurable retention policies and database management settings.

- Benefits:

Ensures long-term accessibility of processed data.

Enables scalable storage solutions.

- Example Usage:

Input: Enriched documents.

Output: Indexed and searchable datasets stored in the database.

# Architecture Diagram

# Installation and Setup
## Prerequisites
- Python 3.12+
- pip (Python package installer)

## Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com/thibaut-dst/APRIL.git
   ```
2. **Navigate to the project directory:**
   ```bash
   cd project-name
   ```
4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
## Usage
To start the application, use the following command:
   ```bash
   python main.py
   ```

# Usage Guide
- Basic Workflow:
- Advanced Usage:

# Troubleshooting and FAQ
