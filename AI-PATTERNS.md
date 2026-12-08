# 🤖 AI architecture: 5 patterns every engineer should know

**Start here:** read the pattern you need now. Unsure? Start with 01 RAG.

Five patterns for building AI systems: how to give a model fresh knowledge, how agents act, how several agents work together, how to route model calls, and how to specialise a model.

## 01 · RAG: retrieval-augmented generation

An LLM only knows its training data. RAG fetches fresh or private data at query time and adds it to the prompt.

- **Flow**: beforehand, index the data sources (chunk and embed them into a vector DB). At query time, the user's question goes to a retriever (top-k search), the relevant chunks are added to the prompt, and the LLM writes a grounded answer.
- **Why**: fewer hallucinations, fresh and private data, no retraining needed, answers can cite their sources.
- **Example**: "What is the latest price?" → search → add the results to the prompt → the LLM answers.
- **Benefit**: the model gets up-to-date knowledge without retraining. Only the prompt changes, not the model.

## 02 · AI agents: an LLM that thinks, acts and finishes

An agent is an LLM that can think, act and do the job for you. It calls tools, reads the results and loops until the goal is met.

- **Flow**: the user gives a goal. The agent runs a think → act → observe loop, calls tools (web search, code runner, databases and APIs, email and calendar), feeds the output back to the LLM, and keeps memory of the steps.
- **Why**: handles multi-step tasks, uses live data through tools, corrects itself from the output, keeps track of its steps.
- **Example**: "Book a flight" → search → compare → book → confirm.
- **Benefit**: turns an LLM from a chatbot into a worker that acts on your behalf.

## 03 · Multi-agent systems: a team of specialist agents

An orchestrator splits a big task across specialised agents (planner, researcher, coder, reviewer) and merges their results.

- **Flow**: the orchestrator splits the task, each agent works on its part and writes its result to a shared memory, then the orchestrator merges everything into the final result.
- **Why**: a focused prompt per role, parallel execution, a reviewer agent catches errors, easy to add agents.
- **Example**: write a report → plan → research → draft → review → publish.
- **Benefit**: big tasks become small, checkable steps, and one agent's mistake can be caught by another.

## 04 · LLM gateway: one layer in front of all models

Apps never call models directly. They call the gateway, which routes requests, caches responses, applies guardrails and tracks cost.

- **Flow**: apps → LLM gateway (auth and rate limits, semantic cache, guardrails, model router) → small LLM, large LLM, fallback provider or a self-hosted model. The gateway tracks tokens and cost.
- **Why**: cuts cost through routing, caches repeated prompts, falls back when a provider fails, keeps guardrails in one place.
- **Example**: an easy FAQ goes to a small LLM, a hard analysis goes to a large one.
- **Benefit**: unlike an API gateway, it understands prompts, tokens and model cost.

## 05 · Fine-tune and serve: specialise and scale a model

Train a pre-trained model further on your own examples (LoRA keeps it cheap), evaluate it against a baseline, then serve it with batching.

- **Flow**: base model + your data → fine-tune (LoRA) → evaluate against the baseline → model registry → deploy to a model server (batching, autoscaling). User feedback becomes new training data.
- **Why**: consistent tone and format, a smaller and cheaper model, high-throughput batching, scales with load.
- **Example**: a support bot tuned on 10,000 tickets, served through vLLM.
- **Benefit**: use fine-tuning for style or skill, and RAG for fresh facts. Often you combine both.

---

# 🤖 Architecture IA : 5 patterns que tout ingénieur doit connaître

**Commencer ici :** lis le pattern dont tu as besoin maintenant. Tu hésites ? Commence par 01 RAG.

Cinq patterns pour construire des systèmes d'IA : comment donner des connaissances fraîches à un modèle, comment les agents agissent, comment plusieurs agents travaillent ensemble, comment router les appels aux modèles et comment spécialiser un modèle.

## 01 · RAG : génération augmentée par récupération

Un LLM ne connaît que ses données d'entraînement. Le RAG récupère des données fraîches ou privées au moment de la requête et les ajoute au prompt.

