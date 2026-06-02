# Système IA : du POC au MVP

Documentation de gestion de projet pour le passage d'un système de recommandation RAG du stade de preuve de concept à un produit minimum viable industrialisé.

Le projet sert de support à une soutenance de gestion de projet dans le cadre d'une formation Data Engineer. Il documente la planification, l'architecture, les arbitrages techniques et la trajectoire d'industrialisation d'un assistant conversationnel de découverte d'événements culturels (Puls-Events, région Auvergne-Rhône-Alpes).

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `rapport_mvp.pdf` | Rapport complet de gestion de projet : cadrage, backlog, architecture, coûts, risques, méthodologie |
| `soutenance_mvp.pptx` | Support de présentation de la soutenance (21 slides) |

## Périmètre

Ce dépôt contient uniquement la documentation. Il ne contient pas de code source.

Le projet couvre la trajectoire complète, de l'identification du besoin jusqu'à la stratégie d'exploitation en production :

- identification du besoin et personas utilisateurs ;
- bilan du POC et évolution vers le MVP ;
- backlog priorisé selon la méthode MoSCoW ;
- estimation de complexité par triangulation effort, risque et dépendances ;
- matrice des risques et plan de mitigation ;
- roadmap sur huit semaines en trois sprints ;
- architecture cloud GCP en couches ;
- stack technique complète ;
- workflow d'une requête RAG ;
- coûts de construction et d'exploitation ;
- stratégie de montée en charge ;
- suivi de la performance sur trois couches d'observabilité ;
- méthodologie de développement hybride.

## Stack technique documentée

Le système décrit repose sur une architecture cloud-native :

- **Orchestration RAG** : LangChain LCEL, Mistral (embeddings et génération) ;
- **Base vectorielle** : Qdrant Cloud ;
- **Mémoire et persistance** : Redis, PostgreSQL ;
- **API** : FastAPI sur Cloud Run ;
- **Ingestion** : Cloud Composer et Apache Airflow ;
- **Observabilité** : Prometheus, Grafana Cloud, Langfuse.

## Auteur

Abd Selam M'BODJ, Data Engineer alternante.

## Licence

Documentation à usage pédagogique. Tous droits réservés.
