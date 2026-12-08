# 🤖 AI agents: the 7 pillars

**Start here:** read the 7 pillars in order, then find the one your current agent lacks.

A mind map of how an AI agent is engineered, from the prompt to the evals.
## 01 · Prompt engineering: how you ask the model

- **System prompt**: the standing instructions the model reads before every task.
- **Clear rules**: say what to do and what never to do, in plain words.
- **Examples**: show one or two good answers. Models copy patterns fast.
- **Output format**: ask for JSON or a fixed shape your code can read.
- **Order**: stable instructions first, the user's request last.

## 02 · Context engineering: what the model sees at each step

- **Retrieval (RAG)**: pull in only the documents this step needs.
- **Memory**: notes the agent saves and reads back across sessions.
- **Tool results**: keep the useful part, drop the 10,000-row dump.
- **Compaction**: summarise old turns when the context window fills up.
- **Context rot**: long, messy context makes answers worse. Keep it lean.

## 03 · Tool engineering: what the agent can actually do

- **Clear names**: one job per tool, named like an action: `search_orders`.
- **Descriptions**: the model picks tools by reading these. Write them well.
- **Input schema**: typed inputs, so a wrong call fails fast.
- **MCP**: Model Context Protocol, one standard way to plug tools in.
- **Helpful errors**: say what went wrong and how to fix it, so the agent can retry.

## 04 · Harness engineering: the code around the model that runs it safely

- **Sandbox**: run its code and commands where they can't break things.
- **Permissions**: what it can do alone, and what needs your approval.
- **State and files**: where it keeps its plan and progress between steps.
- **Retries, timeouts**: recover when a model or tool call fails.
- **Budgets**: caps on tokens, cost and time for each task.

## 05 · Loop engineering: when the agent keeps going, and when it stops

- **Agent loop**: think, call a tool, read the result, repeat.
- **Stop conditions**: a real check for "done", not just the model saying so.
- **Max steps**: a hard limit, so a confused agent can't run forever.
- **Verify step**: run the tests or check the output before finishing.
- **Loop detection**: spot the same failing call on repeat, and break out.

## 06 · Graph engineering: which step runs next, and who runs it

- **Nodes and edges**: each step is a node. Edges decide what comes next.
- **Routing**: send each request down the right path.
- **Parallel branches**: run steps that don't depend on each other at once.
- **Subagents**: hand a subtask to a fresh agent with its own context.
- **Human approval**: pause for a yes before anything risky.

## 07 · Evals: how you know it's actually working

- **Eval set**: real tasks with known good outcomes.
- **Traces**: every step, tool call and token, recorded.
- **LLM as judge**: a model grades outputs at scale. Spot-check it yourself.
- **Regression tests**: rerun the eval set on every prompt or model change.
- **Cost and latency**: track both for each task, not just accuracy.

---

**Where to look first:** if the agent goes wrong, check Context and Loop before you rewrite the prompt again.

---

# 🤖 Agents IA : les 7 piliers

**Commencer ici :** lis les 7 piliers dans l'ordre, puis repère celui qui manque à ton agent actuel.

Une carte mentale de la façon dont un agent IA est conçu, du prompt aux évaluations.
## 01 · Prompt engineering : comment tu demandes au modèle

- **System prompt** : les instructions permanentes que le modèle lit avant chaque tâche.
- **Clear rules** : dire ce qu'il faut faire et ce qu'il ne faut jamais faire, en mots simples.
- **Examples** : montrer une ou deux bonnes réponses. Les modèles copient vite les motifs.
- **Output format** : demander du JSON ou une forme fixe que ton code peut lire.
- **Order** : instructions stables en premier, la demande de l'utilisateur en dernier.

## 02 · Context engineering : ce que le modèle voit à chaque étape

- **Retrieval (RAG)** : ne charger que les documents dont cette étape a besoin.
- **Memory** : les notes que l'agent sauvegarde et relit d'une session à l'autre.
- **Tool results** : garder la partie utile, jeter le dump de 10 000 lignes.
- **Compaction** : résumer les anciens échanges quand la fenêtre de contexte se remplit.
- **Context rot** : un contexte long et désordonné dégrade les réponses. Le garder léger.

## 03 · Tool engineering : ce que l'agent peut réellement faire

- **Clear names** : un seul travail par outil, nommé comme une action : `search_orders`.
- **Descriptions** : le modèle choisit les outils en lisant ces descriptions. Les soigner.
- **Input schema** : des entrées typées, pour qu'un mauvais appel échoue vite.
- **MCP** : Model Context Protocol, une façon standard de brancher des outils.
- **Helpful errors** : dire ce qui a échoué et comment corriger, pour que l'agent puisse réessayer.

## 04 · Harness engineering : le code autour du modèle qui le fait tourner en sécurité

- **Sandbox** : exécuter son code et ses commandes là où ils ne peuvent rien casser.
- **Permissions** : ce qu'il peut faire seul, et ce qui nécessite ton approbation.
- **State and files** : où il garde son plan et sa progression entre les étapes.
- **Retries, timeouts** : se rétablir quand un appel de modèle ou d'outil échoue.
- **Budgets** : plafonds de tokens, de coût et de temps pour chaque tâche.

## 05 · Loop engineering : quand l'agent continue, et quand il s'arrête

- **Agent loop** : réfléchir, appeler un outil, lire le résultat, recommencer.
- **Stop conditions** : une vraie vérification de la fin, pas seulement le modèle qui l'affirme.
- **Max steps** : une limite stricte, pour qu'un agent confus ne tourne pas indéfiniment.
- **Verify step** : lancer les tests ou vérifier la sortie avant de conclure.
- **Loop detection** : repérer le même appel en échec répété, et en sortir.

## 06 · Graph engineering : quelle étape s'exécute ensuite, et qui l'exécute

- **Nodes and edges** : chaque étape est un nœud. Les arêtes décident de la suite.
- **Routing** : envoyer chaque requête sur le bon chemin.
- **Parallel branches** : exécuter en même temps les étapes qui ne dépendent pas les unes des autres.
- **Subagents** : confier une sous-tâche à un agent neuf, avec son propre contexte.
- **Human approval** : faire une pause pour un oui avant toute action risquée.

## 07 · Evals : comment savoir que ça marche vraiment

- **Eval set** : de vraies tâches dont on connaît les bons résultats.
- **Traces** : chaque étape, appel d'outil et token, enregistrés.
- **LLM as judge** : un modèle note les sorties à grande échelle. Vérifie quelques-unes toi-même.
- **Regression tests** : relancer le jeu d'évaluation à chaque changement de prompt ou de modèle.
- **Cost and latency** : suivre le coût et la latence pour chaque tâche, pas seulement la justesse.

---

**Où regarder en premier :** si l'agent part dans le mauvais sens, vérifie Context et Loop avant de réécrire à nouveau le prompt.
