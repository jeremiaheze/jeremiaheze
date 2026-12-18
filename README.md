# Hi, I'm Jeremiah 👋

I build AI products and automations, with a security background behind them.
I'm the founder of **[Textent](https://textent.app)** and run
**[Mentel](https://mentel.dev)**, a London AI integration studio. I hold an MSc
in Information Security from Royal Holloway and started out in SOC and blue team
work, which is why the things I ship take scope, secrets and access control
seriously.

## 🚀 What I'm building

### [Textent](https://textent.app)
A multi-tenant SaaS that brings a business's client conversations from every
messaging channel into one inbox, with AI-drafted replies and in-chat payments.

- **AI:** a tool-calling Claude agent that researches across conversations and
  cites what it read, semantic search with Gemini embeddings scoped to what each
  user may see, and multi-model support (Claude, Gemini, Groq, Ollama) with AI
  budgets, usage metering and consent controls.
- **Stack:** TypeScript end to end. Fastify + tRPC API, Drizzle on self-hosted
  Postgres, Redis + BullMQ workers, Better Auth, Next.js static front end on
  Cloudflare Pages, files on Cloudflare R2, Stripe Connect for payments.
- **Security:** app-layer tenant isolation on every query, platform tokens
  encrypted at rest, 2FA, and a test-gated quality bar.

_The code is private; the product is live at [textent.app](https://textent.app)._

### [Mentel](https://mentel.dev)
AI integration and agent tooling for small businesses: connecting AI models to
the systems a business already runs on, with security designed in.

- **MCP servers and agent tooling:** permissioned interfaces that let an agent
  act on real data (CRM, inbox, documents) without being handed every key.
- **Workflow automation:** repetitive processes handled end to end on n8n, Make
  or direct APIs.
- **Internal tools:** dashboards, data pipelines and web apps built to fit how
  a team actually works.
- **Every build:** least privilege, explicit scope agreed up front, and an audit
  log of every action the system takes.

### Scheduled AI agents
An agent that reads email on a schedule and keeps a live delivery board current,
behind Cloudflare Access with per-person data filtering. Python. _(Private: client data.)_

## 🛡️ Security work

- **[Cloud Threat Hunter](https://jeremiaheze.github.io/CloudThreatHunter.github.io/)**:
  a cloud SOC lab on Vultr. ELK stack with Sysmon ingestion, brute-force and
  Mythic C2 attack simulation, Kibana detections and dashboards, and alerts
  that open tickets automatically.
  ([repo](https://github.com/jeremiaheze/CloudThreatHunter.github.io))

## 🧰 Toolbox

**AI:** LLM apps and agents, MCP servers, tool design, embeddings and retrieval
(Claude, Gemini, Groq, Ollama), n8n, Make<br/>
**Engineering:** TypeScript, Node.js, React / Next.js, tRPC, Postgres, Redis,
Python<br/>
**Infra:** Cloudflare (Pages, R2, Access), Hetzner, Docker, Coolify, GitHub Actions<br/>
**Security:** SIEM (ELK), detection engineering, Sysmon, incident response

## 📄 Certifications

- [Qualys Vulnerability Management](https://acrobat.adobe.com/id/urn:aaid:sc:EU:159fc180-162a-4f92-a328-9e71a92ab36d)
- Blue Team Level 1
- CompTIA A+

## 🤝 Connect

[<img align="left" alt="LinkedIn" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />](https://www.linkedin.com/in/jeremiah-eze-ike/)
<br/>
