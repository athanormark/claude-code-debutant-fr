[Sommaire](README.md) | [Skills](skills.md) · [MCP](mcp.md) · [CLI](cli.md)

# Skills : la boîte à outils

Une fois que vous savez créer une skill (étape [02. Commandes et skills](parcours/02-commandes-et-skills.md)), le réflexe utile est de ne pas tout réinventer. Cette page rassemble les sources de skills publiques **réellement installées et utilisées par l'auteur**, plus quelques sources pertinentes pour débuter. Ce n'est pas un catalogue exhaustif : pour le volume, voir la [liste des ressources](ressources.md).

> **Fraîcheur.** Dépôts, licences et commandes d'installation vérifiés le **2026-12-19** (métadonnées GitHub et README de chaque dépôt). Les commandes viennent du README amont ou de l'aide officielle, jamais de mémoire.
>
> **Sécurité.** Avant d'installer, lisez tout le dossier, pas seulement le `SKILL.md` : un paquet peut embarquer des scripts, des hooks ou un `.mcp.json` qui s'exécutent chez vous. Testez sur un projet jetable avant d'installer pour tous vos projets. Détail dans [securite-et-permissions.md](securite-et-permissions.md).
>
> **Légende.** « En usage » : installé et utilisé par l'auteur à la date de vérification. Sans mention : pertinent pour débuter, sans être dans l'outillage quotidien.

## Les trois façons d'installer une skill