- **Flux** : en amont, on indexe les sources de données (découpage et embeddings dans une base vectorielle). À la requête, la question de l'utilisateur va vers un retriever (recherche top-k), les passages pertinents sont ajoutés au prompt, et le LLM rédige une réponse ancrée dans ces sources.
- **Pourquoi** : moins d'hallucinations, données fraîches et privées, pas de réentraînement, réponses qui peuvent citer leurs sources.
- **Exemple** : « Quel est le dernier prix ? » → recherche → résultats ajoutés au prompt → le LLM répond.
- **Bénéfice** : le modèle accède à des connaissances à jour sans réentraînement. Seul le prompt change, pas le modèle.

## 02 · Agents IA : un LLM qui réfléchit, agit et termine

Un agent est un LLM capable de réfléchir, d'agir et de faire le travail à votre place. Il appelle des outils, lit les résultats et boucle jusqu'à atteindre l'objectif.

- **Flux** : l'utilisateur donne un objectif. L'agent exécute une boucle réfléchir → agir → observer, appelle des outils (recherche web, exécution de code, bases de données et API, e-mail et agenda), renvoie les résultats au LLM et garde en mémoire les étapes.
- **Pourquoi** : gère des tâches en plusieurs étapes, utilise des données en direct via des outils, se corrige à partir des résultats, garde la trace de ses étapes.
- **Exemple** : « Réserve un vol » → recherche → comparaison → réservation → confirmation.
- **Bénéfice** : transforme un LLM de chatbot en un outil qui agit pour vous.

## 03 · Systèmes multi-agents : une équipe d'agents spécialisés

Un orchestrateur découpe une grosse tâche entre des agents spécialisés (planificateur, chercheur, développeur, relecteur) et fusionne leurs résultats.

- **Flux** : l'orchestrateur découpe la tâche, chaque agent traite sa part et écrit son résultat dans une mémoire partagée, puis l'orchestrateur assemble le résultat final.
- **Pourquoi** : un prompt ciblé par rôle, exécution en parallèle, un agent relecteur détecte les erreurs, ajouter des agents est simple.
- **Exemple** : rédiger un rapport → planifier → rechercher → rédiger un brouillon → relire → publier.
- **Bénéfice** : les grosses tâches deviennent de petites étapes vérifiables, et l'erreur d'un agent peut être repérée par un autre.

## 04 · Passerelle LLM : une couche devant tous les modèles

Les applications n'appellent jamais les modèles directement. Elles appellent la passerelle, qui route les requêtes, met en cache les réponses, applique des garde-fous et suit les coûts.

- **Flux** : applications → passerelle LLM (authentification et limites de débit, cache sémantique, garde-fous, routeur de modèles) → petit LLM, grand LLM, fournisseur de secours ou modèle auto-hébergé. La passerelle suit les tokens et les coûts.
- **Pourquoi** : réduit les coûts grâce au routage, met en cache les prompts répétés, bascule en cas de panne d'un fournisseur, centralise les garde-fous.
- **Exemple** : une FAQ simple part vers un petit LLM, une analyse complexe vers un grand.
- **Bénéfice** : contrairement à une API gateway, elle comprend les prompts, les tokens et le coût des modèles.

## 05 · Fine-tuning et service : spécialiser et faire passer un modèle à l'échelle

On entraîne un modèle pré-entraîné sur vos propres exemples (LoRA le rend peu coûteux), on l'évalue par rapport à une référence, puis on le sert avec du batching.

- **Flux** : modèle de base + vos données → fine-tuning (LoRA) → évaluation par rapport à la référence → registre de modèles → déploiement sur un serveur de modèles (batching, autoscaling). Les retours utilisateurs deviennent de nouvelles données d'entraînement.
- **Pourquoi** : ton et format cohérents, modèle plus petit et moins cher, batching à haut débit, passage à l'échelle selon la charge.
- **Exemple** : un bot de support entraîné sur 10 000 tickets, servi via vLLM.
- **Bénéfice** : utiliser le fine-tuning pour le style ou une compétence, et le RAG pour les faits récents. Souvent, on combine les deux.
