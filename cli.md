[Sommaire](README.md) | [Skills](skills.md) · [MCP](mcp.md) · [CLI](cli.md)

# Outils en ligne de commande (CLI)

Claude Code sait lancer des commandes dans votre terminal. Un CLI bien installé est souvent le meilleur outil : il ne coûte rien tant qu'on ne l'appelle pas (contrairement à un MCP, qui annonce ses outils à chaque session), son résultat est reproductible, et vous pouvez relancer la même commande vous-même. Cette page rassemble les CLI **installés et utilisés par l'auteur** qui servent à un débutant.

> **Fraîcheur.** Commandes d'installation vérifiées le **2026-12-19** sur la page officielle ou le README de chaque outil. Les versions citées sont celles mesurées par `--version` à cette date, pour repère seulement.
>
> **Réflexe.** Après chaque installation, vérifiez avec `<outil> --version` dans un nouveau terminal. Si la commande est introuvable, c'est presque toujours le `PATH` : fermez et rouvrez le terminal, puis l'application Claude.
>
> **Légende.** « En usage » : installé et utilisé par l'auteur à la date de vérification.

## Comment Claude Code s'en sert

Vous n'avez rien à brancher : Claude lance la commande par son outil Bash (ou PowerShell sous Windows), en vous demandant la permission la première fois. Pour éviter de valider dix fois la même commande sans danger, autorisez-la dans vos permissions (voir [securite-et-permissions.md](securite-et-permissions.md)). Gardez une demande de confirmation sur tout ce qui publie, supprime ou dépense.

## Format de chaque entrée

Rôle, Quand, Installation, Appel, Piège, Licence, Source.

---

## Le socle

