<p align="center">
  <img src="logo-512.png" alt="AffectionPlus.com" width="96" height="96" />
</p>

# AffectionPlus.com & Affection.org — Official MCP Connector

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-net.capit%2Faffectionplus-c026d3)](https://registry.modelcontextprotocol.io/?q=net.capit%2Faffectionplus)
[![Transport](https://img.shields.io/badge/Transport-Streamable_HTTP-16a34a)](https://mcp.capit.net/mcp)
[![Auth](https://img.shields.io/badge/Auth-OAuth_2.1_%2B_PKCE-7c3aed)](https://auth.capit.net/realms/capit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Remote MCP Endpoint (Streamable HTTP):** `https://mcp.capit.net/mcp`  
**Platforms:** [https://www.affectionplus.com](https://www.affectionplus.com) · [https://www.affection.org](https://www.affection.org)

Official remote Model Context Protocol (MCP) connector for **AffectionPlus.com** and **Affection.org** members. Authenticated via **OAuth 2.1 + PKCE** (`auth.capit.net`), it exposes **47 tools** to access your personality assessments, compatibility insights, member listings, private messaging, community forums, live chatrooms, and **Jeanne** (the platform's AI assistant) from Claude, ChatGPT, Codex, Cursor, VS Code, Gemini CLI, Antigravity, Windsurf, Mistral, and Perplexity.

---

## Quick Connect

Sign in with your existing **Affection.org / AffectionPlus.com** account (no automatic account creation; log in once on the website first).

- **Claude (Web / Desktop):** *Settings › Connectors › Add custom connector* → `https://mcp.capit.net/mcp`
- **ChatGPT / Codex:** *Settings › Apps / Connectors › Add MCP server* → `https://mcp.capit.net/mcp`
- **Claude Code:**
  ```bash
  claude mcp add --transport http affectionplus https://mcp.capit.net/mcp
  ```
- **Cursor / VS Code / Windsurf / Antigravity (`.mcp.json`):**
  ```json
  {
    "mcpServers": {
      "affectionplus": {
        "type": "http",
        "url": "https://mcp.capit.net/mcp"
      }
    }
  }
  ```
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/alexiscomte/affectionplus-mcp
  ```

---

## Available MCP Tools (47)

Every tool declares standard MCP safety annotations (`readOnlyHint`, `destructiveHint`) so your AI client asks for explicit confirmation before publishing, editing, or deleting content.

- **Jeanne AI Assistant:** Ask Jeanne questions about relationships, psychology, legal/health dossiers, or platform features (`jeanne_demander`).
- **Personality & Compatibility:** Read your personality test results (Big Five, love styles, attachment style, totem animal, aura), manage result visibility, inspect compatibility, and manage sharing links.
- **Member Profiles & Listings:** Search listings by criteria, read profiles, inspect and update your own profile and visibility, view profile visits, crushes (`coups_de_coeur`), saved searches/alerts, blocks, and moderation reports.
- **Private Messaging:** Read inbox summaries, list conversations, read threads (pure read without side effects), mark as read, send replies, or delete conversations (two-step confirmation).
- **Community Forums & Live Chat:** Browse forum channels and topics, read threads, create topics, reply, edit or delete your own posts (two-step), list live chat rooms, check online members, read recent chat messages, and post to chat.
- **Account & Session Safety:** Inspect your member identity and subscription status (read-only — **no payments or billing actions over MCP**), and immediately revoke the 1-hour MCP session (`deconnecter`).

---

## Version française — Connecteur MCP AffectionPlus.com

Adresse du serveur (Streamable HTTP) : `https://mcp.capit.net/mcp` — connexion OAuth avec votre compte [Affection.org](https://www.affection.org) / [AffectionPlus.com](https://www.affectionplus.com) existant (aucune création de compte).

### Brancher
- **Claude** : Paramètres › Connecteurs › Ajouter un connecteur personnalisé › `https://mcp.capit.net/mcp`.
- **ChatGPT / Codex** : Paramètres › Applications › ajouter un serveur MCP › `https://mcp.capit.net/mcp`.
- **Claude Code** : `claude mcp add --transport http affectionplus https://mcp.capit.net/mcp`
- **Gemini CLI** : `gemini extensions install https://github.com/alexiscomte/affectionplus-mcp` · **Antigravity** : `serverUrl` dans `mcp_config.json`.
- **Cursor, VS Code, Windsurf, Grok, Mistral, Perplexity** : ajouter un serveur MCP distant avec la même adresse.

### Outils (47)
- **Jeanne** : poser une question à l'assistante du site.
- **Personnalité** : mes résultats (Big Five, façon d'aimer, attachement, animal, aura), leur visibilité, compatibilités et partage.
- **Annonces** : recherche, lecture, ma fiche, modification, visibilité, visites, coups de cœur, blocages, signalements, recherches mémorisées.
- **Messagerie, forum, chat** : lire, répondre, écrire.
- **Compte** : identité, abonnement en lecture seule, déconnexion.

Les outils d'écriture sont annotés (`readOnlyHint`, `destructiveHint`) ; les suppressions se font en deux temps. Aucun paiement par le connecteur.

Exemples : « Que dit mon résultat d'attachement ? », « Cherche des annonces de femmes de 40 à 50 ans près de Lyon », « Réponds à Marie dans ma messagerie : … », « Demande à Jeanne comment fonctionne le crush ».

**Support & Confidentialité :** [CONFIDENTIALITE.md](CONFIDENTIALITE.md) · `webmaster@affection.org`
