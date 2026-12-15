<h1 align="center">Edouard CLAUDE</h1>
<h3 align="center">CTO • AI Deployment Strategist • Agent & harness engineer</h3>
<p align="center"><b>English</b> · <a href="README.fr.md">Français</a></p>


I help businesses turn AI from proof-of-concept into production reality.

**15+ years** shipping software, from PHP monoliths to autonomous agents. Over the last four years I moved my whole practice to **AI-driven development**: I design, verify and ship with agents, and I build the harnesses, MCP servers and tooling that make them reliable in real businesses.

### What I do

- **AI Strategy & Deployment**: taking teams from experimentation to production-grade agents
- **Harness engineering**: context, memory, tools, budgets and verification around the model
- **MCP integrations**: connecting agents to the business tools companies actually use
- **Hands-on engineering**: Rust, Go, PostgreSQL, NATS, GraphQL

### A few proofs

- **[snip](https://github.com/edouard-claude/snip)**: CLI proxy that cuts LLM token usage by 60–90 % for Claude Code, Cursor, Copilot and Gemini (450+ ★)
- **[oreillette](https://github.com/edouard-claude/oreillette)**: an earpiece for video calls; it transcribes on your Mac, and your AI assistant slips you a line while the call is still on
- **[codetospec](https://github.com/edouard-claude/codetospec)**: turns a legacy codebase into a checked map of its business rules, before anyone rewrites it
- **Agent runtimes and harnesses**, in Rust: **[tenon](https://github.com/edouard-claude/tenon)** (resumable runs, approvals on record), **[longe](https://github.com/edouard-claude/longe)** (self-improving), **[penelope](https://github.com/edouard-claude/penelope)** (a personal agent on a headless Mac); and **[ironloop](https://github.com/edouard-claude/ironloop)**, a verification method for AI-written code
- **15+ MCP servers** built in Rust and Go, 13 of them open source (list below), the others private, for clients and products
- **Autonomous agents running daily for business owners**: email, calendar, ERP, WhatsApp leads, briefings

### MCP servers

- **Messaging & social**: [whatsapp-mcp](https://github.com/edouard-claude/whatsapp-mcp) (39 tools, multi-account), [mailbridge-mcp](https://github.com/edouard-claude/mailbridge-mcp) (IMAP / SMTP), [mcp-withallo](https://github.com/edouard-claude/mcp-withallo) (phone calls and transcripts), [meta-mcp](https://github.com/edouard-claude/meta-mcp) and [linkedin-mcp](https://github.com/edouard-claude/linkedin-mcp) (remote, multi-tenant, OAuth 2.1)
- **Invoicing & payments**: [henrri-mcp](https://github.com/edouard-claude/henrri-mcp) (quotes, invoices, credit notes), [helloasso-mcp](https://github.com/edouard-claude/helloasso-mcp) (memberships, ticketing, donations)
- **Projects & time tracking**: [redmine-mcp](https://github.com/edouard-claude/redmine-mcp), [gryzzly-mcp](https://github.com/edouard-claude/gryzzly-mcp), [timeperformance-mcp](https://github.com/edouard-claude/timeperformance-mcp)
- **Education**: [ent1-mcp](https://github.com/edouard-claude/ent1-mcp) (French school portal ENT ONE)
- **Building blocks**: [mcp-graphql](https://github.com/edouard-claude/mcp-graphql) (any GraphQL API), [mcp-oauth](https://github.com/edouard-claude/mcp-oauth) (OAuth 2.1 server boilerplate)

### Anthropic training

**15 Claude Academy completion badges** (2026), each linked to its public verification page

- **Build**: [Building with the Claude API](https://academy.claude.com/verify/80034a6854fcbe9262123d8062d16787), [Claude Platform 101](https://academy.claude.com/verify/7a18c6d0234271acaeb911fb5541c203), [Introduction to Model Context Protocol](https://academy.claude.com/verify/e45de3785e44d10fa7421ec307928540), [Model Context Protocol: Advanced Topics](https://academy.claude.com/verify/9ba748a9628515c1f73927204173c72a)
- **Agents & Claude Code**: [Claude Code 101](https://academy.claude.com/verify/0cecc5be69953b5b12522987b05ecbc6), [Claude Code in Action](https://academy.claude.com/verify/264c241676bcb10d1393a39b887a62bd), [Introduction to agent skills](https://academy.claude.com/verify/91d4d41d9cc3ed1bc06e5086d5341280), [Introduction to subagents](https://academy.claude.com/verify/db6c5cc8724cf1b30203ec2e8c1be781)
- **Claude at work**: [Claude 101](https://academy.claude.com/verify/ff7c70e0a97e4c0e918dc041bd7cd204), [Introduction to Claude Cowork](https://academy.claude.com/verify/39fb8d9da7dcdfea4f1818289808c326)
- **AI Fluency**: [Framework & Foundations](https://academy.claude.com/verify/c96d54819e49326f7f27ff67e351b315), [AI Capabilities and Limitations](https://academy.claude.com/verify/232330e2bf95be6ab3f488048574b084), [for Builders](https://academy.claude.com/verify/fedf9f0a103b4c5341eb3606649c6290), [for Small Businesses](https://academy.claude.com/verify/dc9870adf1379cd35daa983486ad4ee8), [for Educators](https://academy.claude.com/verify/80393d0a54c9aa886f98738ad07ba21d)

### Timeline

| Year | Projects | Architecture | Patterns & focus |
|---|---|---|---|
| **2010s** | Web platforms, client projects | PHP / MySQL, LAMP monoliths | MVC, server-side rendering |
| **2018** | Mobile app backends | REST APIs behind native apps | API design, versioning, push |
| **2019** | Agency projects at scale (co-founded Madara) | PHP back ends, React front ends | Scaffolding and code generators to ship faster |
| **2020** | Business apps, CRMs | Go services + React SPAs | CRUD generation, clean handlers/models/routes |
| **2021** | 100+ client projects (Squirrel Lab) | Go APIs, GraphQL | Starter kits, reusable modules, delivery pipelines |
| **2022** | SaaS at scale (Fidelatoo, 160k+ users) | Multi-tenant Go, PostgreSQL, NATS | Event-driven, real-time (SSE / WebSocket) |
| **2023** | First LLM features in production | LLM APIs inside existing products | RAG, prompt design, streaming |
| **2024** | AI agents | Tool-calling agents, agent graphs | Multi-agent orchestration, AI-driven dev workflows |
| **2025** | Agents plugged into business systems | MCP servers, remote and multi-tenant | OAuth 2.1, token economics, spec-driven development |
| **2026** | Harnesses and autonomous agents | Single-binary Rust agents, hardened VPS | Verification-first loops, persistent memory, budgets, session hygiene |

### Current roles

- **Freelance CTO** @ [Squirrel](https://www.squirrel.fr): digital agency I sold to AppsPanel (Lyon)
- **Co-founder** @ [Fidelatoo](https://fidelatoo.fr): loyalty SaaS, 160k+ monthly users, 6k+ merchants

### Philosophy

Design with clarity. Deploy with speed. Verify everything.

---

📍 La Réunion, France <br/>
📫 hi[at]edouard.cl
