---
name: client-overview
description: One-page overview of a single client in Noium. Use when the user asks how a client is doing, wants a summary of a client before a call, or asks for everything about one client.
argument-hint: "<client>"
---

# Client overview

Give a one-page picture of one client: $ARGUMENTS.

If no client is named, ask which one. If the name matches none or several,
ask which one is meant, naming the candidates from `get_clients`.

## Gather

Read these for the client (the current month unless the user named a period):

1. Recent messages: `get_client_conversation_messages` — the latest few, and
   whether the client is waiting for a reply.
2. Invoices: `get_client_invoices` — unpaid ones (`due_amount` above zero),
   overdue first, and this month's totals for purchases and sales.
3. Documents not booked yet: `get_client_documents` — those with no invoice yet,
   and any with missing fields.
4. Missing documents: `get_client_missing_documents`, status `waiting`.
5. Payables: `get_client_payables` — due in the next 14 days, and any failed.

## Answer

Lead with two or three lines on what needs attention now. Then one short section
per area above, with counts even when zero. Keep amounts in their own currency.

If one area returns `restricted` or `error`, still show the others, and say which
area could not be read and why. Never present a failed read as "nothing there".

End by offering the obvious next step, such as reading a thread, drafting a
reply or reminding the client about missing documents.
