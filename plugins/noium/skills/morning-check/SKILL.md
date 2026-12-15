---
name: morning-check
description: Morning catch-up on client messages in Noium. Use when the user asks for a morning check, what is new, what they missed, or which clients are waiting for a reply.
argument-hint: "[since, e.g. yesterday or 2026-12-14]"
---

# Morning check

Catch the user up on client messages and show what looks like it needs a reply.

Period: $ARGUMENTS. When empty, cover everything since the start of the
previous working day (on a Monday, since Friday).

## Steps

1. Call `get_latest_messages`, paging with `offset` until messages are older
   than the period, or 200 messages have been read, whichever comes first. Say
   so if the limit cut the period short.
2. Group the messages by client, then by conversation.
3. Judge who wrote the newest message in each conversation. Noium gives only a
   sender label (a name or an email), not which side it is on, so decide from:
   the client's `contact_email` (from `get_clients`), an address on the client's
   own email domain, a sender name not on the firm's side of earlier replies,
   and what the message says. A conversation **looks unanswered** when the
   newest message seems to come from the client.
4. List the conversations that look unanswered first, oldest wait first:
   client, subject, who wrote (as Noium names them), when, and one line on what
   they want. Put any you could not judge under "check yourself".
5. Then list the rest briefly: conversations where the firm answered last, and
   any message with `delivery_status` bounced (it never arrived; name the
   address if given).
6. Name the period you covered in the answer. A client who wrote before it and
   is still waiting does not show up, so offer to look further back.
7. End with an offer: read a conversation in full (`get_conversation_messages`),
   or draft replies to the ones waiting.

If there are no messages in the period, say so in one sentence, name the
period, offer to look further back, and stop.

## Replies

Draft replies in the client's language as seen in the thread. Show each draft;
send only when the user says so, with `send_conversation_message` into the same
conversation, which shows the server's preview and needs the user's yes.

## Language

Reply in the language the user writes in. When they typed only the command,
use the language of their earlier messages in this chat; with none, the
language most of the client messages are in; otherwise English.
