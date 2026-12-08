# 🛠️ Forward Deployed Engineering (FDE): the roadmap

**Start here:** read the 5 pillars, then the workflow, then the section for the pillar you are working on.

Build AI solutions for real-world deployment: from the client's need to a solution running in production.

## The 5 pillars

| Pillar | Skills |
| --- | --- |
| **Production Python** | Clean code, OOP, testing, integration |
| **Backend APIs** | FastAPI, Flask, integrations |
| **Identity & Auth** | JWT, OAuth, user roles |
| **Enterprise AI / RAG** | LLM apps, vector DB, RAG, evaluation |
| **Deployment & Ops** | Docker, Kubernetes, AWS, monitoring |

## The FDE workflow

`Discover → Build → Integrate → Operate`

| Stage | Steps |
| --- | --- |
| **Discover** | Stakeholders (understand users), requirements (define scope), data systems (map dependencies), success metrics (agree outcomes) |
| **Build** | Prototyping (test an idea), backend services (implement APIs), AI components (use models when useful), testing (verify behaviour) |
| **Integrate** | Enterprise APIs (connect platforms), identity (control access), data pipelines (move trusted data), migration (plan adoption) |
| **Operate** | Deploy (launch safely), observe (track issues), iterate (use user feedback), document (enable handoff) |

## 1 · Production Python

| Topic | Notes |
| --- | --- |
| Core language | Types and functions, collections, OOP, exceptions |
| Code quality | Formatting, type hints, unit tests, logging |
| Project structure | Modules, virtual envs, configuration, Git |
| Integration skills | HTTP clients, JSON / CSV, async basics, retries |

## 2 · Backend API development

| Topic | Notes |
| --- | --- |
| FastAPI | Routes, Pydantic validation, dependency injection, OpenAPI |
| API design | REST resources, HTTP status codes, pagination, versioning |
| Data integration | SQL queries, ORMs, external APIs, background tasks |
| Reliability | Error handling, timeouts, idempotency, API tests |

## 3 · Identity & authorization

| Topic | Notes |
| --- | --- |
| Authentication | Login flows, JWT, OAuth 2.0, OIDC |
| Authorization | Roles, RBAC, least privilege, tenant isolation |
| Security basics | Secrets, TLS, token expiry, audit trails |
| Integration | SSO, service accounts, API gateways, access-rule review |

## 4 · Data & enterprise systems

| Topic | Notes |
| --- | --- |
| Data sources | SQL databases, SaaS APIs, CSV and JSON files, event streams |
| Pipelines | Extract, transform, validate, load |
| Reliability | Retries, deduplication, reconciliation, audit logs |
| Delivery | Mapping docs, secrets, integration testing, monitoring |

## 5 · LLM applications

| Topic | Notes |
| --- | --- |
| LLM basics | Models, prompt design, structured output, tool calling |
| Retrieval / RAG | Document ingestion, embeddings, vector search, grounded answers |
| Quality | Evaluation, hallucination checks, latency and cost, human review |
| Safety | Input controls, permissions, PII handling, monitoring |

## 6 · Deployment & operations

| Topic | Notes |
| --- | --- |
| Packaging | Docker, dependencies, configuration, releases |
| Cloud & runtime | AWS, Kubernetes, networking, infrastructure as code |
| Delivery | CI, CD, health checks, rollbacks |
| Observability | Logs, metrics, alerts, tracing |

## 7 · Real-world FDE project

| Stage | Steps |
| --- | --- |
| **Define need** | Stakeholders, scope, success measure, architecture |
| **Build solution** | Python API, data connector, RAG feature, access rules |
| **Ship & test** | Automated tests, Docker / cloud deployment, monitoring, docs |
| **Improve** | User feedback, evaluation, incidents, iteration |

---

# 🛠️ Forward Deployed Engineering (FDE) : la feuille de route

**Commencer ici :** lis les 5 piliers, puis le workflow, puis la section du pilier sur lequel tu travailles.

Construire des solutions d'IA pour un déploiement réel : du besoin du client à une solution en production.

## Les 5 piliers

