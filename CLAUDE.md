# CLAUDE.md — mikurado-docs

Part of the **Mikurado umbrella repo** (mounted at `docs/`). Read the umbrella
[`CLAUDE.md`](../mikurado/CLAUDE.md) first for full product context.

## What this repo is

The **product documentation** for Mikurado — AI Dealer Operating System. Covers
architecture, deployment, agent reference, and integration guides.

## Stack

- MkDocs Material
- German and English sections (product docs in German for dealer audience)

## Folder structure

```
docs/
  index.md              — Overview & quick start
  architecture/
    overview.md         — System architecture diagram
    stack.md            — Technology decisions
    data-model.md       — Core entities & DB schema
  agents/
    overview.md         — Agent framework introduction
    vehicle-agent.md
    seo-agent.md
    aeo-agent.md
    social-agent.md
    publishing-agent.md
  deployment/
    docker-compose.md   — Single-server setup
    multi-tenant.md     — Multi-dealer deployment
    environment.md      — All environment variables
  integrations/
    oauth.md            — OAuth setup (Facebook, Google, etc.)
    mobile-de.md        — mobile.de integration
    autoscout24.md      — AutoScout24 integration
    whatsapp.md         — WhatsApp Business setup
    mcp-tools.md        — MCP layer reference
mkdocs.yml
```

## Conventions

- Keep docs in sync with code — update docs in the same PR as the feature
- Architecture diagrams use Mermaid (supported by MkDocs Material)
- Deployment docs must be tested against the actual Docker Compose setup
- Dealer-facing docs (guides) in German; technical/API docs in English

## Common commands

```bash
pip install mkdocs-material
mkdocs serve        # Live preview on http://localhost:8001
mkdocs build        # Static site output to site/
```
