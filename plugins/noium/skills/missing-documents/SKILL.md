---
name: missing-documents
description: Check which documents clients still owe in Noium and offer reminders. Use when the user asks which clients are missing documents, what a client still owes for a month, or wants to remind clients to send documents.
argument-hint: "[client] [month YYYY-MM]"
---

# Missing documents

Show which documents clients still owe, and offer to remind them.

Request: $ARGUMENTS. It may name a client, a month (YYYY-MM), both or neither.
Without a month, use the current month.

## One client named

1. Call `get_client_missing_documents` with the client and month, status
   `waiting`. If the client matches none or several, ask which one (see the
   working-with-noium guidance).
2. List each item: supplier or customer, purchase or sale, expected amount and
   currency, title or document number, and the month.

## No client named

1. Call `get_clients`, page by page. If there are more than 20 clients, say how
   many there are and ask whether to check them all, or only some, before going on.
2. For each client, call `get_client_missing_documents` for the month, status
   `waiting`.
3. Show only clients that owe something, most items first, with a count and the
   largest amounts. Then one line: how many clients owe nothing.
4. If a client's check returns `restricted` or `error`, keep the other results
   and list that client under "could not check", with the reason.

## Reminders

Offer to remind the clients that owe documents. For each client the user picks:

1. Draft a short, polite message in the client's language, listing exactly what
   is missing for which month.
2. Look for an open missing-documents conversation with that client
   (`get_conversations`). If one exists, reply in it with
   `send_conversation_message`; otherwise start one with `create_conversation`.
3. Each send shows the server's preview and waits for the user's yes. Never send
   several reminders on one yes unless the user saw every preview.

## Language

Reply in the language the user writes in. When they typed only the command,
use the language of their earlier messages in this chat; with none, the
language most of the client messages are in; otherwise English.
