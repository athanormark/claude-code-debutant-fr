[Sommaire](README.md) | [Skills](skills.md) · [MCP](mcp.md) · [CLI](cli.md)

# Serveurs MCP : les connexions utiles

Un serveur MCP branche Claude Code sur un outil ou une donnée externe (doc à jour, navigateur, base de données, service web). Le principe est expliqué à l'étape [04. MCP](parcours/04-mcp.md). Cette page rassemble les serveurs **réellement utilisés par l'auteur**, plus quelques-uns pertinents pour débuter.

> **Fraîcheur.** Dépôts, licences et commandes vérifiés le **2026-12-19**, sur le README de chaque serveur et l'aide de `claude mcp add --help`.
>
> **Sécurité.** Un serveur MCP tourne avec vos accès et peut envoyer des données à un tiers. Avant d'en brancher un : d'où vient-il, à quoi accède-t-il, que fait-il de ce que vous lui envoyez ? Commencez en lecture seule quand le serveur le permet. Ne collez jamais une clé ou un jeton dans la conversation. Préférez l'authentification OAuth du serveur (`/mcp`) ; sinon, gardez la valeur dans une variable d'environnement de votre système et faites-y référence (`$MA_VARIABLE` dans la commande, `${MA_VARIABLE}` dans un `.mcp.json`). Une valeur tapée en clair reste dans l'historique du terminal et, avec `--scope project`, peut finir dans un fichier versionné.
>
> **Légende.** « En usage » : branché et utilisé par l'auteur à la date de vérification.

## Les gestes de base