| Voie | Commande | Quand |
|---|---|---|
| Plugin (marketplace) | `/plugin marketplace add <owner>/<repo>` puis `/plugin install <plugin>@<marketplace>` | Le dépôt publie un marketplace : mises à jour gérées par Claude Code |
| CLI `skills` | `npx skills add <owner>/<repo>` (option `--skill <nom>` pour n'en prendre qu'une, `-a claude-code` pour cibler Claude Code) | Le dépôt est une collection de skills sans plugin ; voir [cli.md](cli.md#skills-npx-skills-en-usage) |
| À la main | copier le dossier de la skill dans `.claude/skills/` (projet) ou `~/.claude/skills/` (vous, partout) | Pour lire et adapter avant d'adopter, ou hors connexion |

Une skill installée est détectée automatiquement. Elle s'invoque par `/nom-de-la-skill`, ou Claude la charge seul quand votre demande correspond à sa description. Une skill venue d'un plugin s'appelle aussi `/plugin:skill` (par exemple `/superpowers:brainstorming`).

## Format de chaque entrée

Rôle, Quand, Installation, Appel, Piège, Licence, Source. Un champ manquant est un défaut : signalez-le (voir [CONTRIBUTING.md](CONTRIBUTING.md)).

---

## Méthode de travail

### obra/superpowers (en usage)
- **Rôle** : une méthode complète en skills : brainstorming avant de créer, plan écrit avant le multi-étapes, développement piloté par les tests, débogage systématique (cause racine, pas symptôme), vérification avant de dire « c'est fait », demande de revue.
- **Quand** : dès le premier projet sérieux. C'est le plus gros levier pour un débutant.
- **Installation** : `/plugin install superpowers@claude-plugins-official`
- **Appel** : automatique selon la demande, ou explicite : `/superpowers:brainstorming`, `/superpowers:writing-plans`, `/superpowers:systematic-debugging`, `/superpowers:verification-before-completion`.
- **Piège** : le plugin installe aussi un hook de démarrage de session qui injecte ses consignes à chaque session. Lisez-le avant d'installer, et ne cumulez pas avec une autre méthode concurrente.
- **Licence** : MIT.
- **Source** : [github.com/obra/superpowers](https://github.com/obra/superpowers)

### mattpocock/skills (en usage)
- **Rôle** : skills d'ingénierie courtes et efficaces : diagnostic de bugs difficiles (`diagnosing-bugs`), conception de modules profonds (`codebase-design`), repérage des améliorations d'architecture (`improve-codebase-architecture`), apprentissage guidé d'un sujet (`teach`).
- **Quand** : un bug qui résiste, un module à redécouper, ou pour apprendre un concept dans votre propre projet.
- **Installation** : `claude plugin install mattpocock-skills@claude-plugins-official`
- **Appel** : `/diagnosing-bugs`, `/teach`, ou en décrivant le besoin (« diagnostique ce bug »).
- **Piège** : certaines skills sont réservées à l'appel explicite (elles ne se déclenchent pas seules) : tapez la commande.
- **Licence** : MIT.
- **Source** : [github.com/mattpocock/skills](https://github.com/mattpocock/skills)

### addyosmani/agent-skills (en usage)
- **Rôle** : 26 skills de pratiques d'ingénierie (revue sur cinq axes, tests d'abord, entretien de cadrage, décisions d'architecture écrites en ADR avec `documentation-and-adrs`).
- **Quand** : pour documenter une décision technique ou cadrer une demande floue.
- **Installation** : `npx skills add addyosmani/agent-skills --skill documentation-and-adrs -a claude-code` (`--list` pour parcourir d'abord ; sans `--skill`, l'outil ouvre une sélection interactive)
- **Appel** : `/documentation-and-adrs`, ou « écris l'ADR de cette décision ».
- **Piège** : tout installer d'un coup charge 26 descriptions dans chaque session. Prenez une skill à la fois.
- **Licence** : MIT.
- **Source** : [github.com/addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

### affaan-m/ECC (en usage, sélection)
- **Rôle** : grande collection d'où l'auteur a retenu une dizaine de skills : analyse d'impact avant un changement (`change-impact`), contrat d'API partagé (`contract-first`), migrations de base sûres (`database-migrations`), tests Python et React (`python-testing`, `react-testing`), revue statique d'un `.mcp.json` (`mcp-dependency-review`), conception d'une boucle d'agent (`loop-design-check`), audit des parcours de clic (`click-path-audit`).
- **Quand** : un changement qui touche plusieurs modules, une migration de base, des tests à écrire.
- **Installation** : `npx skills add affaan-m/ECC --skill change-impact` (une skill à la fois ; `--list` pour voir les noms)
- **Appel** : par la commande (`/change-impact`) ou en décrivant le besoin.
- **Piège** : le dépôt contient aussi des hooks, des règles et un installateur. N'installez pas le tout : prenez les skills une par une, et relisez les seuils chiffrés (couverture de tests) comme des indications.
- **Licence** : MIT.
- **Source** : [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC)

## Créer et trouver des skills

### anthropics/skills (en usage)
- **Rôle** : le dépôt officiel des Agent Skills. `skill-creator` pour créer et tester vos propres skills ; skills documents pour lire et produire Word, Excel, PowerPoint et PDF ; `frontend-design`, `canvas-design`, `theme-factory`, `web-artifacts-builder`.
- **Quand** : pour créer votre première skill proprement, ou dès qu'un fichier Office ou PDF entre en jeu.
- **Installation** : `/plugin marketplace add anthropics/skills` puis `/plugin install document-skills@anthropic-agent-skills` (et `example-skills@anthropic-agent-skills` pour les autres)
- **Appel** : automatique quand un fichier `.docx`, `.xlsx`, `.pptx` ou `.pdf` est en jeu ; `/skill-creator` pour créer.
- **Piège** : pas de licence unique. Les skills documents sont « source-available », pas open source : vérifiez la licence de chaque skill avant un usage commercial.
- **Licence** : par skill (voir le fichier de chaque dossier).
- **Source** : [github.com/anthropics/skills](https://github.com/anthropics/skills), standard ouvert sur [agentskills.io](https://agentskills.io)

### vercel-labs/skills : `find-skills` (en usage)
- **Rôle** : la skill `find-skills` cherche une skill existante pour un besoin (« y a-t-il une skill pour X ? ») avant que vous ne la réécriviez. Elle s'appuie sur le CLI `npx skills` et le classement [skills.sh](https://skills.sh/).
- **Quand** : avant de créer une skill, ou quand un besoin revient souvent.
- **Installation** : `npx skills add vercel-labs/skills --skill find-skills`
- **Appel** : « trouve une skill pour… », ou `/find-skills`.
- **Piège** : trouver n'est pas adopter. Lisez le dépôt proposé (étoiles, activité, licence, scripts) avant toute installation.
- **Licence** : MIT.
- **Source** : [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills)

## Sécurité

### trailofbits/skills (en usage, sélection)
- **Rôle** : skills d'audit d'une société de sécurité reconnue. L'auteur utilise `insecure-defaults` (réglages dangereux par défaut, secrets en dur), `sharp-edges` (API faciles à mal utiliser), `differential-review` (revue de sécurité d'un diff), `fp-check` (trancher si une alerte est un vrai ou un faux positif).
- **Quand** : avant de publier du code qui manipule authentification, secrets ou configuration.
- **Installation** : `/plugin marketplace add trailofbits/skills` puis `/plugin install insecure-defaults@trailofbits` (même forme pour `sharp-edges`, `differential-review`, `fp-check`)
- **Appel** : « audite les réglages par défaut de ce projet », ou `/insecure-defaults`.
- **Piège** : 48 plugins dans le marketplace, beaucoup très spécialisés (contrats intelligents, binaires). N'installez que ceux dont vous avez besoin.
- **Licence** : CC-BY-SA-4.0 (partage à l'identique si vous redistribuez une version modifiée).
- **Source** : [github.com/trailofbits/skills](https://github.com/trailofbits/skills)

## Interface et design

### pbakaus/impeccable (en usage)
- **Rôle** : une skill de design d'interface complète : critique, audit, polissage, hiérarchie visuelle, typographie, couleurs, mouvement, états d'erreur, accessibilité.
- **Quand** : une interface « fait générique » ou un écran à revoir de bout en bout.
- **Installation** : `/plugin marketplace add pbakaus/impeccable` puis ouvrir `/plugin` et installer Impeccable.
- **Appel** : `/impeccable`, ou « audite cette page », « polis ce composant ».
- **Piège** : elle propose beaucoup. Donnez-lui une cible précise (un écran, un composant) plutôt que « tout le site ».
- **Licence** : Apache-2.0.
- **Source** : [github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable)

### jakubkrehel/skills (en usage)
- **Rôle** : sept skills `better-*` de finition d'interface : accessibilité, couleurs (OKLCH, contraste), mise en page, typographie, détails d'interface, textes d'interface, et `better-interface` qui coordonne une revue complète.
- **Quand** : revue d'accessibilité, contraste, libellés de boutons et messages d'erreur.
- **Installation** : `npx skills add jakubkrehel/skills`
- **Appel** : `/better-accessibility`, `/better-writing`, `/better-interface`.
- **Piège** : `better-interface` est faite pour l'appel explicite d'une revue globale ; pour un point précis, appelez la skill du domaine.
- **Licence** : MIT.
- **Source** : [github.com/jakubkrehel/skills](https://github.com/jakubkrehel/skills)

### Leonxlnx/taste-skill (en usage)
- **Rôle** : direction artistique anti « rendu IA générique » pour pages vitrines, avec plusieurs variantes de style (minimaliste, brutaliste, douce).
- **Quand** : une page d'accueil ou un portfolio qui doit avoir l'air conçu, pas généré.
- **Installation** : `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend`, ou `/plugin marketplace add Leonxlnx/taste-skill` puis `/plugin install taste-skill@taste-skill`
- **Appel** : « donne une vraie direction à cette page », ou la commande de la variante installée.
- **Piège** : pensée pour les pages publiques, pas pour les tableaux de bord ni les écrans applicatifs.
- **Licence** : MIT.
- **Source** : [github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

### emilkowalski/skills (en usage)
- **Rôle** : finition et animation d'interface : philosophie de design (`emil-design-eng`), revue d'animations (`review-animations`), audit et plan d'amélioration du mouvement (`improve-animations`), repérage des endroits à animer, vocabulaire des effets.
- **Quand** : une interface fonctionne mais « ne se sent pas bien », ou pour relire des animations.
- **Installation** : `npx skills add emilkowalski/skills` (`--list` pour choisir)
- **Appel** : `/review-animations`, `/improve-animations`.
- **Piège** : les skills d'audit sont en lecture seule et produisent un plan ; l'implémentation reste à faire.
- **Licence** : MIT.
- **Source** : [github.com/emilkowalski/skills](https://github.com/emilkowalski/skills)

### vercel-labs/agent-skills : `web-design-guidelines` (en usage)
- **Rôle** : relit du code d'interface contre un ensemble de règles web (accessibilité, formulaires, focus, performance perçue).
- **Quand** : avant de livrer une page ou un composant.
- **Installation** : `npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code`
- **Appel** : « relis mon interface », ou `/web-design-guidelines`.
- **Piège** : pas de fichier de licence à la racine du dépôt : vérifiez la licence déclarée avant de redistribuer.
- **Licence** : à vérifier par skill (pas de licence racine).
- **Source** : [github.com/vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)

### microsoft/playwright-cli (en usage)
- **Rôle** : piloter un navigateur depuis Claude Code (ouvrir une page, cliquer, remplir, capturer) et écrire des tests Playwright, via le CLI `playwright-cli` et sa skill.
- **Quand** : vérifier qu'une page marche vraiment, reproduire un bug d'interface, écrire un test de bout en bout.
- **Installation** : installez d'abord le CLI (voir [cli.md](cli.md#playwright-cli-en-usage)), puis la skill : `playwright-cli install --skills`
- **Appel** : « ouvre la page et vérifie le formulaire », ou `/playwright-cli`.
- **Piège** : la skill ne marche pas sans le CLI et ses navigateurs. Alternative sans CLI : le [MCP Playwright](mcp.md#playwright-en-usage).
- **Licence** : Apache-2.0.
- **Source** : [github.com/microsoft/playwright-cli](https://github.com/microsoft/playwright-cli)

## Écriture et prompts

### blader/humanizer (en usage)
- **Rôle** : repère et corrige les tics d'écriture IA (vocabulaire gonflé, tirets longs à répétition, règle de trois, formules creuses) dans un texte.
- **Quand** : avant d'envoyer un texte rédigé avec l'IA à un client ou de le publier.
- **Installation** : `/plugin marketplace add blader/humanizer` puis `/plugin install humanizer@humanizer` (ou `npx skills add blader/humanizer`)
- **Appel** : « humanise ce texte », ou `/humanizer`.
- **Piège** : écrite à partir de l'anglais. En français, relisez le résultat : elle n'a pas toutes les nuances de la langue.
- **Licence** : MIT.
- **Source** : [github.com/blader/humanizer](https://github.com/blader/humanizer)

### nidhinjs/prompt-master (en usage)
- **Rôle** : écrit, corrige ou adapte un prompt pour un outil d'IA précis (modèle de langage, générateur d'images, agent de code).
- **Quand** : seulement quand vous demandez explicitement d'écrire ou d'améliorer un prompt.
- **Installation** : `git clone https://github.com/nidhinjs/prompt-master.git ~/.claude/skills/prompt-master`
- **Appel** : « améliore ce prompt pour… », ou `/prompt-master`.
- **Piège** : pas de mise à jour automatique avec une installation par clonage : faites un `git pull` de temps en temps.
- **Licence** : MIT.
- **Source** : [github.com/nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master)

## Plateformes

### supabase/agent-skills (en usage)
- **Rôle** : `supabase` (base, authentification, fonctions, stockage, RLS) et `supabase-postgres-best-practices` (schéma, index, migrations, politiques RLS).
- **Quand** : dès qu'un projet utilise Supabase ou Postgres.
- **Installation** : `npx skills add supabase/agent-skills`, ou `claude plugin marketplace add supabase/agent-skills` puis `claude plugin install supabase@supabase-agent-skills`
- **Appel** : automatique dès qu'une tâche touche Supabase ou une table Postgres.
- **Piège** : la skill ne voit pas votre base. Pour lire l'état réel, ajoutez le [MCP Supabase](mcp.md#supabase-en-usage), en lecture seule pour commencer.
- **Licence** : MIT.
- **Source** : [github.com/supabase/agent-skills](https://github.com/supabase/agent-skills)

### cloudflare/skills (en usage)
- **Rôle** : skills officielles Cloudflare : plateforme (`cloudflare`), CLI `wrangler`, bonnes pratiques Workers, performance web (`web-perf`), Turnstile, Durable Objects, Agents SDK.
- **Quand** : un projet hébergé ou déployé sur Cloudflare.
- **Installation** : `/plugin marketplace add cloudflare/skills` puis `/plugin install cloudflare@cloudflare`
- **Appel** : automatique sur une tâche Cloudflare, ou `/wrangler`, `/web-perf`.
- **Piège** : ces skills vont chercher la doc Cloudflare en direct plutôt que de réciter : laissez-les faire, c'est voulu.
- **Licence** : Apache-2.0.
- **Source** : [github.com/cloudflare/skills](https://github.com/cloudflare/skills)

### czlonkowski/n8n-skills (en usage)
- **Rôle** : sept skills pour écrire des workflows n8n : syntaxe des expressions, nœuds Code en JavaScript et Python, configuration des nœuds, interprétation des erreurs de validation, modèles de workflows, usage du MCP n8n.
- **Quand** : construire ou corriger un workflow n8n depuis Claude Code, en duo avec le [MCP n8n](mcp.md#n8n-en-usage).
- **Installation** : `/plugin marketplace add czlonkowski/n8n-skills` puis `/plugin install` et choisir `n8n-mcp-skills`
- **Appel** : automatique sur une tâche n8n.
- **Piège** : module communautaire, pas un produit officiel de n8n.
- **Licence** : MIT.
- **Source** : [github.com/czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills)

### stripe/ai : `stripe-best-practices` (en usage)
- **Rôle** : choisir la bonne API Stripe (Checkout, PaymentIntents, abonnements), sécuriser clés et webhooks.
- **Quand** : avant d'intégrer un paiement.
- **Installation** : `npx skills add https://docs.stripe.com`, ou `/plugin install stripe@claude-plugins-official`
- **Appel** : automatique sur une tâche Stripe.
- **Piège** : travaillez en mode test. Une clé « live » ne doit jamais apparaître dans une conversation ni dans le code.
- **Licence** : MIT.
- **Source** : [github.com/stripe/ai](https://github.com/stripe/ai)

## Hors code : marketing, produit, SEO

### coreyhaines31/marketingskills (en usage)
- **Rôle** : une cinquantaine de skills marketing : textes de page (`copywriting`), prix (`pricing`), lancement (`launch`), idées de croissance, recherche client, e-mails de prospection.
- **Quand** : rédiger une page de vente, fixer un prix, préparer un lancement.
- **Installation** : `npx skills add coreyhaines31/marketingskills --skill copywriting -a claude-code`, puis de même pour `pricing` ou `launch` si besoin (`--list` pour voir les autres), ou `/plugin marketplace add coreyhaines31/marketingskills` puis `/plugin install marketing-skills`
- **Appel** : « réécris le texte de cette page », `/pricing`, `/launch`.
- **Piège** : écrites pour le marché américain du logiciel. Adaptez le ton et les obligations (RGPD, mentions légales) au contexte français.
- **Licence** : MIT.
- **Source** : [github.com/coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

### phuryn/pm-skills (en usage)
- **Rôle** : skills de gestion de produit : Lean Canvas, taille de marché, segments, stratégie de mise sur le marché, hypothèses risquées, forces de Porter.
- **Quand** : tester une idée de produit ou préparer une présentation d'opportunité.
- **Installation** : `claude plugin marketplace add phuryn/pm-skills` puis `claude plugin install pm-product-strategy@pm-skills` (Lean Canvas) et `claude plugin install pm-market-research@pm-skills` (taille de marché)
- **Appel** : `/lean-canvas`, `/market-sizing`.
- **Piège** : les chiffres de marché produits sont des estimations : sourcez-les avant de les présenter.
- **Licence** : MIT.
- **Source** : [github.com/phuryn/pm-skills](https://github.com/phuryn/pm-skills)

### AgriciDaniel/claude-seo (en usage)
- **Rôle** : une vingtaine de sous-skills SEO : audit complet, technique, contenu (E-E-A-T), schema, sitemap, images, SEO local, visibilité dans les moteurs IA (GEO).
- **Quand** : seulement si vous faites du référencement.
- **Installation** : `/plugin marketplace add AgriciDaniel/claude-seo` puis `/plugin install claude-seo@agricidaniel-claude-seo`
- **Appel** : `/seo audit <url>`, `/seo page <url>`, ou « audite le SEO de ce site ».
- **Piège** : certaines sous-skills attendent des API tierces (payantes ou à clé). Sans elles, l'audit est partiel : lisez ce que le rapport n'a pas pu mesurer.
- **Licence** : MIT.
- **Source** : [github.com/AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)

---

## Autres sources, en bref

Même format, en tableau, pour les sources plus spécialisées. Installation générique quand le dépôt ne publie pas de plugin : `npx skills add <owner>/<repo> --skill <nom>`.

| Source | Rôle | Quand | Installation | Appel | Piège | Licence |
|---|---|---|---|---|---|---|
| [wshobson/agents](https://github.com/wshobson/agents) (en usage : `api-design-principles`) | Très grand marketplace d'agents, skills et commandes | Piocher une skill précise quand on sait ce qu'on cherche | `/plugin marketplace add wshobson/agents` puis `/plugin install <plugin>` | Selon le plugin | Multi-outils (Codex, Cursor) : vérifiez la compatibilité | MIT |
| [pedronauck/skills](https://github.com/pedronauck/skills) | Sélection personnelle et resserrée | Découvrir des idées sans se noyer | `npx skills add pedronauck/skills` (sélection interactive ; `--list` pour voir d'abord) | Selon la skill | Petite audience : lisez chaque skill | MIT |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) (en usage : `a11y-audit`, `changelog-generator`, `agent-designer`) | Grande collection généraliste | Audit d'accessibilité, changelog, conception d'agents | `npx skills add alirezarezvani/claude-skills --skill a11y-audit` | `/a11y-audit` | Très volumineux : une skill à la fois | MIT |
| [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) (en usage) | Référence Three.js (scène, matériaux, shaders) | Une scène 3D WebGL | `npx skills add CloudAI-X/threejs-skills` | Automatique sur du Three.js | Niveau avancé | MIT |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) (en usage) | Skills officielles GSAP (timelines, ScrollTrigger) | Quand le projet anime avec GSAP | `npx skills add greensock/gsap-skills` | Automatique sur du GSAP | Une seule bibliothèque d'animation par projet | MIT |
| [google-labs-code/design.md](https://github.com/google-labs-code/design.md) (en usage) | Format `DESIGN.md` (jetons de design en YAML) et son contrôleur ; un format plus qu'une skill | Écrire la charte d'un projet lisible par l'IA | rien à installer : `npx @google/design.md lint DESIGN.md` | « écris le DESIGN.md puis lance le contrôle » | Épinglez la version du paquet pour des résultats stables | Apache-2.0 |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (en usage) | Exemples de `DESIGN.md` de sites connus | Exemple de structure, jamais pour copier une marque | `git clone` du dépôt | Lecture | Ne reproduisez pas l'identité d'une marque | MIT |
| [Dammyjay93/interface-design](https://github.com/Dammyjay93/interface-design) (en usage) | Design d'écrans applicatifs (tableaux de bord, réglages) | Interface d'outil, pas page marketing | `npx skills add Dammyjay93/interface-design` | « conçois cet écran » | Hors pages vitrines | MIT |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Base de styles, palettes et polices | Explorer des directions visuelles | `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` puis `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill` | Selon le plugin | Recoupe d'autres skills de design : n'en gardez qu'une | MIT |
| [evolsb/claude-legal-skill](https://github.com/evolsb/claude-legal-skill) (en usage) | Relecture de contrats (NDA, CGV SaaS), clauses défavorables | Préparer une négociation | `git clone https://github.com/evolsb/claude-legal-skill ~/.claude/skills/contract-review` | `/contract-review` | Droit américain par défaut ; ne remplace pas un juriste | MIT |
| [LINCnil/Guide-RGPD-du-developpeur](https://github.com/LINCnil/Guide-RGPD-du-developpeur) (en usage, transformé en skill) | Le guide RGPD du développeur de la CNIL, en fiches | Toute décision sur des données personnelles | Pas de skill officielle : clonez le guide et créez une skill qui renvoie vers ses fiches (étape [02](parcours/02-commandes-et-skills.md)) | `/rgpd` (nom de votre skill) | Dernière mise à jour du guide : avril 2024 | GPL-3.0 (garder licence et attribution CNIL) |
| [resend/react-email](https://github.com/resend/react-email) (en usage) | Gabarits d'e-mails en React | E-mails transactionnels | `npx skills add resend/react-email` | Automatique | Testez dans plusieurs clients de messagerie | MIT |
| [resend/email-best-practices](https://github.com/resend/email-best-practices) (en usage) | Délivrabilité (SPF, DKIM, DMARC), conformité | E-mails qui partent en indésirables | `npx skills add resend/email-best-practices` | Automatique | Aucune licence déclarée : lecture libre, réutilisation à vérifier | aucune |
| [tenfoldmarc/llm-council-skill](https://github.com/tenfoldmarc/llm-council-skill) (en usage, rarement) | Fait trancher une décision par cinq avis indépendants puis une synthèse | Une vraie décision à fort enjeu, pas une question simple | `git clone https://github.com/tenfoldmarc/llm-council-skill ~/.claude/skills/llm-council` | « council this » | Coûteux en jetons ; dépôt peu actif, sans licence | aucune |

---

Une source solide manque ici ? Proposez-la avec son lien, sa licence et la date de vérification : [CONTRIBUTING.md](CONTRIBUTING.md). Pour les connexions à des outils externes, voir [mcp.md](mcp.md) ; pour les outils en ligne de commande, [cli.md](cli.md).
