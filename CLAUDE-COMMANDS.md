# CLAUDE CODE COMMANDS

**Start here:** type `/help` in a session, then search this page for the command you need.

Reference for Claude Code commands, with examples. Checked against Claude Code 2.1.327 (November 2026). For the full, up-to-date list, type `/help` in a session or read the [official commands reference](https://code.claude.com/docs/en/commands).

---

## SLASH COMMANDS (inside a session)

These are typed in the Claude Code prompt, starting with `/`.

### `/help`

Shows help and the list of available commands. Pass a command name to see its usage.

```
> /help
> /help compact
```

### `/clear`

Starts a new conversation with empty context. Use it when switching to an unrelated task, so old context does not pollute new answers. Aliases: `/reset`, `/new`.

```
> /clear
> /clear auth-refactor
```

The optional name labels the previous conversation in the `/resume` picker.

### `/compact`

Summarizes the conversation to free up context space, without erasing it. Use it on a long session that still needs its history.

```
> /compact
> /compact keep only the decisions about authentication
```

Anything after `/compact` is used as instructions for the summary.

### `/resume`

Reopens a previous session by ID or name, or from a list, so you can continue where you stopped.

```
> /resume
> /resume auth-refactor
```

### `/rename`

Renames the current session, so it is easy to find in `/resume`. Without a name, Claude generates one.

```
> /rename auth-refactor
```

### `/rewind`

Returns the conversation, the code or both to an earlier point. Aliases: `/checkpoint`, `/undo`.

```
> /rewind
```

### `/branch`

Creates a branch of the conversation at this point, to try another direction without losing the current one.

```
> /branch try-redis-cache
```

### `/btw`

Asks a side question about the session without adding it to the conversation.

```
> /btw which file holds the database configuration?
```

### `/model`

Switches the model and saves it as your default for new sessions. In the picker, press `s` on a row to switch for the current session only.

```
> /model
> /model fable
> /model opus
> /model sonnet
> /model haiku
```

Use a larger model for hard reasoning and a smaller one for quick, simple tasks.

### `/effort`

Sets how much effort the model puts into its work.

```
> /effort high
> /effort auto
> /effort status
```

Levels go from `low` to `xhigh`, then `max`. Available levels depend on the model.

### `/fast`

Turns fast mode on or off.

```
> /fast on
> /fast off
```

### `/plan`

Enters plan mode, where Claude proposes a plan before changing anything.

```
> /plan
> /plan migrate the API to Symfony 8
```

### `/goal`

Sets a condition. Claude keeps working across turns until it is met.

```
> /goal all tests in the api folder pass
> /goal clear
```

### `/background`

Detaches the session to run as a background agent, which frees the terminal.

```
> /background
> /background then open a draft pull request
```

### `/tasks`

Shows and manages the background work of the current session, such as shells and subagents.

```
> /tasks
```

### `/diff`

Reviews the changes in the working tree, including the edits Claude has made so far.

```
> /diff
```

### `/config`

Opens the settings screen (theme, verbosity, defaults and so on). Pass `key=value` to change a setting directly.

```
> /config
> /config theme=dark
```

### `/permissions`

Shows and edits which tools Claude can use without asking. Useful to allow a command you run often, such as tests.

```
> /permissions
```

In the list, you can add a rule such as `Bash(npm run test:*)` to allow test commands without a prompt each time.

### `/memory`

Edits the memory files (CLAUDE.md) that Claude reads at the start of each session, and manages auto memory. Use it to store project rules, such as "always use pnpm" or "answer in French".

```
> /memory
```

### `/init`

Analyzes the project and creates a CLAUDE.md file describing its structure, commands and conventions.

```
> /init
```

Run it once at the root of a new project.

### `/import`

Brings configuration from OpenAI Codex, Gemini CLI or Cursor into Claude Code.

```
> /import codex --dry-run
```

### `/agents`

Reminds you how to create subagents: ask Claude directly, or edit `.claude/agents/` or `~/.claude/agents/`. For example, a "security reviewer" agent that only reads code.

```
> /agents
```

### `/skills`

Lists the available skills, with a filter by name, description or source.

```
> /skills
```

### `/plugin`

Manages Claude Code plugins: browse, install, enable or remove them.

```
> /plugin
> /plugin list
```

### `/mcp`

Shows the connected MCP servers (external tools and services) and their status. Use it to check that an integration is working, to authenticate it or to reconnect it.

```
> /mcp
> /mcp reconnect all
```

### `/hooks`

Shows the configured hooks: shell commands that run automatically on events, such as after each file edit.

```
> /hooks
```

Example use: run a linter every time Claude edits a `.ts` file.

### `/add-dir`

Adds a folder to the session, so Claude can read and edit files there too. Useful when a project spans several folders.

```
> /add-dir ~/Sites/my-other-project
```

### `/cd`

Moves the session to another working directory and keeps the conversation.

```
> /cd ~/Sites/my-other-project
```

### `/context`

Shows how much of the context window is used and what takes up space. Use it when answers start to degrade in a long session.

```
> /context
```

### `/usage`

Shows the session cost, plan usage limits and activity stats. `/cost` and `/stats` are aliases.

```
> /usage
```

### `/insights`

Generates an HTML report on how you use Claude Code across your recent sessions.

```
> /insights
```

### `/status`

Opens the Status tab of the settings: version, model, account and connectivity.

```
> /status
```

### `/doctor`

Runs a setup checkup of the installation, settings, extensions and CLAUDE.md files, then proposes fixes that Claude applies after you confirm. Alias: `/checkup`.

```
> /doctor
```

### `/ide`

Connects Claude Code to your IDE (for example VS Code), so it can see the open file and the selection.

```
> /ide
```

### `/sandbox`

Turns sandbox mode on or off, on supported platforms.

```
> /sandbox
```

### `/remote-control`

Makes the session available from claude.ai or the Claude app, so you can follow it from another device.

```
> /remote-control
```

### `/teleport`

Pulls a cloud session into this terminal, with its branch and conversation. Alias: `/tp`.

```
> /teleport
```

### `/export` and `/copy`

`/export` saves the conversation as plain text. `/copy` copies the last response to the clipboard, or the Nth-latest one.

```
> /export session-notes.txt
> /copy
> /copy 2
```

### `/release-notes`

Shows the changelog in a version picker.

```
> /release-notes
```

### `/login` and `/logout`

Log in to or out of your Anthropic account.

```
> /login
> /logout
```

### `/exit`

Quits Claude Code. Alias: `/quit`.

```
> /exit
```

### REVIEW, VERIFICATION AND AUTOMATION

#### `/code-review`

Reviews the current diff, or a given PR, branch or path, and reports likely bugs. `/review` is an alias.

```
> /code-review
> /code-review 42
> /code-review high --fix
> /code-review 42 --comment
```

`42` is an example PR number. `--fix` applies the findings and `--comment` posts them on the PR.

#### `/ultrareview`

Runs a deep, multi-agent code review in a cloud sandbox.

```
> /ultrareview
> /ultrareview 42
```

#### `/security-review`

Security review of the changes on the current branch: injections, auth issues, data exposure.

```
> /security-review
```

#### `/simplify`

Reviews the modified code and applies cleanups: reuse, simpler logic, better performance. It does not hunt for bugs; use `/code-review` for that.

```
> /simplify
> /simplify src/components
```

#### `/run` and `/verify`

`/run` launches and drives your app to see a change working. `/verify` builds and runs the app to confirm that a change does what it should.

```
> /run
> /verify
```

#### `/debug`

Turns on debug logging for the session and troubleshoots issues from the log.

```
> /debug the MCP server does not start
```

#### `/batch`

Orchestrates a large change across the codebase, with work split and run in parallel.

```
> /batch replace moment.js with date-fns across the project
```

#### `/deep-research`

Searches the web, cross-checks sources and writes a cited report.

```
> /deep-research compare Vue and Svelte for a mobile-first app
```

#### `/fewer-permission-prompts`

Scans your past sessions for common read-only commands and adds an allowlist to the project settings.

```
> /fewer-permission-prompts
```

#### `/loop`

Runs a prompt or command again at a fixed interval while the session stays open. Useful to watch something.

```
> /loop 5m check whether the deployment has finished
> /loop 10m /code-review
```

`5m` and `10m` are intervals. Without an interval, Claude chooses the pace itself.

#### `/schedule`

Creates a scheduled cloud task (formerly routines) that runs on a cron schedule, or once at a given time. Alias: `/routines`.

```
> /schedule every Monday at 9am, summarize open PRs
> /schedule tomorrow at 3pm, remind me to check the production release
```

### REMOVED COMMANDS

| Command | Replacement |
| --- | --- |
| `/vim` | `/config`, then Editor mode |
| `/pr-comments` | Ask Claude directly to read the PR comments |
| `/ultraplan` | Plan mode, with `/plan` or `Shift+Tab` |

---

## TERMINAL COMMANDS (outside a session)

These are run directly in the shell.

### `claude`

Starts an interactive session in the current folder.

```bash
cd ~/Sites/maximejolivet
claude
```

### `claude "question"`

Starts a session with a first message already sent.

```bash
claude "explain the architecture of this project"
```

### `claude -p "question"`

Non-interactive mode: prints the answer and exits. Ideal in scripts and pipes.

```bash
claude -p "summarize this file in three points" < README.md
git diff | claude -p "write a commit message for these changes"
claude -p "list the TODOs" --output-format json
claude -p --max-turns 3 --max-budget-usd 5 "fix the type errors"
```

`--max-turns` and `--max-budget-usd` limit a run in this mode.

### `claude -c`

Resumes the most recent conversation in the current folder.

```bash
claude -c
```

### `claude -r`

Resumes a session by ID or name, or opens a picker to choose one.

```bash
claude -r
claude -r "auth-refactor" "finish this PR"
```

### `claude -n`

Names the session, so you can find and resume it later.

```bash
claude -n "auth-refactor"
```

### `claude -w`

Starts Claude in an isolated git worktree, under `.claude/worktrees/`. Useful to run several tasks in parallel.

```bash
claude -w feature-auth
```

### Session options

Set the model, effort, permission mode or extra folders at startup.

```bash
claude --model sonnet
claude --effort high
claude --permission-mode plan
claude --add-dir ../my-other-project
```

### `claude --bg`

Starts a session as a background agent and returns immediately.

```bash
claude --bg "run the test suite and fix the failures"
```

### `claude agents`

Opens the agent view, to monitor and dispatch parallel background sessions.

```bash
claude agents
```

### Background session commands

Attach to a background session, read its output, stop it, restart it or remove it from the list.

```bash
claude attach 7c5dcf5d
claude logs 7c5dcf5d
claude stop 7c5dcf5d
claude respawn 7c5dcf5d
claude rm 7c5dcf5d
```

`7c5dcf5d` is an example session ID.

### `claude update`

Updates Claude Code to the latest version.

```bash
claude update
```

### `claude install`

Installs or reinstalls the native binary, at a given version or channel.

```bash
claude install stable
claude install latest
```

### `claude auth`

Signs in or out, or shows the authentication status, from the terminal.

```bash
claude auth login
claude auth status --text
claude auth logout
```

### `claude mcp`

Manages MCP servers from the terminal. For example, lists them, adds one or runs its OAuth flow.

```bash
claude mcp list
claude mcp add my-server -- npx -y my-mcp-package
claude mcp login my-server
```

To keep tokens off the command line, `claude mcp add-json <name> -` reads the server's JSON from stdin.

### `claude plugin`

Manages plugins from the terminal. Alias: `claude plugins`.

```bash
claude plugin install code-review@claude-plugins-official
```

### `claude remote-control`

Starts a Remote Control server, to control Claude Code from claude.ai or the Claude app. Alias: `claude rc`.

```bash
claude remote-control
```

### `claude import`

Starts a session that brings configuration from other coding agents into Claude Code.

```bash
claude import codex --dry-run
```

### `claude ultrareview`

Runs an ultrareview without an interactive session and prints the findings. Useful in CI.

```bash
claude ultrareview 42 --json
```

### `claude setup-token`

Generates a long-lived OAuth token for CI and scripts. It requires a Claude subscription.

```bash
claude setup-token
```

### `claude doctor`

Prints read-only diagnostics of the installation and settings, without starting a session.

```bash
claude doctor
```

---

## USEFUL SHORTCUTS

### `!command`

Runs a shell command inside the session. The output is added to the conversation, so Claude can use it.

```
> !git status
> !npm run test
```

### `@file`

Adds a file to the context of your question, with path autocomplete.

```
> explain this component @src/components/Header.tsx
```

### `Shift+Tab`

Switches the permission mode: `default` (Manual), `acceptEdits` and `plan`, then `bypassPermissions` and `auto` where available.

```
[Shift+Tab] → auto-accept edits mode
```

### `Esc`

Interrupts the current response, for example when Claude goes in the wrong direction. The work done so far is kept.

### `Esc Esc`

With text in the prompt, clears the draft. With an empty prompt, opens rewind, to return to an earlier point in the conversation and retry from there.

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `?` | Show the shortcut help, on an empty prompt |
| `Ctrl+B` | Send running Bash commands and agents to the background |
| `Ctrl+G` | Edit the prompt in your default text editor |
| `Ctrl+L` | Redraw the screen |
| `Ctrl+O` | Open the transcript viewer, with tool details |
| `Ctrl+R` | Search the command history |
| `Ctrl+S` | Stash the prompt, or restore it |
| `Ctrl+T` | Show or hide Claude's task checklist |
| `Option+P` / `Alt+P` | Switch model without clearing the prompt |
| `Option+O` / `Alt+O` | Turn fast mode on or off |

On macOS, some `Option` shortcuts require setting Option as Meta in your terminal.

---

# COMMANDES CLAUDE CODE

**Commencer ici :** tape `/help` dans une session, puis cherche sur cette page la commande dont tu as besoin.

Référence des commandes de Claude Code, avec des exemples. Vérifiée avec Claude Code 2.1.327 (novembre 2026). Pour la liste complète et à jour, tape `/help` dans une session ou consulte la [référence officielle des commandes](https://code.claude.com/docs/en/commands).

---

## COMMANDES SLASH (dans une session)

Elles se tapent dans l'invite de Claude Code, en commençant par `/`.

### `/help`

Affiche l'aide et la liste des commandes disponibles. Passe le nom d'une commande pour voir son usage.

```
> /help
> /help compact
```

### `/clear`

Démarre une nouvelle conversation avec un contexte vide. À utiliser quand tu changes de sujet, pour que l'ancien contexte ne pollue pas les nouvelles réponses. Alias : `/reset`, `/new`.

```
> /clear
> /clear auth-refactor
```

Le nom facultatif étiquette la conversation précédente dans le sélecteur de `/resume`.

### `/compact`

Résume la conversation pour libérer de la place dans le contexte, sans l'effacer. À utiliser sur une longue session qui a encore besoin de son historique.

```
> /compact
> /compact ne garde que les décisions sur l'authentification
```

Tout ce qui suit `/compact` sert d'instructions pour le résumé.

### `/resume`

Rouvre une session précédente par son ID ou son nom, ou depuis une liste, pour reprendre où tu t'étais arrêté.

```
> /resume
> /resume auth-refactor
```

### `/rename`

Renomme la session en cours, pour la retrouver facilement dans `/resume`. Sans nom, Claude en génère un.

```
> /rename auth-refactor
```

### `/rewind`

Ramène la conversation, le code ou les deux à un point antérieur. Alias : `/checkpoint`, `/undo`.

```
> /rewind
```

### `/branch`

Crée une branche de la conversation à ce point, pour tester une autre piste sans perdre la courante.

```
> /branch try-redis-cache
```

### `/btw`

Pose une question annexe sur la session, sans l'ajouter à la conversation.

```
> /btw quel fichier contient la configuration de la base de données ?
```

### `/model`

Change de modèle et l'enregistre comme défaut pour les nouvelles sessions. Dans le sélecteur, appuie sur `s` sur une ligne pour ne changer que pour la session en cours.

```
> /model
> /model fable
> /model opus
> /model sonnet
> /model haiku
```

Utilise un modèle plus grand pour les raisonnements difficiles, et un plus petit pour les tâches rapides et simples.

### `/effort`

Règle l'effort que le modèle met dans son travail.

```
> /effort high
> /effort auto
> /effort status
```

Les niveaux vont de `low` à `xhigh`, puis `max`. Les niveaux disponibles dépendent du modèle.

### `/fast`

Active ou désactive le mode rapide.

```
> /fast on
> /fast off
```

### `/plan`

Passe en mode plan : Claude propose un plan avant de modifier quoi que ce soit.

```
> /plan
> /plan migrer l'API vers Symfony 8
```

### `/goal`

Fixe une condition. Claude continue de travailler sur plusieurs tours jusqu'à ce qu'elle soit remplie.

```
> /goal tous les tests du dossier api passent
> /goal clear
```

### `/background`

Détache la session pour qu'elle tourne en agent de fond, ce qui libère le terminal.

```
> /background
> /background puis ouvre une pull request en brouillon
```

### `/tasks`

Affiche et gère les tâches de fond de la session en cours, comme les shells et les sous-agents.

```
> /tasks
```

### `/diff`

Relit les modifications de l'arbre de travail, y compris les éditions faites par Claude jusqu'ici.

```
> /diff
```

### `/config`

Ouvre l'écran des réglages (thème, verbosité, valeurs par défaut, etc.). Passe `clé=valeur` pour changer un réglage directement.

```
> /config
> /config theme=dark
```

### `/permissions`

Affiche et modifie les outils que Claude peut utiliser sans demander. Utile pour autoriser une commande que tu lances souvent, comme les tests.

```
> /permissions
```

Dans la liste, tu peux ajouter une règle comme `Bash(npm run test:*)` pour autoriser les commandes de test sans demande à chaque fois.

### `/memory`

Modifie les fichiers de mémoire (CLAUDE.md) que Claude lit au début de chaque session, et gère la mémoire automatique. Sert à mémoriser les règles du projet, comme « utilise toujours pnpm » ou « réponds en français ».

```
> /memory
```

### `/init`

Analyse le projet et crée un fichier CLAUDE.md qui décrit sa structure, ses commandes et ses conventions.

```
> /init
```

À lancer une fois, à la racine d'un nouveau projet.

### `/import`

Importe la configuration de OpenAI Codex, Gemini CLI ou Cursor dans Claude Code.

```
> /import codex --dry-run
```

### `/agents`

Rappelle comment créer des sous-agents : demande directement à Claude, ou modifie `.claude/agents/` ou `~/.claude/agents/`. Par exemple, un agent « relecteur sécurité » qui ne fait que lire le code.

```
> /agents
```

### `/skills`

Liste les skills disponibles, avec un filtre par nom, description ou source.

```
> /skills
```

### `/plugin`

Gère les plugins Claude Code : parcourir, installer, activer ou supprimer.

```
> /plugin
> /plugin list
```

### `/mcp`

Affiche les serveurs MCP connectés (outils et services externes) et leur état. Sert à vérifier qu'une intégration fonctionne, à l'authentifier ou à la reconnecter.

```
> /mcp
> /mcp reconnect all
```

### `/hooks`

Affiche les hooks configurés : des commandes shell lancées automatiquement lors d'événements, comme après chaque modification de fichier.

```
> /hooks
```

Exemple d'usage : lancer un linter à chaque fois que Claude modifie un fichier `.ts`.

### `/add-dir`

Ajoute un dossier à la session, pour que Claude puisse aussi y lire et modifier des fichiers. Utile quand un projet s'étend sur plusieurs dossiers.

```
> /add-dir ~/Sites/mon-autre-projet
```

### `/cd`

Déplace la session vers un autre répertoire de travail, en gardant la conversation.

```
> /cd ~/Sites/mon-autre-projet
```

### `/context`

Affiche la part de la fenêtre de contexte utilisée et ce qui la remplit. À utiliser quand les réponses commencent à se dégrader dans une longue session.

```
> /context
```

### `/usage`

Affiche le coût de la session, les limites d'utilisation de ton forfait et les statistiques d'activité. `/cost` et `/stats` sont des alias.

```
> /usage
```

### `/insights`

Génère un rapport HTML sur ton utilisation de Claude Code à travers tes sessions récentes.

```
> /insights
```

### `/status`

Ouvre l'onglet Status des réglages : version, modèle, compte et connectivité.

```
> /status
```

### `/doctor`

Lance un diagnostic de l'installation, des réglages, des extensions et des fichiers CLAUDE.md, puis propose des corrections que Claude applique après ta confirmation. Alias : `/checkup`.

```
> /doctor
```

### `/ide`

Connecte Claude Code à ton IDE (par exemple VS Code), pour qu'il voie le fichier ouvert et la sélection.

```
> /ide
```

### `/sandbox`

Active ou désactive le mode bac à sable, sur les plateformes compatibles.

```
> /sandbox
```

### `/remote-control`

Rend la session accessible depuis claude.ai ou l'application Claude, pour la suivre depuis un autre appareil.

```
> /remote-control
```

### `/teleport`

Ramène une session cloud dans ce terminal, avec sa branche et sa conversation. Alias : `/tp`.

```
> /teleport
```

### `/export` et `/copy`

`/export` enregistre la conversation en texte brut. `/copy` copie la dernière réponse dans le presse-papiers, ou la N-ième plus récente.

```
> /export notes-session.txt
> /copy
> /copy 2
```

### `/release-notes`

Affiche le journal des modifications dans un sélecteur de versions.

```
> /release-notes
```

### `/login` et `/logout`

Connecte ou déconnecte ton compte Anthropic.

```
> /login
> /logout
```

### `/exit`

Quitte Claude Code. Alias : `/quit`.

```
> /exit
```

### REVUE, VÉRIFICATION ET AUTOMATISATION

#### `/code-review`

Relit le diff en cours, ou une PR, une branche ou un chemin donné, et signale les bugs probables. `/review` est un alias.

```
> /code-review
> /code-review 42
> /code-review high --fix
> /code-review 42 --comment
```

`42` est un numéro de PR donné en exemple. `--fix` applique les constats et `--comment` les publie sur la PR.

#### `/ultrareview`

Lance une revue de code approfondie, multi-agents, dans un bac à sable cloud.

```
> /ultrareview
> /ultrareview 42
```

#### `/security-review`

Revue de sécurité des modifications de la branche courante : injections, problèmes d'authentification, exposition de données.

```
> /security-review
```

#### `/simplify`

Relit le code modifié et applique des nettoyages : réutilisation, logique plus simple, meilleures performances. Il ne cherche pas les bugs ; utilise `/code-review` pour cela.

```
> /simplify
> /simplify src/components
```

#### `/run` et `/verify`

`/run` lance et pilote ton application pour voir une modification fonctionner. `/verify` construit et lance l'application pour confirmer qu'une modification fait ce qu'elle doit.

```
> /run
> /verify
```

#### `/debug`

Active les logs de débogage pour la session et dépanne les problèmes à partir du journal.

```
> /debug le serveur MCP ne démarre pas
```

#### `/batch`

Orchestre une modification importante dans toute la base de code, avec un travail découpé et exécuté en parallèle.

```
> /batch remplacer moment.js par date-fns dans tout le projet
```

#### `/deep-research`

Recherche sur le web, recoupe les sources et rédige un rapport sourcé.

```
> /deep-research comparer Vue et Svelte pour une app mobile-first
```

#### `/fewer-permission-prompts`

Analyse tes sessions passées à la recherche de commandes courantes en lecture seule, et ajoute une liste d'autorisations aux réglages du projet.

```
> /fewer-permission-prompts
```

#### `/loop`

Relance un prompt ou une commande à intervalle fixe tant que la session reste ouverte. Utile pour surveiller quelque chose.

```
> /loop 5m vérifie si le déploiement est terminé
> /loop 10m /code-review
```

`5m` et `10m` sont des intervalles. Sans intervalle, Claude choisit lui-même le rythme.

#### `/schedule`

Crée une tâche cloud planifiée (anciennement routines) qui s'exécute selon un planning cron, ou une seule fois à une heure donnée. Alias : `/routines`.

```
> /schedule chaque lundi à 9h, résume les PR ouvertes
> /schedule demain à 15h, rappelle-moi de vérifier la release de production
```

### COMMANDES SUPPRIMÉES

| Commande | Remplacement |
| --- | --- |
| `/vim` | `/config`, puis Editor mode |
| `/pr-comments` | Demande directement à Claude de lire les commentaires de la PR |
| `/ultraplan` | Mode plan, avec `/plan` ou `Shift+Tab` |

---

## COMMANDES TERMINAL (hors session)

Elles se lancent directement dans le shell.

### `claude`

Démarre une session interactive dans le dossier courant.

```bash
cd ~/Sites/maximejolivet
claude
```

### `claude "question"`

Démarre une session avec un premier message déjà envoyé.

```bash
claude "explique l'architecture de ce projet"
```

### `claude -p "question"`

Mode non interactif : affiche la réponse et quitte. Idéal dans les scripts et les pipes.

```bash
claude -p "résume ce fichier en trois points" < README.md
git diff | claude -p "écris un message de commit pour ces modifications"
claude -p "liste les TODO" --output-format json
claude -p --max-turns 3 --max-budget-usd 5 "corrige les erreurs de types"
```

`--max-turns` et `--max-budget-usd` limitent une exécution dans ce mode.

### `claude -c`

Reprend la conversation la plus récente dans le dossier courant.

```bash
claude -c
```

### `claude -r`

Reprend une session par son ID ou son nom, ou ouvre un sélecteur pour en choisir une.

```bash
claude -r
claude -r "auth-refactor" "termine cette PR"
```

### `claude -n`

Nomme la session, pour la retrouver et la reprendre plus tard.

```bash
claude -n "auth-refactor"
```

### `claude -w`

Démarre Claude dans un worktree git isolé, sous `.claude/worktrees/`. Utile pour mener plusieurs tâches en parallèle.

```bash
claude -w feature-auth
```

### Options de session

Règle le modèle, l'effort, le mode de permission ou des dossiers supplémentaires au démarrage.

```bash
claude --model sonnet
claude --effort high
claude --permission-mode plan
claude --add-dir ../mon-autre-projet
```

### `claude --bg`

Démarre une session en agent de fond et rend la main immédiatement.

```bash
claude --bg "lance la suite de tests et corrige les échecs"
```

### `claude agents`

Ouvre la vue des agents, pour suivre et lancer des sessions de fond en parallèle.

```bash
claude agents
```

### Commandes des sessions de fond

Se rattacher à une session de fond, lire sa sortie, l'arrêter, la relancer ou la retirer de la liste.

```bash
claude attach 7c5dcf5d
claude logs 7c5dcf5d
claude stop 7c5dcf5d
claude respawn 7c5dcf5d
claude rm 7c5dcf5d
```

`7c5dcf5d` est un ID de session donné en exemple.

### `claude update`

Met à jour Claude Code vers la dernière version.

```bash
claude update
```

### `claude install`

Installe ou réinstalle le binaire natif, à une version ou un canal donné.

```bash
claude install stable
claude install latest
```

### `claude auth`

Se connecte ou se déconnecte, ou affiche l'état de l'authentification, depuis le terminal.

```bash
claude auth login
claude auth status --text
claude auth logout
```

### `claude mcp`

Gère les serveurs MCP depuis le terminal. Par exemple, les lister, en ajouter un ou lancer son flux OAuth.

```bash
claude mcp list
claude mcp add mon-serveur -- npx -y mon-paquet-mcp
claude mcp login mon-serveur
```

Pour garder les jetons hors de la ligne de commande, `claude mcp add-json <nom> -` lit le JSON du serveur sur l'entrée standard.

### `claude plugin`

Gère les plugins depuis le terminal. Alias : `claude plugins`.

```bash
claude plugin install code-review@claude-plugins-official
```

### `claude remote-control`

Démarre un serveur Remote Control, pour piloter Claude Code depuis claude.ai ou l'application Claude. Alias : `claude rc`.

```bash
claude remote-control
```

### `claude import`

Démarre une session qui importe la configuration d'autres agents de codage dans Claude Code.

```bash
claude import codex --dry-run
```

### `claude ultrareview`

Lance une ultrareview sans session interactive et affiche les constats. Utile en CI.

```bash
claude ultrareview 42 --json
```

### `claude setup-token`

Génère un jeton OAuth longue durée pour la CI et les scripts. Nécessite un abonnement Claude.

```bash
claude setup-token
```

### `claude doctor`

Affiche un diagnostic en lecture seule de l'installation et des réglages, sans démarrer de session.

```bash
claude doctor
```

---

## RACCOURCIS UTILES

### `!commande`

Lance une commande shell dans la session. La sortie est ajoutée à la conversation, pour que Claude puisse l'utiliser.

```
> !git status
> !npm run test
```

### `@fichier`

Ajoute un fichier au contexte de ta question, avec l'autocomplétion du chemin.

```
> explique ce composant @src/components/Header.tsx
```

### `Shift+Tab`

Change le mode de permission : `default` (manuel), `acceptEdits` et `plan`, puis `bypassPermissions` et `auto` quand ils sont disponibles.

```
[Shift+Tab] → mode acceptation automatique des modifications
```

### `Esc`

Interrompt la réponse en cours, par exemple quand Claude part dans la mauvaise direction. Le travail déjà fait est conservé.

### `Esc Esc`

Avec du texte dans l'invite, efface le brouillon. Avec une invite vide, ouvre rewind, pour revenir à un point antérieur de la conversation et réessayer à partir de là.

### Raccourcis clavier

| Raccourci | Action |
| --- | --- |
| `?` | Affiche l'aide des raccourcis, sur une invite vide |
| `Ctrl+B` | Envoie les commandes Bash et les agents en cours en arrière-plan |
| `Ctrl+G` | Modifie l'invite dans ton éditeur de texte par défaut |
| `Ctrl+L` | Redessine l'écran |
| `Ctrl+O` | Ouvre la visionneuse de transcription, avec le détail des outils |
| `Ctrl+R` | Recherche dans l'historique des commandes |
| `Ctrl+S` | Met de côté l'invite, ou la restaure |
| `Ctrl+T` | Affiche ou masque la liste de tâches de Claude |
| `Option+P` / `Alt+P` | Change de modèle sans effacer l'invite |
| `Option+O` / `Alt+O` | Active ou désactive le mode rapide |

Sur macOS, certains raccourcis `Option` nécessitent de définir Option comme Meta dans ton terminal.