| Geste | Commande |
|---|---|
| Ajouter un serveur distant (HTTP) | `claude mcp add --transport http <nom> <url>` |
| Ajouter un serveur local (stdio) | `claude mcp add <nom> -- <commande pour le lancer>` |
| Passer un secret (token, clé) | dans le fichier `.mcp.json`, écrire `"env": { "NOM_ATTENDU": "${NOM_VARIABLE}" }` : Claude Code lit la variable d'environnement au lancement, et le secret n'est jamais écrit en clair dans un fichier. Évitez `-e NOM=$VARIABLE` dans une commande : la valeur y est développée par votre terminal (et ne l'est pas du tout sous PowerShell, où il faut `$env:VARIABLE`), puis enregistrée en clair dans la configuration. |
| Choisir la portée | `--scope local` (défaut : vous, ce projet), `--scope user` (vous, tous vos projets), `--scope project` (fichier `.mcp.json` partagé avec l'équipe) |
| Voir l'état des serveurs | `claude mcp list`, ou `/mcp` dans une session (c'est aussi là qu'on s'authentifie) |
| Retirer un serveur | `claude mcp remove <nom>` |

Sous Windows natif, si un serveur lancé par `npx` ne démarre pas, encapsulez la commande : `claude mcp add <nom> -- cmd /c npx -y <paquet>` (forme recommandée pour Windows par le README du serveur Sequential Thinking, et celle de la configuration de l'auteur).

Chaque MCP branché annonce ses outils à chaque session et consomme un peu de contexte. Branchez ce qui sert, retirez ce qui dort.

## Format de chaque entrée

Rôle, Quand, Installation, Appel, Piège, Licence, Source.

---

## Pour bien coder

### Context7 (en usage)
- **Rôle** : récupère la documentation à jour d'une bibliothèque, d'un framework ou d'un SDK, pour éviter les API inventées ou périmées.
- **Quand** : avant d'écrire du code qui utilise une bibliothèque, surtout une version récente. Le MCP le plus utile pour débuter.
- **Installation** : `/plugin install context7@claude-plugins-official`, ou l'assistant officiel `npx ctx7 setup` (il demande Node.js 22.13 ou plus récent ; choisissez Claude Code comme cible et le mode MCP, l'assistant propose aussi un mode sans MCP)
- **Appel** : « vérifie dans la doc à jour de Next.js comment… », ou ajoutez « utilise context7 » à votre demande.
- **Piège** : sans clé, les limites d'usage sont plus basses ; une clé gratuite les relève. L'assistant `npx ctx7 setup` s'authentifie et crée la clé pour vous : ne la recopiez nulle part.
- **Licence** : MIT.
- **Source** : [github.com/upstash/context7](https://github.com/upstash/context7)

### Sequential Thinking (en usage)
- **Rôle** : un outil de réflexion pas à pas, qui aide le modèle à découper et réviser un raisonnement long.
- **Quand** : un problème à plusieurs étapes où l'on veut un raisonnement explicite et révisable.
- **Installation** : `claude mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking` (sous Windows : `-- cmd /c npx -y @modelcontextprotocol/server-sequential-thinking`)
- **Appel** : « réfléchis étape par étape avec sequential-thinking ».
- **Piège** : utile sur les problèmes complexes seulement ; sur une question simple, il rallonge sans rien apporter.
- **Licence** : voir le dépôt (licence propre à chaque serveur du dépôt de référence).
- **Source** : [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) (dossier `src/sequentialthinking`)

### Repomix (en usage)
- **Rôle** : compresse un dépôt entier (local ou GitHub) en un seul fichier optimisé pour l'IA, avec détection de secrets intégrée.
- **Quand** : comprendre un gros dépôt inconnu, ou analyser un dépôt GitHub sans le cloner.
- **Installation** : `claude mcp add repomix -- npx -y repomix --mcp`, ou le plugin : `/plugin marketplace add yamadashy/repomix` puis `/plugin install repomix-mcp@repomix`
- **Appel** : « empaquette ce dépôt avec repomix et résume son architecture ».
- **Piège** : sur un très gros dépôt, le fichier produit dépasse vite la fenêtre de contexte. Demandez une compression ou un filtrage par dossier.
- **Licence** : MIT.
- **Source** : [github.com/yamadashy/repomix](https://github.com/yamadashy/repomix)

### GitHub
- **Rôle** : gérer dépôts, issues, pull requests et actions depuis Claude Code.
- **Quand** : quand vous travaillez beaucoup avec GitHub et voulez plus que ce que fait déjà le CLI `gh`.
- **Installation** : `/plugin install github@claude-plugins-official`, ou en local avec Docker, dans le `.mcp.json` du projet : `{ "mcpServers": { "github": { "command": "docker", "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "-e", "GITHUB_READ_ONLY=1", "ghcr.io/github/github-mcp-server"], "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PAT}" } } } }` (le token est lu au lancement dans la variable `GITHUB_PAT` de votre environnement ; `GITHUB_READ_ONLY=1` démarre en lecture seule)
- **Appel** : « liste les issues ouvertes de ce dépôt », « ouvre une PR avec ces changements ».
- **Piège** : demande un token GitHub. Créez un token dédié, aux droits minimaux, limité aux dépôts utiles, et gardez la lecture seule (`GITHUB_READ_ONLY=1` dans la configuration ci-dessus) tant que vous n'avez pas besoin d'écrire. L'auteur s'en passe et utilise le [CLI `gh`](cli.md#gh-github-cli-en-usage), qui suffit pour débuter.
- **Licence** : MIT.
- **Source** : [github.com/github/github-mcp-server](https://github.com/github/github-mcp-server)

## Navigateur et tests

### Playwright (en usage)
- **Rôle** : pilote un vrai navigateur (ouvrir, cliquer, remplir, lire la page) depuis Claude Code.
- **Quand** : vérifier qu'une page fonctionne, reproduire un bug d'interface, remplir un parcours de test.
- **Installation** : `claude mcp add playwright -- npx -y @playwright/mcp@latest`
- **Appel** : « ouvre localhost:3000 et vérifie que le formulaire s'envoie ».
- **Piège** : le navigateur piloté a accès à ce que vous lui ouvrez. Ne l'utilisez pas connecté à vos comptes personnels pour un test.
- **Licence** : Apache-2.0.
- **Source** : [github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

### Chrome DevTools (en usage)
- **Rôle** : les outils de développement de Chrome pour l'agent : console, réseau, performances (Core Web Vitals, audit Lighthouse), captures.
- **Quand** : déboguer une page lente ou qui plante, mesurer les performances.
- **Installation** : `claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest`, ou avec ses skills : `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp` puis `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`
- **Appel** : « mesure le LCP de cette page et dis-moi ce qui le ralentit ».
- **Piège** : si vous l'aviez déjà installé par `claude mcp add`, retirez cette configuration avant de passer au plugin, sinon il tourne en double. Par défaut, il envoie des statistiques d'usage à Google, et ses mesures de performance peuvent transmettre les adresses testées au service CrUX de Google : ajoutez `--no-usage-statistics --no-performance-crux` après `chrome-devtools-mcp@latest` si vous travaillez sur des pages privées.
- **Licence** : BSD-3-Clause.
- **Source** : [github.com/ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

## Recherche et données publiques

### Exa (en usage)
- **Rôle** : recherche web et lecture de pages à jour, pensées pour les agents.
- **Quand** : une question d'actualité, une vérification de fait, une veille.
- **Installation** : `claude mcp add --transport http exa https://mcp.exa.ai/mcp`
- **Appel** : « cherche sur le web les annonces de cette semaine sur… et donne les sources ».
- **Piège** : vérifiez les sources citées avant de les reprendre : une recherche web ramène aussi du contenu faux ou périmé.
- **Licence** : MIT.
- **Source** : [github.com/exa-labs/exa-mcp-server](https://github.com/exa-labs/exa-mcp-server)

### data.gouv.fr (en usage)
- **Rôle** : interroge les jeux de données publics français (entreprises, statistiques, données réglementaires) de data.gouv.fr.
- **Quand** : besoin d'une donnée publique officielle française, sourcée et datée.
- **Installation** : `claude mcp add --transport http datagouv https://mcp.data.gouv.fr/mcp`
- **Appel** : « trouve sur data.gouv.fr le jeu de données des… et résume ses colonnes ».
- **Piège** : aucune authentification, donc rien de privé à lui envoyer. Citez toujours le jeu de données et sa date de mise à jour.
- **Licence** : MIT.
- **Source** : [github.com/datagouv/datagouv-mcp](https://github.com/datagouv/datagouv-mcp)

### Droit français (Légifrance, Judilibre) (en usage)
- **Rôle** : recherche dans les textes de loi (Légifrance) et la jurisprudence (Judilibre) par les API publiques officielles.
- **Quand** : retrouver un article de loi ou une décision, avec sa source.
- **Installation** : créez d'abord un compte sur [piste.gouv.fr](https://piste.gouv.fr/) (gratuit, activation en quelques jours), clonez le dépôt, lancez `install.ps1` (Windows) ou `install.sh`, renseignez le fichier `.env` d'après `.env.example`, puis déclarez-le : `claude mcp add droit-francais -- <python-de-l-environnement> <dossier-du-serveur>/droit_francais_MCP.py`
- **Appel** : « cherche dans Légifrance l'article du Code de commerce sur… ».
- **Piège** : projet personnel peu actif (dernier commit en novembre 2025). Vérifiez toujours le texte sur le site officiel avant de vous y fier ; ce n'est pas un avis juridique.
- **Licence** : MIT.
- **Source** : [github.com/jmtanguy/droit-francais-mcp](https://github.com/jmtanguy/droit-francais-mcp)

### Google Search Console (en usage)
- **Rôle** : lit vos données Search Console (clics, impressions, positions, indexation, sitemaps).
- **Quand** : seulement si vous suivez le référencement d'un site que vous gérez.
- **Installation** : créez un identifiant OAuth « application de bureau » dans Google Cloud (voir le README), puis `claude mcp add gsc -e GSC_OAUTH_CLIENT_SECRETS_FILE=<chemin>/client_secrets.json -- uvx mcp-search-console` (demande [uv](cli.md#python-pip-et-uv-en-usage))
- **Appel** : « quelles pages ont perdu des clics ce mois-ci ? ».
- **Piège** : le fichier d'identifiants OAuth est un secret : hors de tout dépôt Git, jamais dans la conversation. Laissez désactivés les outils d'ajout et de suppression tant que vous n'en avez pas besoin.
- **Licence** : MIT.
- **Source** : [github.com/AminForou/mcp-gsc](https://github.com/AminForou/mcp-gsc)

## Plateformes

### Supabase (en usage)
- **Rôle** : lit et administre un projet Supabase : tables, migrations, politiques RLS, fonctions, journaux, conseils de sécurité.
- **Quand** : un projet Supabase, pour travailler sur l'état réel de la base plutôt que de deviner.
- **Installation** : `claude mcp add --transport http supabase "https://mcp.supabase.com/mcp?project_ref=<votre-ref>&read_only=true"` puis `/mcp` pour vous authentifier
- **Appel** : « liste les tables et dis-moi lesquelles n'ont pas de RLS ».
- **Piège** : gardez `read_only=true` et limitez à un projet (`project_ref`) tant que vous débutez. Jamais sur une base de production sans filet.
- **Licence** : Apache-2.0.
- **Source** : [github.com/supabase/mcp](https://github.com/supabase/mcp)

### n8n (en usage)
- **Rôle** : construire, valider et exécuter des workflows n8n depuis Claude Code. Deux voies : le serveur MCP intégré à n8n (celui de votre instance), ou le serveur communautaire `n8n-mcp` (doc des nœuds, validation, modèles).
- **Quand** : vous automatisez avec n8n.
- **Installation** : serveur intégré : `claude mcp add --transport http n8n-mcp https://<votre-domaine-n8n>/mcp-server/http` puis `/mcp` pour vous authentifier (OAuth) ; activation du serveur et variante par jeton dans la [doc n8n](https://docs.n8n.io/advanced-ai/accessing-n8n-mcp-server/) ; serveur communautaire, documentation des nœuds seule : `claude mcp add n8n-docs -e MCP_MODE=stdio -e LOG_LEVEL=error -e DISABLE_CONSOLE_OUTPUT=true -- npx n8n-mcp` (gestion des workflows : ajouter `N8N_API_URL` et `N8N_API_KEY`, voir son guide Claude Code)
- **Appel** : « crée un workflow qui… puis valide-le ».
- **Piège** : les deux serveurs portent souvent le même nom `n8n-mcp` dans les exemples, mais ce sont deux projets distincts. Testez sur une instance de test, pas sur vos workflows de production.
- **Licence** : MIT (serveur communautaire) ; serveur intégré : licence de n8n.
- **Source** : [docs.n8n.io](https://docs.n8n.io/advanced-ai/accessing-n8n-mcp-server/), [github.com/czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp)

### Cloudflare (en usage)
- **Rôle** : serveurs officiels Cloudflare : API complète (Workers, DNS, D1, KV, R2) et documentation à jour.
- **Quand** : un projet hébergé sur Cloudflare.
- **Installation** : `claude mcp add --transport http cloudflare https://mcp.cloudflare.com/mcp` (et pour la doc seule : `claude mcp add --transport http cloudflare-docs https://docs.mcp.cloudflare.com/mcp`)
- **Appel** : « liste mes Workers et leurs routes ».
- **Piège** : le serveur API peut modifier votre compte (DNS, déploiements). Lisez chaque action proposée avant de l'accepter.
- **Licence** : Apache-2.0.
- **Source** : [github.com/cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)

### 21st (en usage)
- **Rôle** : bibliothèque de composants d'interface (React, shadcn), de thèmes et de sections de vraies pages, interrogeable depuis Claude Code.
- **Quand** : concevoir une page ou un composant à partir d'exemples réels plutôt que d'une page blanche.
- **Installation** : `npx @21st-dev/cli@latest init --client claude` (clé gratuite sur [21st.dev/mcp](https://21st.dev/mcp))
- **Appel** : « trouve des sections de tarifs pour un logiciel et montre-m'en trois ».
- **Piège** : reprenez la structure, pas l'identité visuelle d'une autre marque. Certaines fonctions consomment des crédits.
- **Licence** : ISC (ancien paquet `magic-mcp`).
- **Source** : [github.com/21st-dev/magic-mcp](https://github.com/21st-dev/magic-mcp), [21st.dev/mcp](https://21st.dev/mcp)

### Connecteurs claude.ai (en usage)
- **Rôle** : des serveurs MCP hébergés, ajoutés une fois à votre compte Claude et disponibles dans Claude Code : messagerie, agenda, stockage de fichiers, tableurs, transcription de réunions, paiement, hébergement.
- **Quand** : brancher un service grand public sans rien installer, avec une connexion OAuth.
- **Installation** : dans claude.ai, Réglages puis Connecteurs ; ou depuis le terminal : `claude mcp add --web <nom> <url-du-serveur>` (compte payant)
- **Appel** : « résume mes e-mails non lus de ce matin », « ajoute un rendez-vous jeudi à 10 h ».
- **Piège** : un connecteur agit avec votre compte. Les actions qui envoient, publient ou suppriment doivent toujours passer par votre confirmation.
- **Licence** : selon chaque service.
- **Source** : [code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)

---

Pour aller plus loin : le catalogue de référence [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) et le standard [modelcontextprotocol.io](https://modelcontextprotocol.io). Une connexion solide manque ici ? [CONTRIBUTING.md](CONTRIBUTING.md).
