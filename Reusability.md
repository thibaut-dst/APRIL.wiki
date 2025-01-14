# Reusability

The service is designed to be flexible and adaptable for different topics or customized configurations. Below are the key aspects to consider when reusing or modifying the service:

## 1. Customizing the Scraping Behavior

The core scraping functionality is handled by the function:

**Path:** `functions/scraping.py`  
**Function:** `scrape_webpages_to_db(keywords_list: list, collection)`

- By default, this function queries the Google API to fetch the **first 3 results** for each keyword and compares them with the existing database to avoid storing duplicate documents.
- To broaden the search scope or ensure the retrieval of new documents (especially when rerunning the pipeline), you can modify the number of search results.
- **Adjustment:** Change the default value of the `num_results` parameter on **line 181** (currently set to 3) to a higher number to expand the search results.

## 2. Adapting the System for Different Topics

The system can easily be adapted for different topics by updating the vocabulary file:

**Path:** `data/Vocabulaire_Expert_CSV.csv`

- **File Structure:** The file must retain the same name and follow the exact format with **three columns**:
  - **Vocabulaire de recherche** (Search Vocabulary)
  - **Localisation de recherche** (Search Location)
  - **Vocabulaire d'analyse** (Analysis Vocabulary)

- **Usage:**
  - The **first two columns** are combined to generate search queries.
  - All **three columns** are used for word tracking, document filtering, and powering the NLP tasks.

By updating this CSV file with topic-specific terms while maintaining its structure, the service can be repurposed for new domains without additional modifications.

