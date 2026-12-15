<h1 align="center">Edouard CLAUDE</h1>
<h3 align="center">CTO • Stratège en déploiement d'IA • Ingénieur agents & harnais</h3>
<p align="center"><a href="README.md">English</a> · <b>Français</b></p>

J'aide les entreprises à faire passer l'IA de la preuve de concept à la production.

**Plus de 15 ans** à livrer du logiciel, des monolithes PHP aux agents autonomes. Ces quatre dernières années, j'ai basculé toute ma pratique vers le **développement piloté par l'IA** : je conçois, vérifie et livre avec des agents, et je construis les harnais, serveurs MCP et outils qui les rendent fiables dans de vraies entreprises.

### Ce que je fais

- **Stratégie et déploiement IA** : accompagner les équipes de l'expérimentation à des agents de niveau production
- **Ingénierie de harnais** : contexte, mémoire, outils, budgets et vérification autour du modèle
- **Intégrations MCP** : brancher les agents sur les outils métier que les entreprises utilisent vraiment
- **Développement** : Rust, Go, PostgreSQL, NATS, GraphQL

### Quelques preuves

- **[snip](https://github.com/edouard-claude/snip)** : proxy CLI qui réduit de 60 à 90 % la consommation de tokens de Claude Code, Cursor, Copilot et Gemini (450+ ★)
- **[oreillette](https://github.com/edouard-claude/oreillette)** : une oreillette pour les visios ; elle transcrit sur votre Mac, et votre assistant IA vous souffle une phrase pendant l'appel
- **[codetospec](https://github.com/edouard-claude/codetospec)** : transforme un vieux code en carte vérifiée de ses règles métier, avant de le réécrire
- **Runtimes et harnais d'agents**, en Rust : **[tenon](https://github.com/edouard-claude/tenon)** (exécutions reprenables, validations tracées), **[longe](https://github.com/edouard-claude/longe)** (auto-améliorant), **[penelope](https://github.com/edouard-claude/penelope)** (agent personnel sur un Mac sans écran) ; et **[ironloop](https://github.com/edouard-claude/ironloop)**, une méthode pour vérifier le code écrit par IA
- **Plus de 15 serveurs MCP** développés en Rust et en Go, dont 13 open source (liste ci-dessous), les autres privés, pour des clients et des produits
- **Des agents autonomes au quotidien chez des chefs d'entreprise** : mails, agenda, ERP, leads WhatsApp, briefings

### Serveurs MCP

- **Messagerie et réseaux sociaux** : [whatsapp-mcp](https://github.com/edouard-claude/whatsapp-mcp) (39 outils, multi-compte), [mailbridge-mcp](https://github.com/edouard-claude/mailbridge-mcp) (IMAP / SMTP), [mcp-withallo](https://github.com/edouard-claude/mcp-withallo) (appels et transcriptions), [meta-mcp](https://github.com/edouard-claude/meta-mcp) et [linkedin-mcp](https://github.com/edouard-claude/linkedin-mcp) (distants, multi-tenant, OAuth 2.1)
- **Facturation et paiements** : [henrri-mcp](https://github.com/edouard-claude/henrri-mcp) (devis, factures, avoirs), [helloasso-mcp](https://github.com/edouard-claude/helloasso-mcp) (adhésions, billetterie, dons)
- **Projets et temps passé** : [redmine-mcp](https://github.com/edouard-claude/redmine-mcp), [gryzzly-mcp](https://github.com/edouard-claude/gryzzly-mcp), [timeperformance-mcp](https://github.com/edouard-claude/timeperformance-mcp)
- **Éducation** : [ent1-mcp](https://github.com/edouard-claude/ent1-mcp) (espace numérique de travail ENT ONE)
- **Briques de base** : [mcp-graphql](https://github.com/edouard-claude/mcp-graphql) (toute API GraphQL), [mcp-oauth](https://github.com/edouard-claude/mcp-oauth) (socle de serveur OAuth 2.1)

### Formation Anthropic

**15 badges de formation Claude Academy** (2026), chacun lié à sa page publique de vérification

- **Développer avec Claude** : [Building with the Claude API](https://academy.claude.com/verify/80034a6854fcbe9262123d8062d16787), [Claude Platform 101](https://academy.claude.com/verify/7a18c6d0234271acaeb911fb5541c203), [Introduction to Model Context Protocol](https://academy.claude.com/verify/e45de3785e44d10fa7421ec307928540), [Model Context Protocol: Advanced Topics](https://academy.claude.com/verify/9ba748a9628515c1f73927204173c72a)
- **Agents et Claude Code** : [Claude Code 101](https://academy.claude.com/verify/0cecc5be69953b5b12522987b05ecbc6), [Claude Code in Action](https://academy.claude.com/verify/264c241676bcb10d1393a39b887a62bd), [Introduction to agent skills](https://academy.claude.com/verify/91d4d41d9cc3ed1bc06e5086d5341280), [Introduction to subagents](https://academy.claude.com/verify/db6c5cc8724cf1b30203ec2e8c1be781)
- **Claude au travail** : [Claude 101](https://academy.claude.com/verify/ff7c70e0a97e4c0e918dc041bd7cd204), [Introduction to Claude Cowork](https://academy.claude.com/verify/39fb8d9da7dcdfea4f1818289808c326)
- **AI Fluency** : [Framework & Foundations](https://academy.claude.com/verify/c96d54819e49326f7f27ff67e351b315), [AI Capabilities and Limitations](https://academy.claude.com/verify/232330e2bf95be6ab3f488048574b084), [for Builders](https://academy.claude.com/verify/fedf9f0a103b4c5341eb3606649c6290), [for Small Businesses](https://academy.claude.com/verify/dc9870adf1379cd35daa983486ad4ee8), [for Educators](https://academy.claude.com/verify/80393d0a54c9aa886f98738ad07ba21d)

### Parcours

| Année | Projets | Architecture | Patterns et enjeux |
|---|---|---|---|
| **Années 2010** | Plateformes web, projets clients | PHP / MySQL, monolithes LAMP | MVC, rendu côté serveur |
| **2018** | Back-ends d'applications mobiles | API REST derrière des apps natives | Conception d'API, versioning, notifications push |
| **2019** | Projets d'agence à grande échelle (cofondateur de Madara) | Back-ends PHP, front-ends React | Scaffolding et générateurs de code pour livrer plus vite |
| **2020** | Applications métier, CRM | Services Go + SPA React | Génération de CRUD, handlers / modèles / routes propres |
| **2021** | Plus de 100 projets clients (Squirrel Lab) | API Go, GraphQL | Starter kits, modules réutilisables, chaînes de livraison |
| **2022** | SaaS à grande échelle (Fidelatoo, 160k+ utilisateurs) | Go multi-tenant, PostgreSQL, NATS | Événementiel, temps réel (SSE / WebSocket) |
| **2023** | Premières fonctions LLM en production | API LLM intégrées aux produits existants | RAG, conception de prompts, streaming |
| **2024** | Agents IA | Agents à outils, graphes d'agents | Orchestration multi-agents, workflows de développement pilotés par l'IA |
| **2025** | Agents branchés sur les systèmes métier | Serveurs MCP distants et multi-tenant | OAuth 2.1, économie des tokens, développement piloté par les specs |
| **2026** | Harnais et agents autonomes | Agents Rust en binaire unique, VPS durcis | Boucles de vérification, mémoire persistante, budgets, hygiène des sessions |

### Rôles actuels

- **CTO freelance** @ [Squirrel](https://www.squirrel.fr) : agence digitale que j'ai vendue à AppsPanel (Lyon)
- **Cofondateur** @ [Fidelatoo](https://fidelatoo.fr) : SaaS de fidélité, 160k+ utilisateurs par mois, 6k+ commerçants

### Philosophie

Concevoir avec clarté. Déployer vite. Tout vérifier.

---

📍 La Réunion, France <br/>
📫 hi[at]edouard.cl
