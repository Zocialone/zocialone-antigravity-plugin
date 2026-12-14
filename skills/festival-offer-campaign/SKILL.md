---
name: festival-offer-campaign
description: >-
  Plan a festival or offer campaign with the ZocialOne MCP tools: a posting
  calendar, captions and creatives saved as drafts, and a WhatsApp broadcast
  prepared for approval. Use when the user plans a festival (Diwali, Navratri,
  Eid, Christmas, Pongal and others), a sale, a launch or any offer campaign.
---

# Festival or offer campaign

Everything this skill makes is a draft. Nothing is posted, sent or paid for without the user's explicit yes.

## Steps

1. Call `list_linked_accounts` first. Note which platforms are linked and their account ids.
2. Get the brief: the festival or offer, dates, audience, the exact offer (price, discount, code, last date), languages (English, Hindi, Hinglish or a regional language) and platforms. Never invent a price, date or code; ask.
3. Read the brand with `get_brand_kit` (`list_brand_kits` when there are several), so colours, voice and contact details are right.
4. Optionally see what worked before with `get_my_account_analytics` and its top posts.
5. Propose a calendar as a table: date, time (IST), platform, format (post, carousel, reel, story), the idea and the caption. Ask for changes before making anything.
6. Creatives: `generate_marketing_image` and `generate_marketing_video` cost credits. Say what each will cost, and generate only after the user agrees. Report `credits_remaining`.
7. Save every post with `save_post_draft`, with its accounts, caption, media and `scheduleddt` (UTC). Tell the user where to find the drafts. Do not call any `create_*_post` tool in this skill: those publish at once.
8. If the campaign needs a link or QR code, offer `create_trackable_link` so clicks are counted.
9. WhatsApp broadcast, when the user wants one:
   1. Find the number with `whatsapp_list_accounts` and `whatsapp_list_phone_numbers`.
   2. Pick an approved marketing template with `whatsapp_list_templates` and `whatsapp_get_template`. If none fits, draft the template text and submit it with `whatsapp_create_template` only after the user's yes; Meta reviews it, usually within 24 hours.
   3. Load the customer list the user attached with `whatsapp_import_contacts`, and ask how these people agreed to hear from the business; never guess the opt-in.
   4. Prepare it with `whatsapp_prepare_broadcast`. This keeps a draft and sends nothing.
   5. Show the card: how many people, the message as the first person gets it, the time, and Meta's cost. Call `whatsapp_send_broadcast` only after the user's explicit yes to that card. It spends money and cannot be undone, though it can be paused or cancelled.
10. Paid ads are optional. `draft_linkedin_ads_campaign` and `draft_chatgpt_ads_campaign` make drafts only: nothing reaches LinkedIn or ChatGPT Ads until the owner approves the plan in Zoe (https://app.zocialone.ai/zoe).
11. Close with a summary: drafts saved, creatives made and credits used, the broadcast prepared but not sent, and what still needs the user's yes.

## Rules

- No post, send or spend without the user's explicit yes to the exact item.
- A yes to the plan is not a yes to post or send. Ask again at each step that acts.
- Keep festival greetings respectful and accurate to the festival and region.
