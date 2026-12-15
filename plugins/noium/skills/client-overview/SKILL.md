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

"This month" below means the current month unless the user named a period.

1. Recent messages: `get_client_conversation_messages` — the latest few, and
   whether the conversation looks unanswered (the newest message seems to come
   from the client: their `contact_email`, their email domain, or the content;
   Noium gives only a sender label, so say it is a judgement).
2. Unpaid invoices: `get_client_invoices` with no month filter and status
   `approved` and `paid`, keeping those whose `due_amount` is above zero (a
   draft or cancelled invoice is not unpaid). Follow `next_offset` until all
   pages are read. Overdue ones first (`due_at` before today).
3. This month's invoices: `get_client_invoices` for this month, all pages via
   `next_offset`; total purchases and sales separately, per currency.
4. Documents not booked yet: `get_client_documents` from any month, keeping
   those with no `invoice` yet, and any with `missing_fields`.
5. Missing documents: `get_client_missing_documents` for this month, status
   `waiting`.
6. Payables: `get_client_payables` with `due_to` 14 days from today and no
   status filter (it takes one state at a time). Keep those that are
   not paid or cancelled, so overdue ones stay in; list overdue first, and
   any `failed`.

## Answer

Lead with two or three lines on what needs attention now. Then one short section
per area above, with counts even when zero. Keep amounts in their own currency.

If one area returns `restricted` or `error`, still show the others, and say which
area could not be read and why. Never present a failed read as "nothing there".

End by offering the obvious next step, such as reading a thread, drafting a
reply or reminding the client about missing documents.

## Language

Reply in the language the user writes in. When they typed only the command,
use the language of their earlier messages in this chat; with none, the
language most of the client messages are in; otherwise English.