| Pilier | Compétences |
| --- | --- |
| **Python en production** | Code propre, POO, tests, intégration |
| **APIs backend** | FastAPI, Flask, intégrations |
| **Identité & authentification** | JWT, OAuth, rôles utilisateurs |
| **IA entreprise / RAG** | Applications LLM, base vectorielle, RAG, évaluation |
| **Déploiement & exploitation** | Docker, Kubernetes, AWS, monitoring |

## Le workflow FDE

`Découvrir → Construire → Intégrer → Exploiter`

| Étape | Actions |
| --- | --- |
| **Découvrir** | Parties prenantes (comprendre les utilisateurs), exigences (définir le périmètre), systèmes de données (cartographier les dépendances), métriques de succès (convenir des résultats) |
| **Construire** | Prototypage (tester une idée), services backend (implémenter les APIs), composants IA (utiliser les modèles quand c'est utile), tests (vérifier le comportement) |
| **Intégrer** | APIs d'entreprise (connecter les plateformes), identité (contrôler les accès), pipelines de données (déplacer des données fiables), migration (planifier l'adoption) |
| **Exploiter** | Déployer (lancer en sécurité), observer (suivre les incidents), itérer (exploiter les retours utilisateurs), documenter (faciliter la passation) |

## 1 · Python en production

| Sujet | Notes |
| --- | --- |
| Langage de base | Types et fonctions, collections, POO, exceptions |
| Qualité du code | Formatage, annotations de types, tests unitaires, journalisation |
| Structure du projet | Modules, environnements virtuels, configuration, Git |
| Compétences d'intégration | Clients HTTP, JSON / CSV, bases de l'asynchrone, réessais |

## 2 · Développement d'APIs backend

| Sujet | Notes |
| --- | --- |
| FastAPI | Routes, validation Pydantic, injection de dépendances, OpenAPI |
| Conception d'API | Ressources REST, codes HTTP, pagination, versionnement |
| Intégration de données | Requêtes SQL, ORM, APIs externes, tâches en arrière-plan |
| Fiabilité | Gestion des erreurs, timeouts, idempotence, tests d'API |

## 3 · Identité & autorisation

| Sujet | Notes |
| --- | --- |
| Authentification | Parcours de connexion, JWT, OAuth 2.0, OIDC |
| Autorisation | Rôles, RBAC, moindre privilège, isolation des locataires |
| Bases de la sécurité | Secrets, TLS, expiration des jetons, journaux d'audit |
| Intégration | SSO, comptes de service, passerelles API, revue des règles d'accès |

## 4 · Données & systèmes d'entreprise

| Sujet | Notes |
| --- | --- |
| Sources de données | Bases SQL, APIs SaaS, fichiers CSV et JSON, flux d'événements |
| Pipelines | Extraire, transformer, valider, charger |
| Fiabilité | Réessais, déduplication, réconciliation, journaux d'audit |
| Livraison | Documentation des correspondances, secrets, tests d'intégration, monitoring |

## 5 · Applications LLM

| Sujet | Notes |
| --- | --- |
| Bases des LLM | Modèles, conception de prompts, sorties structurées, appels d'outils |
| Recherche / RAG | Ingestion de documents, embeddings, recherche vectorielle, réponses ancrées |
| Qualité | Évaluation, contrôle des hallucinations, latence et coût, relecture humaine |
| Sécurité | Contrôle des entrées, permissions, données personnelles, monitoring |

## 6 · Déploiement & exploitation

| Sujet | Notes |
| --- | --- |
| Packaging | Docker, dépendances, configuration, versions |
| Cloud & exécution | AWS, Kubernetes, réseau, infrastructure as code |
| Livraison | CI, CD, health checks, retours en arrière |
| Observabilité | Logs, métriques, alertes, traçage |

## 7 · Projet FDE réel

| Étape | Actions |
| --- | --- |
| **Définir le besoin** | Parties prenantes, périmètre, indicateur de succès, architecture |
| **Construire la solution** | API Python, connecteur de données, fonctionnalité RAG, règles d'accès |
| **Livrer & tester** | Tests automatisés, déploiement Docker / cloud, monitoring, documentation |
| **Améliorer** | Retours utilisateurs, évaluation, incidents, itération |
