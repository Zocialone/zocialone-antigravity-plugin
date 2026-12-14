---
name: reply-to-inbox
description: >-
  Answer unanswered comments, direct messages and Google reviews through the
  ZocialOne MCP tools: draft each reply, show it, and send only after the
  user's explicit yes. Use when the user asks about unanswered comments,
  pending DMs, new reviews, or wants help replying to customers.
---

# Reply to the inbox

Replies are public or go straight to a customer, and they cannot be taken back. Draft first, show the exact words, and send only after the user's explicit yes to those words.

## Steps

1. Call `list_linked_accounts` first. Note the account ids for Instagram, Facebook, LinkedIn and Google Business Profile.
2. Collect what is waiting:
   - comments and mentions: `get_inbox_comments` with `is_responded` set to `false` (use `get_comment_detail` for context);
   - direct messages: `get_inbox_dms`, then `get_dm_thread` for a conversation's words;
   - Google reviews: `get_google_reviews` for each location, newest first.
   Respect the period the user gives, for example the last 48 hours.
3. Group the items: questions, complaints, praise, spam. Put complaints and low ratings first.
4. Before writing, check `get_saved_replies` for answers the team already uses, and `get_brand_kit` for the brand's voice. Never invent a price, date, policy, discount or promise; ask the user when a fact is missing.
5. Draft one reply per item, in the language the customer wrote in (English, Hindi, Hinglish or a regional language). Keep it short, warm and specific.
6. Show the drafts as a numbered list. For each one show the account, the original comment, review or message, and the exact reply. Ask which to send, change or skip.
7. Send only the replies the user approved, word for word:
   - a public comment or mention: `reply_to_comment` (Instagram, Facebook or LinkedIn);
   - a private answer to an Instagram or Facebook commenter: `send_private_reply` (Meta allows one per comment, within 7 days);
   - a Google review: `reply_to_google_review` (it replaces any reply already there).
   This connector cannot send a reply inside a DM conversation. For a DM, give the user the approved words to send from the ZocialOne inbox.
8. After sending, offer to mark the items resolved with `update_inbox_item_status`, and to keep a reply the team will reuse with `save_inbox_reply`.

## Rules

- No reply is sent without the user's explicit yes to its exact words and account. A yes to one reply is not a yes to the others.
- If the user edits a draft, show the final words again before sending.
- Report what was sent, what was skipped, and anything a platform refused.
