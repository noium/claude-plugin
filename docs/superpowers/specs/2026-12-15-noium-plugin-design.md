# Noium plugin for Claude — design

## Why

Accountants connect Claude to Noium today by hand: add a custom connector, create a
"Noium" project, paste instructions (the setup page on mcp.noium.com). A plugin makes
that one install, and lists Noium where Claude users look for add-ons.

## Goals

- One public repo (`noium/claude-plugin`) that is both a plugin marketplace and the
  `noium` plugin. Works in Claude Code and in Claude desktop (Cowork).
- The plugin connects Claude to the hosted Noium server (`https://mcp.noium.com/mcp`).
  Sign-in is the server's own OAuth: first use opens the Noium sign-in and the
  organization picker.
- Bundled guidance: name clients rather than ids, show the server's preview and wait
  for the user's yes before any write, reply in the user's language (Lithuanian or
  English).
- Three ready-made routines: morning check, missing documents, client overview.
- README in Lithuanian and English.

## Non-goals

- No code of its own: no local server, no hooks, no agents.
- No changes to the Noium server in this work. Its setup page gaining an "install the
  plugin" path is a separate change (it needs Lithuanian and English copy and tests).
- Submitting to Anthropic's plugin directory is a later step, done by Noium.

## Anti-goals

- Guidance that contradicts the server's own instructions (status handling, approvals).
  The plugin adds to them, never restates or overrides them.
- A routine that sends anything without the user's yes.

## Approaches

1. **Marketplace + plugin in this repo (chosen).** Root `.claude-plugin/marketplace.json`
   lists one plugin at `plugins/noium/`. Anyone adds the marketplace by repo name;
   the same folder is what gets submitted to Anthropic's directory.
2. Plugin only, no marketplace: only installable from Anthropic's directory once
   accepted, so nothing works until then.
3. Uploaded by each Team/Enterprise admin as a file: no updates, no public listing.

## Design

```
.claude-plugin/marketplace.json      marketplace "noium", one plugin
plugins/noium/
  .claude-plugin/plugin.json         name noium, version 0.1.0
  .mcp.json                          http server https://mcp.noium.com/mcp
  skills/working-with-noium/         background guidance, loads on Noium questions
  skills/morning-check/              new client messages, what needs a reply
  skills/missing-documents/          who still owes documents; offer reminders
  skills/client-overview/            one client: messages, invoices, missing docs, payables
  README.md                          Lithuanian + English
README.md                            repo readme: how to add the marketplace (LT + EN)
```

Routines use the server's existing tools (`get_latest_messages`, `get_clients`,
`get_client_missing_documents`, `get_client_conversation_messages`,
`get_client_invoices`, `get_client_payables`, `create_conversation`,
`send_conversation_message`). Every write still goes through the server's
`approval_required` → `confirm_action` flow.

## Checks

- `claude plugin validate` passes for the plugin and the marketplace.
- A local install from this repo loads the plugin and lists its skills and server.

## Left to the builder

- Exact wording of each skill, within the rules above.
