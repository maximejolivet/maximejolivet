# 🏗️ Backend architecture: 11 patterns every engineer should know

**Start here:** read 01 Monolithic first, then the pattern that solves your current problem.

Master distributed systems design with eleven patterns: how to split a system, how services talk, how to keep data consistent, and how to survive failures.

## 01 · Monolithic architecture: one deployable application

Everything lives in a single codebase, deployed as one unit, usually with one database. Modules call each other directly, inside the same process.

- **Flow**: client → one application (UI, business logic, data access) → one database. Every change means deploying the whole application.
- **Why**: simple to build, test, debug and deploy. No network calls between parts, one transaction can cover everything, low operational overhead.
- **Example**: place an order: the order module calls the payment and stock modules in the same process, inside one database transaction.
- **Benefit**: the fastest way to start, and often the right choice for a small team. Split it into services only when the pain is real (team size, scaling, deployment speed).
- **Watch out**: a growing monolith becomes tightly coupled and slow to deploy. Keep clear module boundaries (a "modular monolith") so a future split stays possible.

## 02 · Microservices: independent deployable services

Split one big app into small domain services. Each one is built, deployed and scaled on its own.

- **Flow**: client → API gateway (auth, routing) → User, Order, Payment and Catalog services. Each service owns its own database.
- **Why**: independent deployments, scale only what is under load, fault isolation, small autonomous teams.
- **Example**: Place order → API gateway → Order service → Orders DB.
- **Benefit**: ship faster with team autonomy, and scale only the services that need it.

## 03 · Event-driven: asynchronous messaging

A service publishes an event. Many consumers react to it independently, without waiting.

- **Flow**: Order service publishes `OrderPlaced` to an event broker (Kafka or RabbitMQ). Inventory, Email, Analytics and Notification services subscribe to it.
- **Why**: loose coupling, per-consumer scaling, failures stay isolated, real-time reactions.
- **Example**: `OrderPlaced` → stock reserved → email sent → metrics updated.
- **Benefit**: producers never need to know their consumers, so new reactions plug in without touching old code.

## 04 · CQRS: separate reads from writes

Commands change state. Queries read views. Keep the write model and the read model apart.

- **Flow**: client → command service → write DB (SQL, normalized). Events keep the read side in sync → query service → read DB (cache or NoSQL).
- **Why**: scale reads and writes separately, use query-optimized data models, keep domain logic clean, get faster and simpler reads.
- **Example**: `POST /order` → command → write DB. `GET /orders` → query → read DB.
- **Benefit**: tune and scale each side on its own, for fast queries and clean write logic.

## 05 · Saga: distributed transactions

A chain of local transactions. If one step fails, compensating actions undo the earlier ones.

- **Flow**: order → payment (T1) → inventory (T2) → shipping (T3). If the stock check fails, refund the payment (C2) and cancel the order (C1). An orchestrator or events coordinate the steps.
- **Why**: no distributed locks or two-phase commit, eventual consistency, each service keeps its own DB, a clear rollback path.
- **Example**: order → payment → stock (fails) → refund payment → cancel order.
- **Benefit**: data stays consistent across services without locks, 2PC or a shared database.

## 06 · Circuit breaker: fault tolerance

Wrap remote calls in a breaker. After repeated failures, it trips and fails fast. Then it recovers gradually.

- **States**: `CLOSED` (calls pass through) → `OPEN` after errors exceed the limit (calls are blocked, a fallback response is returned) → `HALF-OPEN` after a timeout (a trial call is sent). If the trial succeeds, the breaker returns to `CLOSED`.
- **Why**: prevents cascading failures, frees threads and connections, degrades gracefully, recovers automatically.
- **Example**: 5 failures → circuit `OPEN` → fallback → probe → `CLOSED`.
- **Benefit**: stops cascading failures and keeps the system responsive when a dependency struggles.

## 07 · Outbox pattern: reliable events

