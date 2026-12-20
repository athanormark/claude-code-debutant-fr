# AGENTS.md : mode d'emploi de ce dépôt pour un agent de code

Ce fichier s'adresse à un agent (Claude Code ou un autre outil) qui lit ce dépôt pour aider une personne qui débute. Il dit où trouver quoi, et comment s'en servir sans risque. Claude Code le reçoit par le `CLAUDE.md` voisin, qui l'importe (`@AGENTS.md`) ; les autres outils le lisent directement.

## Ce qu'est ce dépôt

Un guide en français pour débuter avec Claude Code : un parcours en sept étapes, un starter `.claude/`, des subagents prêts à l'emploi, et trois pages d'outillage vérifiées (skills, serveurs MCP, CLI) qui décrivent l'outillage réellement utilisé par l'auteur. Rien à compiler, rien à exécuter : ce sont des pages Markdown et des fichiers de configuration d'exemple.

## Où trouver quoi

| Besoin de la personne | Fichier |
|---|---|
| Apprendre dans l'ordre | `parcours/00-installation.md` à `parcours/07-aller-plus-loin.md` |
| Choisir entre skill, subagent, hook, MCP, plugin | `choisir-skill-subagent-mcp-plugin.md` |
| Installer une skill (méthode, design, plateformes, marketing) | `skills.md` |
| Brancher un service externe (doc à jour, navigateur, base, recherche) | `mcp.md` |
| Installer un outil en ligne de commande (git, gh, uv, markitdown, déploiement) | `cli.md` |
| Partir d'une configuration saine | `exemple-starter/` |
| Adopter un subagent | `agents/` et `agents/README.md` |
| Un terme inconnu | `glossaire.md` |
| Un message d'erreur | `faq-erreurs-frequentes.md` |
| Sécurité, permissions, secrets | `securite-et-permissions.md` |
| Toutes les ressources publiques, par domaine | `annuaire-par-domaine.md`, `ressources.md` |

## Comment utiliser les pages d'outillage

Chaque entrée de `skills.md`, `mcp.md` et `cli.md` suit le même format : **Rôle, Quand, Installation, Appel, Piège, Licence, Source**. Pour aider la personne :

0. Ce dépôt est un guide : n'installez rien dans son dossier. Avant toute installation, demandez dans quel projet installer et avec quelle portée (ce projet seulement, ou tous les projets de la personne).
1. Partez de son besoin, trouvez l'entrée dont le champ **Quand** correspond. S'il n'y en a pas, dites-le plutôt que d'inventer un outil.
2. Lisez le champ **Piège** à la personne avant de proposer l'installation.
3. Proposez la commande du champ **Installation** telle quelle, en remplaçant seulement les gabarits non secrets entre chevrons (`<votre-ref>`, `<chemin>`). Ne remplacez jamais un gabarit de secret (token, clé) par sa valeur : laissez la personne la placer dans une variable d'environnement ou passer par OAuth. Demandez son accord avant de lancer la commande : une installation modifie sa machine.
4. Après l'installation, vérifiez : `<outil> --version` pour un CLI, `claude mcp list` ou `/mcp` pour un serveur MCP, `/plugin` pour un plugin, la liste des skills (`/skills`, ou le dossier `.claude/skills/`) pour une skill. N'invoquez pas une skill juste pour vérifier qu'elle est là : l'invocation lance son traitement.
5. Montrez ensuite le champ **Appel** : c'est la phrase ou la commande qui s'en sert.

Les commandes ont été vérifiées à la date indiquée en tête de chaque page. Si une commande échoue, consultez le lien **Source** (le README amont fait foi) avant de chercher un contournement, et signalez l'écart (voir `CONTRIBUTING.md`).

## Règles à respecter

- **Une chose à la fois.** N'installez pas une collection entière quand une skill suffit : `npx skills add <dépôt> --list` pour voir, puis `npx skills add <dépôt> --skill <nom> -a claude-code` pour une seule skill. Sans `--skill`, l'outil ouvre une sélection interactive.
- **Lire avant d'installer.** Un plugin ou une skill peut apporter des hooks, des scripts ou un `.mcp.json` qui s'exécutent avec les droits de la personne. Ouvrez le dossier et résumez ce qu'il contient.
- **Aucun secret dans la conversation.** Une clé ou un jeton se passe par `-e`, `--header`, un fichier `.env` hors Git, ou mieux l'authentification OAuth du service. Ne les affichez pas, ne les écrivez pas dans un fichier versionné.
- **Lecture seule d'abord.** Pour un MCP qui touche une base ou un compte (Supabase, Cloudflare, GitHub), commencez en lecture seule quand c'est possible.
- **Confirmation sur l'irréversible.** Tout ce qui publie, déploie, supprime ou dépense passe par un accord explicite de la personne.
- **La doc officielle fait autorité** : [code.claude.com/docs](https://code.claude.com/docs/en/overview).

## Contribuer à ce dépôt

Texte en français correct (accents, ponctuation française), sans tiret long. Tout outil ajouté donne son lien, sa licence, une commande d'installation tirée de sa source et la date de vérification. Détail dans `CONTRIBUTING.md`.