### claude (en usage)
- **Rôle** : Claude Code lui-même, et ses sous-commandes utiles : `claude mcp` (serveurs MCP), `claude plugin` (plugins), `claude -p` (mode non interactif, pour un script), `claude doctor` (diagnostic).
- **Quand** : tout le temps. `claude doctor` au moindre doute sur l'installation.
- **Installation** : voir l'étape [00. Installation](parcours/00-installation.md) (installeur natif recommandé).
- **Appel** : `claude` dans le dossier du projet ; `claude -p "résume ce dépôt"` pour une réponse sans session interactive.
- **Piège** : `claude -p` dans un script agit sans vous demander à chaque étape : bornez ses permissions.
- **Licence** : propriétaire (Anthropic), conditions d'utilisation de Claude.
- **Source** : [code.claude.com/docs](https://code.claude.com/docs/en/overview)

### git (en usage)
- **Rôle** : l'historique de vos fichiers. Le filet de sécurité numéro un quand une IA modifie votre code.
- **Quand** : dès le premier projet. Un commit avant chaque grosse demande à Claude, et vous pouvez toujours revenir en arrière.
- **Installation** : [git-scm.com/downloads](https://git-scm.com/downloads)
- **Appel** : « fais un commit de ces changements avec un message clair » ; Claude lance `git status`, `git diff`, `git commit`.
- **Piège** : ne laissez jamais passer un `git push --force` ou un `git reset --hard` sans avoir compris ce qu'il efface.
- **Licence** : GPL-2.0.
- **Source** : [git-scm.com](https://git-scm.com)

### gh, GitHub CLI (en usage)
- **Rôle** : GitHub depuis le terminal : cloner, créer une pull request, lire une issue, suivre l'intégration continue, interroger l'API (`gh api`).
- **Quand** : dès que votre code vit sur GitHub. Pour un débutant, il remplace avantageusement le MCP GitHub.
- **Installation** : Windows : `winget install --id GitHub.cli --source winget` ; autres systèmes : voir le README. Puis `gh auth login`.
- **Appel** : « ouvre une pull request avec ces changements », « pourquoi la CI a échoué ? » ; Claude lance `gh pr create`, `gh run view`.
- **Piège** : `gh auth login` vous connecte avec vos droits complets. Relisez avant d'accepter une commande qui publie (PR, commentaire, release).
- **Licence** : MIT.
- **Source** : [github.com/cli/cli](https://github.com/cli/cli)

### Node.js, npm et npx (en usage)
- **Rôle** : l'environnement JavaScript. `npx` lance un outil sans l'installer durablement : c'est ainsi que démarrent la plupart des serveurs MCP et le CLI `skills`.
- **Quand** : dès que vous utilisez un MCP lancé par `npx` ou un projet web.
- **Installation** : [nodejs.org](https://nodejs.org/) (version LTS)
- **Appel** : `node --version`, `npx <outil>` ; Claude lance `npm install`, `npm run build`, `npm test`.
- **Piège** : `npx paquet@latest` exécute la dernière version publiée, sans relecture. Pour un usage durable, épinglez une version connue.
- **Licence** : Node.js : MIT ; npm et npx : Artistic-2.0.
- **Source** : [nodejs.org](https://nodejs.org/)

### Python, pip et uv (en usage)
- **Rôle** : l'environnement Python. `uv` gère versions de Python, environnements et paquets, très vite ; `uvx` lance un outil Python sans l'installer (comme `npx`).
- **Quand** : scripts, data, et les serveurs MCP écrits en Python.
- **Installation** : Python : [python.org/downloads](https://www.python.org/downloads/) ; uv sous Windows : `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`, sous macOS et Linux : `curl -LsSf https://astral.sh/uv/install.sh | sh`
- **Appel** : `uv run script.py`, `uvx <outil>` ; Claude crée l'environnement et installe les dépendances.
- **Piège** : installer des paquets dans le Python du système finit en conflits. Un environnement par projet (`uv venv`).
- **Licence** : Python : PSF ; uv : Apache-2.0 ou MIT.
- **Source** : [docs.astral.sh/uv](https://docs.astral.sh/uv/), [github.com/astral-sh/uv](https://github.com/astral-sh/uv)

## Lire et préparer des documents

### markitdown (en usage)
- **Rôle** : convertit PDF, Word, Excel, PowerPoint (et d'autres formats) en Markdown, que Claude lit beaucoup mieux et pour bien moins de contexte.
- **Quand** : avant de faire lire un document lourd à Claude. Gros gain de jetons.
- **Installation** : `pip install 'markitdown[pdf,docx,pptx,xlsx]'` (n'ajoutez que les formats utiles)
- **Appel** : `markitdown document.pdf -o document.md`, puis « lis document.md ».
- **Piège** : l'auteur a constaté le 2026-09-08 qu'une installation avec l'extra `[all]` pouvait résoudre vers une vieille version 0.0.x cassée. Vérifiez la version obtenue (`pip show markitdown`) et épinglez-la si besoin.
- **Licence** : MIT.
- **Source** : [github.com/microsoft/markitdown](https://github.com/microsoft/markitdown)

### repomix (en usage, via npx)
- **Rôle** : empaquette un dépôt entier dans un seul fichier pour l'IA, avec détection de secrets.
- **Quand** : faire analyser un dépôt complet, ou le partager avec un autre outil d'IA.
- **Installation** : rien à installer : `npx repomix@latest` (ou `npm install -g repomix`). Version MCP : voir [mcp.md](mcp.md#repomix-en-usage).
- **Appel** : `npx repomix@latest` à la racine du projet, puis « lis repomix-output.xml ».
- **Piège** : relisez le rapport de secrets avant de partager le fichier produit hors de votre poste.
- **Licence** : MIT.
- **Source** : [github.com/yamadashy/repomix](https://github.com/yamadashy/repomix)

## Installer des skills

### skills (npx skills) (en usage)
- **Rôle** : le gestionnaire de paquets des Agent Skills : chercher, installer, vérifier et mettre à jour des skills depuis un dépôt GitHub.
- **Quand** : installer une skill qui n'est pas publiée en plugin. Voir [skills.md](skills.md).
- **Installation** : rien à installer, il passe par `npx`.
- **Appel** : `npx skills find <mot-clé>`, `npx skills add <owner>/<repo> --skill <nom>`, `npx skills check`, `npx skills update`
- **Piège** : `add` sans option ouvre une sélection interactive ; `--all` installe toute la collection. Commencez par `--list` pour voir, puis `--skill <nom>` pour n'en prendre qu'une.
- **Licence** : MIT.
- **Source** : [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills), classement sur [skills.sh](https://skills.sh/)

## Tester et vérifier

### playwright-cli (en usage)
- **Rôle** : piloter un navigateur et écrire des tests de bout en bout, en ligne de commande. Détail et skill associée dans [skills.md](skills.md#microsoftplaywright-cli-en-usage).
- **Quand** : vérifier une page dans un vrai navigateur.
- **Installation** : `npm install -g @playwright/cli@latest` puis `playwright-cli install --skills`
- **Appel** : « vérifie dans le navigateur que la page d'accueil s'affiche ».
- **Piège** : les navigateurs se téléchargent à part (`playwright-cli install-browser`).
- **Licence** : Apache-2.0.
- **Source** : [github.com/microsoft/playwright-cli](https://github.com/microsoft/playwright-cli)

### codex, un deuxième avis (en usage)
- **Rôle** : le CLI de codage d'OpenAI. L'auteur s'en sert comme relecteur externe : un autre modèle relit un plan ou un diff, sans voir le raisonnement de Claude, ce qui révèle des angles morts.
- **Quand** : avant une décision structurante ou une livraison importante, pour un contre-regard indépendant.
- **Installation** : `npm install -g @openai/codex` ; intégration à Claude Code : `/plugin marketplace add openai/codex-plugin-cc` puis `/plugin install codex@openai-codex`, et `/codex:setup`
- **Appel** : `/codex:review` (relecture en lecture seule), `/codex:adversarial-review` (relecture critique)
- **Piège** : un deuxième avis reste un avis. Vérifiez chaque remarque dans le code avant de l'appliquer, et n'envoyez ni secret ni donnée personnelle à un service tiers.
- **Licence** : Apache-2.0.
- **Source** : [github.com/openai/codex](https://github.com/openai/codex), [github.com/openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc)

## Déployer

### vercel (en usage)
- **Rôle** : déployer un site ou une application web sur Vercel depuis le terminal, avec un lien de prévisualisation par déploiement.
- **Quand** : mettre en ligne un projet front (Next.js, Vite, site statique).
- **Installation** : `npm i -g vercel@latest` (Node.js 22 ou plus), puis `vercel login`
- **Appel** : `vercel` (prévisualisation en général), `vercel --prod` (production).
- **Piège** : selon le projet, le premier déploiement peut aller directement en production, même sans `--prod`. Gardez une confirmation sur toute commande de déploiement, et lisez la [doc de `vercel deploy`](https://vercel.com/docs/cli/deploy).
- **Licence** : Apache-2.0.
- **Source** : [github.com/vercel/vercel](https://github.com/vercel/vercel)

### wrangler (en usage)
- **Rôle** : le CLI de Cloudflare Workers : développer en local, déployer, gérer KV, D1, R2 et les secrets.
- **Quand** : un projet sur Cloudflare Workers ou Pages.
- **Installation** : rien à installer : `npx wrangler <commande>` (ou en dépendance du projet)
- **Appel** : `npx wrangler dev`, `npx wrangler deploy`
- **Piège** : Cloudflare publie aussi un nouveau CLI `cf` ; la skill `wrangler` de [cloudflare/skills](skills.md#cloudflareskills-en-usage) aide à choisir. Les secrets passent par `wrangler secret put`, jamais dans le code.
- **Licence** : Apache-2.0 ou MIT.
- **Source** : [github.com/cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk)

### supabase (en usage)
- **Rôle** : le CLI Supabase : base locale, migrations versionnées, génération de types, déploiement des fonctions.
- **Quand** : un projet Supabase dont le schéma doit vivre dans Git.
- **Installation** : `npm install -D supabase` dans le projet, puis `npx supabase <commande>`
- **Appel** : la première fois, `npx supabase init` puis `npx supabase start` (Docker Desktop, ou un autre moteur compatible, doit être lancé) ; ensuite `npx supabase migration new <nom>`, `npx supabase db push`
- **Piège** : `db push` applique vos migrations à la base distante. Relisez la migration et testez-la en local d'abord.
- **Licence** : MIT.
- **Source** : [github.com/supabase/cli](https://github.com/supabase/cli)

### docker (en usage)
- **Rôle** : faire tourner une application et ses services (base de données, cache) dans des conteneurs, à l'identique sur toutes les machines.
- **Quand** : un projet à plusieurs services, ou un serveur MCP distribué en image Docker.
- **Installation** : [docs.docker.com/get-started/get-docker](https://docs.docker.com/get-started/get-docker/)
- **Appel** : `docker compose up -d`, `docker ps`
- **Piège** : un conteneur lancé avec des volumes ou des privilèges larges voit vos fichiers. Lisez le `docker-compose.yml` d'un projet inconnu avant de le lancer.
- **Licence** : moteur Apache-2.0 ; Docker Desktop : licence commerciale au-delà d'une certaine taille d'entreprise.
- **Source** : [docs.docker.com](https://docs.docker.com/)

---

Un CLI indispensable manque ici ? [CONTRIBUTING.md](CONTRIBUTING.md). Pour les skills, voir [skills.md](skills.md) ; pour les connexions à des services, [mcp.md](mcp.md).
