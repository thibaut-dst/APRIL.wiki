Cette page présente les résultats détaillés des tests effectués sur le projet APRIL. Vous trouverez ci-dessous une description des tests unitaires, d'intégration, et de performance, avec des liens vers les logs et métriques.

# Table des Matières
- [Introduction](#Introduction)
- [Scope](#Test-Policy-Scope)
- [Tests Unitaires](#Tests-unitaires)
- [Tests d'Intégration](#Tests-dintégration)
- [Tests de Performance](#Tests-de-Performance)


# Introduction
Cette section présente les résultats des tests automatiques exécutés via notre pipeline CI/CD sur GitHub Actions. Les tests ont été réalisés sur la branche main avant le déploiement en production.

Dernière exécution des tests :
- Date : 
- Statut global : (✅ Réussi | ❌ Échoué)

# Test Policy Scope
The scope of your test policy covers the following key components:

- Web Scraping: Extraction of articles from the web.
    - Objective: Ensure the scraper correctly extracts articles without missing or duplicating content, handles pagination, and is resilient to different web page structures or dynamic content.

- Corpus Transformation: Converting the scraped documents into a well-structured corpus.
- Natural Language Processing (NLP): Performing tasks like Named Entity Recognition (NER), sentiment analysis, topic modeling, or other NLP tasks on the corpus.
- Data Storage: Storing the processed data (corpus and NLP results) in a JSON database.
- API & UI: Interacting with the stored data through an API and a user interface (UI).

For each component, we will focus on the types of tests, the tools required, and the expected outcomes.


# Tests-unitaires
Les tests unitaires vérifient que chaque fonction de base fonctionne correctement. Voici un résumé des résultats :

|key component | Test             | Résultat    | Durée | Détails              |
|--------------|------------------|-------------|-------|--------------------------|
|              | Test unitaire 1  | ✅ Réussi   | 0.5s  | OK                       |
|              | Test unitaire 2  | ❌ Échoué   | 0.3s  | Erreur dans la fonction X |



# Tests-dintégration
Ces tests vérifient l'intégration entre les différents modules de l'application.

|key component | Test             | Résultat    | Durée | Détails                  |
|--------------|------------------|-------------|-------|--------------------------|
|              | Test unitaire 1  | ✅ Réussi   | 0.5s  | OK                       |
|              | Test unitaire 2  | ❌ Échoué   | 0.3s  | Erreur dans la fonction X |


# Tests-de-Performance
Les tests de performance mesurent la rapidité et l'efficacité de certaines fonctions clés sous charge.

| Métrique             | Résultat | Objectif | Détails              |
|------------------|----------|-------|--------------------------|
| Test 1  |    |  |  |
| Test 2  |    |  |  |