Save the business change and the event in the same database transaction. A separate relay publishes the stored events to the broker.

- **Flow**: the service writes the order and an `OrderPlaced` row in one commit. A relay reads the outbox table, publishes each event to the broker, then marks it as sent.
- **Why**: avoids "saved in the database but the event was lost" and "event sent but the transaction rolled back", without distributed transactions.
- **Example**: order row + outbox row committed together → relay publishes to Kafka.
- **Benefit**: the database and the published events never disagree.

## 08 · Retry with exponential backoff and jitter

On a transient error (timeout, HTTP 503), wait, retry, and wait longer each time. Add random jitter so clients don't all retry at once.

- **Flow**: wait about 1 s, then 2 s, then 4 s, with a random offset each time, up to a maximum number of attempts. Then give up or queue the work.
- **Why**: absorbs short outages without hammering a struggling service. Jitter prevents synchronized retry storms.
- **Example**: a payment call times out → retry after roughly 1 s, 2 s, 4 s → then queue it for later.
- **Benefit**: most transient failures resolve without the user noticing. Only retry operations that are safe to repeat.

## 09 · Bulkhead: isolate resources

Give each dependency its own pool of threads, connections or queue slots, like the watertight compartments of a ship.

- **Flow**: the reporting API gets 10 connections, checkout keeps its 50. A slow dependency can only use up its own pool.
- **Why**: one slow component cannot exhaust resources shared by the whole application.
- **Example**: reporting is slow, but checkout still accepts orders.
- **Benefit**: a single failing component no longer takes the whole system down.

## 10 · Strangler fig: migrate a legacy system gradually

Put a facade (proxy or gateway) in front of the legacy application. Move features one at a time to new services, and remove the old code once nothing routes to it anymore.

- **Flow**: `/invoices` goes to the new service, everything else still reaches the monolith. Repeat until the monolith is empty.
- **Why**: avoids a risky big-bang rewrite. Value ships incrementally, and each route can be rolled back on its own.
- **Example**: invoices migrated first, then customers, then orders.
- **Benefit**: a legacy system is replaced piece by piece while it keeps running.

## 11 · Idempotency keys: safe retries for writes

The client sends a unique `Idempotency-Key` header with a write request. The server stores the key and the result. A repeated request with the same key returns the stored result instead of running again.

- **Flow**: a payment `POST` times out. The client retries with the same key. The server charges once.
- **Why**: makes retries safe for operations that are not naturally idempotent, such as payments and order creation.
- **Example**: two identical requests with the same key → one order, one charge.
- **Benefit**: network failures cannot create duplicate orders or double charges.

---

# 🏗️ Architecture backend : 11 patterns que tout ingénieur doit connaître

**Commencer ici :** lis d'abord 01 Monolithe, puis le pattern qui résout ton problème actuel.

Maîtrisez la conception de systèmes distribués avec onze patterns : comment découper un système, comment les services communiquent, comment garder les données cohérentes et comment survivre aux pannes.

## 01 · Architecture monolithique : une seule application déployable

Tout vit dans une seule base de code, déployée en un seul bloc, généralement avec une seule base de données. Les modules s'appellent directement, dans le même processus.

