---
name: morning-check
description: Morning catch-up on client messages in Noium. Use when the user asks for a morning check, what is new, what they missed, or which clients are waiting for a reply.
argument-hint: "[since, e.g. yesterday or 2026-12-14]"
---

# Morning check

Catch the user up on client messages and show what needs a reply first.

Period: $ARGUMENTS. When empty, cover everything since the start of the
previous working day (on a Monday, since Friday).

## Steps

1. Call `get_latest_messages`, paging with `offset` until messages are older
   than the period, or 200 messages have been read, whichever comes first. Say
   so if the limit cut the period short.
2. Group the messages by client, then by conversation.
3. A conversation is **waiting for a reply** when its newest message in the
   period came from the client rather than the firm. List those first, oldest
   wait first: client, subject, who wrote, when, and one line on what they want.
4. Then list the rest briefly: conversations where the firm answered last, and
   any message with `delivery_status` bounced (it never arrived; name the
   address if given).
5. End with an offer: read a conversation in full (`get_conversation_messages`),
   or draft replies to the waiting ones.

If there are no messages in the period, say so in one sentence and stop.

## Replies

Draft replies in the client's language as seen in the thread. Show each draft;
send only when the user says so, with `send_conversation_message` into the same
conversation, which shows the server's preview and needs the user's yes.
