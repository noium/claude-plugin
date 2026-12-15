# Noium Claude Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make `noium/claude-plugin` a public plugin marketplace that installs a `noium` plugin connecting Claude to the hosted Noium server, with guidance and three routines.

**Architecture:** Files only, no code. The repo root holds the marketplace manifest; `plugins/noium/` holds the plugin (manifest, HTTP server entry, four skills, README). The plugin relies on the server's own OAuth and its own approval flow for writes.

**Tech Stack:** Claude Code plugin format (JSON manifests, `SKILL.md` with YAML frontmatter). Checked with `claude plugin validate` (Claude Code 2.1.347).

**Spec:** `docs/superpowers/specs/2026-12-15-noium-plugin-design.md`

## Global Constraints

- Server URL: `https://mcp.noium.com/mcp`, type `http`, server key `noium`. No `oauth` block: the server does dynamic client registration.
- Marketplace name `noium`; plugin name `noium`; plugin version `0.1.0`; owner/author name `Noium`; homepage `https://mcp.noium.com`. No personal emails.
- Skill names (kebab-case, = folder names): `working-with-noium`, `morning-check`, `missing-documents`, `client-overview`.
- Skills never restate the server's status/approval rules; they point to them. No routine sends or creates anything without the user's yes (the server's `approval_required` → `confirm_action`).
- Skills tell Claude to answer in the user's language (Lithuanian or English). READMEs carry both languages.
- Every file ≤ 400 lines.

## Review Focus

- A user with many clients runs the missing-documents routine with no client named → it must page `get_clients` and stop to ask before checking more than 20 clients, not fire hundreds of calls. Pinned in Task 2's skill text.
- A routine meets `restricted` or `error` from the server → it reports that per the server's instructions and carries on with the other parts, never presents it as "nothing found". Pinned in Task 2 (working-with-noium points to the status rules; each routine says to keep partial results).
- The user names a client that matches none, or several → the routine asks which one, using `get_clients`. Pinned in Task 2 (client-overview, missing-documents).
- A Lithuanian user → replies in Lithuanian. Pinned in Task 2 (working-with-noium).
- The repo fails the directory's checks (e.g. a missing README) → caught by `claude plugin validate --profile directory --strict` in Task 3.

---

### Task 1: Marketplace, plugin manifest and server connection

**Files:**
- Create: `.claude-plugin/marketplace.json`
- Create: `plugins/noium/.claude-plugin/plugin.json`
- Create: `plugins/noium/.mcp.json`

**Interfaces:**
- Produces: plugin at `plugins/noium`, server key `noium` (tools appear to Claude under that server).

- [ ] **Step 1: Run the check before the files exist**

Run: `claude plugin validate .`
Expected: FAIL (no manifest found).

- [ ] **Step 2: Write the three files**

`marketplace.json`: `name: "noium"`, `owner: {name: "Noium"}`, `metadata.description`, one plugin `{name: "noium", source: "./plugins/noium", description, category: "productivity", homepage}`.
`plugin.json`: `name`, `version: "0.1.0"`, `description`, `author: {name: "Noium"}`, `homepage`, `repository: "https://github.com/noium/claude-plugin"`, `license: "MIT"`, `keywords`.
`.mcp.json`: `{"mcpServers": {"noium": {"type": "http", "url": "https://mcp.noium.com/mcp"}}}`.

- [ ] **Step 3: Run the check**

Run: `claude plugin validate . && claude plugin validate plugins/noium`
Expected: both pass (README warning is fine until Task 3).

- [ ] **Step 4: Commit**

### Task 2: Skills

**Files:**
- Create: `plugins/noium/skills/working-with-noium/SKILL.md`
- Create: `plugins/noium/skills/morning-check/SKILL.md`
- Create: `plugins/noium/skills/missing-documents/SKILL.md`
- Create: `plugins/noium/skills/client-overview/SKILL.md`

**Interfaces:**
- Consumes: server `noium` tools: `get_latest_messages`, `get_conversation_messages`, `get_clients`, `get_client_missing_documents`, `get_client_conversation_messages`, `get_client_invoices`, `get_client_payables`, `get_client_documents`, `create_conversation`, `send_conversation_message`.

- [ ] **Step 1: `working-with-noium`** — model-invoked on questions about the user's clients, client messages, documents, invoices or payables in Noium. Body: use Noium tools for these; follow the server's own instructions on `status` and approvals; name clients and people, never ids; reply in the user's language; if Noium tools are missing, say the plugin's Noium connection needs signing in (Claude → connectors / `/mcp`).
- [ ] **Step 2: `morning-check`** — `get_latest_messages` (today and since the last working day), group by client, mark which look unanswered (last message from the client), list what needs a reply first; offer to read a thread or draft a reply; drafting is free, sending goes through the server's preview and the user's yes.
- [ ] **Step 3: `missing-documents`** — argument `[client] [month YYYY-MM]`. With a client: `get_client_missing_documents` (status waiting). Without: `get_clients` page by page; above 20 clients ask before going on. Output per client: counterparty, amount, month. Offer a reminder message per client (`send_conversation_message` into an existing missing-documents thread found with `get_conversations`, else `create_conversation`), each shown first and sent only on yes. Ambiguous/unknown client → ask with names from `get_clients`.
- [ ] **Step 4: `client-overview`** — argument `<client>`. Resolve the client (ask if none/several match), then in one answer: recent messages (`get_client_conversation_messages`), unpaid and recent invoices (`get_client_invoices`), documents not booked yet (`get_client_documents`), missing documents this month, payables due soon (`get_client_payables`). Keep any part that worked when another returns `restricted`/`error`, and say which part could not be read.
- [ ] **Step 5: Run the check**

Run: `claude plugin validate plugins/noium --strict`
Expected: pass, four skills found, no frontmatter warnings.

- [ ] **Step 6: Commit**

### Task 3: READMEs and install check

**Files:**
- Create: `README.md` (repo: what it is, how to add the marketplace in Claude desktop and Claude Code; LT + EN)
- Create: `plugins/noium/README.md` (what the plugin does, the routines, sign-in, privacy note that it holds no data; LT + EN)

- [ ] **Step 1: Write both READMEs**

Install commands: `/plugin marketplace add noium/claude-plugin`, then `/plugin install noium@noium`.

- [ ] **Step 2: Run the directory checks**

Run: `claude plugin validate . --strict && claude plugin validate plugins/noium --profile directory --strict`
Expected: pass.

- [ ] **Step 3: Install locally and look**

Run: `claude plugin marketplace add ./ && claude plugin install noium@noium && claude plugin details noium@noium`
Expected: four skills and the `noium` MCP server listed. Then `claude plugin uninstall noium@noium && claude plugin marketplace remove noium` to leave the container clean.

- [ ] **Step 4: Commit, push, open the PR**

PR lists related places found (rule 1): the server's setup page and README (`server/src/setup.ts`, `server/src/copy.ts` in `noium/noium-mcp-server`) still describe only the manual connector — a follow-up there.