- **Flux** : client → une seule application (interface, logique métier, accès aux données) → une seule base de données. Chaque modification implique de déployer toute l'application.
- **Pourquoi** : simple à construire, tester, déboguer et déployer. Pas d'appels réseau entre les parties, une seule transaction peut tout couvrir, faible charge opérationnelle.
- **Exemple** : passer commande : le module commandes appelle les modules paiement et stock dans le même processus, dans une seule transaction.
- **Bénéfice** : la façon la plus rapide de démarrer, et souvent le bon choix pour une petite équipe. On ne découpe en services que lorsque la douleur est réelle (taille de l'équipe, montée en charge, vitesse de déploiement).
- **Attention** : un monolithe qui grossit devient fortement couplé et lent à déployer. Gardez des frontières de modules claires (un « monolithe modulaire ») pour rendre un découpage futur possible.

## 02 · Microservices : services déployables indépendamment

Découpez une grosse application en petits services métier. Chacun est construit, déployé et mis à l'échelle de façon autonome.

- **Flux** : client → API gateway (authentification, routage) → services Utilisateurs, Commandes, Paiement et Catalogue. Chaque service possède sa propre base de données.
- **Pourquoi** : déploiements indépendants, mise à l'échelle uniquement de ce qui est sollicité, isolation des pannes, petites équipes autonomes.
- **Exemple** : passer commande → API gateway → service Commandes → base Commandes.
- **Bénéfice** : livrer plus vite avec l'autonomie des équipes, et ne faire évoluer que les services qui en ont besoin.

## 03 · Event-driven : messagerie asynchrone

Un service publie un événement. De nombreux consommateurs y réagissent indépendamment, sans attendre.

- **Flux** : le service Commandes publie `OrderPlaced` sur un broker d'événements (Kafka ou RabbitMQ). Les services Stock, Email, Analytics et Notifications s'y abonnent.
- **Pourquoi** : couplage faible, mise à l'échelle par consommateur, pannes isolées, réactions en temps réel.
- **Exemple** : `OrderPlaced` → stock réservé → email envoyé → métriques mises à jour.
- **Bénéfice** : les producteurs n'ont pas besoin de connaître leurs consommateurs, donc de nouvelles réactions s'ajoutent sans toucher au code existant.

## 04 · CQRS : séparer lectures et écritures

Les commandes modifient l'état. Les requêtes lisent des vues. On sépare le modèle d'écriture du modèle de lecture.

- **Flux** : client → service de commandes → base d'écriture (SQL, normalisée). Les événements synchronisent le côté lecture → service de requêtes → base de lecture (cache ou NoSQL).
- **Pourquoi** : faire évoluer lectures et écritures séparément, utiliser des modèles de données optimisés pour la lecture, garder une logique métier claire, obtenir des lectures plus rapides et plus simples.
- **Exemple** : `POST /order` → commande → base d'écriture. `GET /orders` → requête → base de lecture.
- **Bénéfice** : régler et faire évoluer chaque côté indépendamment, pour des requêtes rapides et une logique d'écriture claire.

## 05 · Saga : transactions distribuées

Une chaîne de transactions locales. Si une étape échoue, des actions de compensation annulent les étapes précédentes.

- **Flux** : commande → paiement (T1) → stock (T2) → expédition (T3). Si la vérification du stock échoue, rembourser le paiement (C2) et annuler la commande (C1). Un orchestrateur ou des événements coordonnent les étapes.
- **Pourquoi** : pas de verrous distribués ni de validation en deux phases, cohérence à terme, chaque service garde sa base, un chemin de retour arrière clair.
- **Exemple** : commande → paiement → stock (échec) → remboursement → annulation de la commande.
- **Bénéfice** : les données restent cohérentes entre services sans verrous, sans 2PC et sans base partagée.

## 06 · Circuit breaker : tolérance aux pannes

Encapsulez les appels distants dans un disjoncteur. Après des échecs répétés, il se déclenche et échoue immédiatement. Il se rétablit ensuite progressivement.

- **États** : `CLOSED` (les appels passent) → `OPEN` quand les erreurs dépassent la limite (les appels sont bloqués, une réponse de secours est renvoyée) → `HALF-OPEN` après un délai (un appel de test est envoyé). Si le test réussit, le disjoncteur revient à `CLOSED`.
- **Pourquoi** : empêche les pannes en cascade, libère threads et connexions, dégrade le service avec élégance, se rétablit automatiquement.
- **Exemple** : 5 échecs → circuit `OPEN` → réponse de secours → sonde → `CLOSED`.
- **Bénéfice** : arrête les pannes en cascade et garde le système réactif quand une dépendance faiblit.

## 07 · Boîte d'envoi (outbox) : événements fiables

On enregistre le changement métier et l'événement dans la même transaction de base de données. Un processus séparé publie ensuite les événements stockés sur le broker.

- **Flux** : le service écrit la commande et une ligne `OrderPlaced` dans un même commit. Un relais lit la table de boîte d'envoi, publie chaque événement sur le broker, puis le marque comme envoyé.
- **Pourquoi** : évite « enregistré en base mais événement perdu » et « événement envoyé mais transaction annulée », sans transactions distribuées.
- **Exemple** : ligne de commande + ligne de boîte d'envoi validées ensemble → le relais publie sur Kafka.
- **Bénéfice** : la base de données et les événements publiés ne se contredisent jamais.

## 08 · Retry avec backoff exponentiel et jitter

Sur une erreur passagère (timeout, HTTP 503), on attend puis on réessaie, avec une attente qui double à chaque fois. On ajoute un délai aléatoire (jitter) pour que les clients ne réessaient pas tous en même temps.

- **Flux** : attendre environ 1 s, puis 2 s, puis 4 s, avec un décalage aléatoire à chaque fois, jusqu'à un nombre maximal de tentatives. Ensuite, abandonner ou mettre le travail en file d'attente.
- **Pourquoi** : absorbe les coupures brèves sans surcharger un service en difficulté. Le jitter évite les « tempêtes » de nouvelles tentatives synchronisées.
- **Exemple** : un appel de paiement expire → nouvel essai après environ 1 s, 2 s, 4 s → mise en file d'attente.
- **Bénéfice** : la plupart des pannes passagères se résolvent sans que l'utilisateur ne s'en aperçoive. Ne réessayer que les opérations sans risque à répéter.

## 09 · Bulkhead : isoler les ressources

Chaque dépendance reçoit son propre pool de threads, de connexions ou de files d'attente, comme les compartiments étanches d'un navire.

- **Flux** : l'API de reporting reçoit 10 connexions, le paiement garde les 50 siennes. Une dépendance lente ne peut épuiser que son propre pool.
- **Pourquoi** : un composant lent ne peut pas épuiser les ressources partagées par toute l'application.
- **Exemple** : le reporting ralentit, mais la commande continue d'accepter des achats.
- **Bénéfice** : un seul composant défaillant ne fait plus tomber tout le système.

## 10 · Strangler fig : migrer progressivement un système legacy

On place une façade (proxy ou gateway) devant l'application legacy. On déplace les fonctionnalités une à une vers de nouveaux services, et on supprime l'ancien code quand plus rien ne l'appelle.

- **Flux** : `/invoices` part vers le nouveau service, le reste passe toujours par le monolithe. On répète jusqu'à vider le monolithe.
- **Pourquoi** : évite une réécriture risquée d'un seul coup. La valeur est livrée par étapes, et chaque route peut être annulée séparément.
- **Exemple** : factures migrées en premier, puis clients, puis commandes.
- **Bénéfice** : un système legacy est remplacé morceau par morceau pendant qu'il continue de tourner.

## 11 · Clés d'idempotence : des réessais sûrs pour les écritures

Le client envoie un en-tête `Idempotency-Key` unique avec une requête d'écriture. Le serveur mémorise la clé et le résultat. Une requête répétée avec la même clé renvoie le résultat mémorisé au lieu de s'exécuter à nouveau.

- **Flux** : un `POST` de paiement expire. Le client réessaie avec la même clé. Le serveur ne débite qu'une fois.
- **Pourquoi** : rend les réessais sûrs pour les opérations qui ne sont pas naturellement idempotentes, comme les paiements et la création de commandes.
- **Exemple** : deux requêtes identiques avec la même clé → une seule commande, un seul débit.
- **Bénéfice** : les coupures réseau ne peuvent pas créer de commandes en double ni de double débit.
