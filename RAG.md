# 🧠 RAG: the 7 steps

**Start here:** read the 7 steps in order. If your RAG answers are wrong, start at the step that breaks.

A mind map of how a Retrieval-Augmented Generation (RAG) system is built, from raw files to evaluated answers.

## 01 · Ingest: turn raw files into clean, searchable text

- **Parsing**: pull text out of PDFs, slides, web pages, and tables.
- **Cleaning**: remove headers, footers, and repeated junk that confuses search.
- **Metadata**: save the title, source, date, and section with every piece.
- **Access tags**: mark who can see each document, so search respects that.
- **Sync**: when a document changes, update only its pieces, not everything.

## 02 · Chunk: split documents into small pieces

- **Fixed size**: same-size pieces, around 500 tokens (about 375 words). A good start.
- **Overlap**: repeat a little text between pieces, so no idea gets cut in half.
- **By structure**: split on headings, so each piece stays on one topic.
- **Semantic chunking**: split where the meaning changes, not at a fixed length.
- **Parent-child**: search small pieces, then give the model the section around them.

## 03 · Embed: turn each piece into a vector

- **Embedding model**: the model that turns text into numbers.
- **Dimensions**: how many numbers per vector. More can help, but costs memory.
- **Same model**: questions and documents must go through the same embedding model.
- **Batching**: embed thousands of pieces per call to save time and money.
- **Re-embedding**: with a new embedding model, every piece must be embedded again.

## 04 · Store: keep vectors where you can search them fast

- **Vector database**: stores the vectors and finds the ones closest to a question.
- **ANN index**: approximate nearest neighbour search (like HNSW). Very fast, nearly exact.
- **Quantization**: shrink vectors to save memory, and keep the full copy on disk.
- **Keyword index**: BM25 finds exact words, such as names, product codes, and error messages.
- **Metadata filters**: search only inside one team, date range, or document type.

## 05 · Retrieve: find the best pieces for this question

- **Query rewriting**: turn a vague question into a clearer search, or a few of them.
- **Hybrid search**: search by meaning and by exact words at the same time.
- **Top-k**: how many pieces you fetch. Too few misses the answer, too many adds noise.
- **RRF** (reciprocal rank fusion): merges the two result lists into one.
- **Reranking**: a second model reads the question with each piece and puts the best on top.

## 06 · Generate: the LLM writes the answer from the pieces

- **Context packing**: best pieces first, within what the model can read at once (its context window).
- **Grounded prompt**: tell the model to answer only from the pieces you gave it.
- **Citations**: link every claim back to the piece it came from.
- **"I don't know"**: no answer in the pieces? Say so instead of guessing.
- **Prompt caching**: keep fixed instructions first, so repeated calls cost less.

## 07 · Evaluate: check that search and answers are actually right

- **Golden set**: real questions with known right answers and sources.
- **Recall@k**: did the right piece show up in the top k results?
- **Faithfulness**: does the answer stick to the pieces, with nothing made up?
- **Answer relevance**: does it actually answer what was asked?
- **LLM as judge**: a model grades answers at scale. Spot-check it yourself.

---

**Where to look first:** wrong answers usually start in Chunk or Retrieve, not in the model. Check those before you switch LLMs.

---

# 🧠 RAG : les 7 étapes

**Commencer ici :** lis les 7 étapes dans l'ordre. Si tes réponses RAG sont fausses, commence à l'étape qui casse.

Une carte mentale de la façon dont un système RAG (Retrieval-Augmented Generation, génération augmentée par récupération) est construit, des fichiers bruts aux réponses évaluées.

## 01 · Ingest : transformer les fichiers bruts en texte propre et cherchable

- **Parsing** : extraire le texte des PDF, diaporamas, pages web et tableaux.
- **Cleaning** : supprimer en-têtes, pieds de page et éléments répétés qui brouillent la recherche.
- **Metadata** : enregistrer le titre, la source, la date et la section avec chaque morceau.
- **Access tags** : marquer qui peut voir chaque document, pour que la recherche le respecte.
- **Sync** : quand un document change, ne mettre à jour que ses morceaux, pas tout.

## 02 · Chunk : découper les documents en petits morceaux

- **Fixed size** : morceaux de taille fixe, environ 500 tokens (à peu près 375 mots). Un bon point de départ.
- **Overlap** : répéter un peu de texte entre les morceaux, pour qu'une idée ne soit pas coupée en deux.
- **By structure** : découper selon les titres, pour que chaque morceau reste sur un seul sujet.
- **Semantic chunking** : découper là où le sens change, pas à longueur fixe.
- **Parent-child** : chercher dans les petits morceaux, puis donner au modèle la section autour.

## 03 · Embed : transformer chaque morceau en vecteur

- **Embedding model** : le modèle qui transforme le texte en nombres.
- **Dimensions** : le nombre de valeurs par vecteur. Plus peut aider, mais coûte de la mémoire.
- **Same model** : les questions et les documents doivent passer par le même modèle d'embedding.
- **Batching** : embarquer des milliers de morceaux par appel pour gagner du temps et de l'argent.
- **Re-embedding** : avec un nouveau modèle d'embedding, chaque morceau doit être ré-embarqué.

## 04 · Store : garder les vecteurs là où on peut les chercher vite

- **Vector database** : stocke les vecteurs et trouve ceux les plus proches d'une question.
- **ANN index** : recherche approximative du plus proche voisin (comme HNSW). Très rapide, presque exacte.
- **Quantization** : réduire les vecteurs pour économiser la mémoire, en gardant la copie complète sur disque.
- **Keyword index** : BM25 trouve les mots exacts, comme les noms, codes produits et messages d'erreur.
- **Metadata filters** : chercher uniquement dans une équipe, une plage de dates ou un type de document.

## 05 · Retrieve : trouver les meilleurs morceaux pour cette question

- **Query rewriting** : transformer une question vague en recherche plus claire, ou en plusieurs.
- **Hybrid search** : chercher à la fois par sens et par mots exacts.
- **Top-k** : le nombre de morceaux récupérés. Trop peu rate la réponse, trop ajoute du bruit.
- **RRF** (reciprocal rank fusion) : fusionne les deux listes de résultats en une seule.
- **Reranking** : un second modèle lit la question avec chaque morceau et met les meilleurs en tête.

## 06 · Generate : le LLM rédige la réponse à partir des morceaux

- **Context packing** : les meilleurs morceaux en premier, dans la limite de ce que le modèle peut lire d'un coup (sa fenêtre de contexte).
- **Grounded prompt** : demander au modèle de répondre uniquement à partir des morceaux fournis.
- **Citations** : relier chaque affirmation au morceau d'où elle vient.
- **« I don't know »** : pas de réponse dans les morceaux ? Le dire au lieu de deviner.
- **Prompt caching** : garder les instructions fixes en premier, pour que les appels répétés coûtent moins cher.

## 07 · Evaluate : vérifier que la recherche et les réponses sont bien justes

- **Golden set** : de vraies questions avec des réponses et sources connues.
- **Recall@k** : le bon morceau est-il apparu dans les k premiers résultats ?
- **Faithfulness** : la réponse reste-t-elle fidèle aux morceaux, sans rien inventer ?
- **Answer relevance** : répond-elle vraiment à la question posée ?
- **LLM as judge** : un modèle note les réponses à grande échelle. Vérifie quelques-unes toi-même.

---

**Où regarder en premier :** les mauvaises réponses commencent généralement dans Chunk ou Retrieve, pas dans le modèle. Vérifie ces étapes avant de changer de LLM.

