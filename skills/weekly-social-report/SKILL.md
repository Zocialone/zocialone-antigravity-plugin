---
name: weekly-social-report
description: >-
  Build a weekly report on how the user's linked social accounts performed,
  using the ZocialOne MCP tools. Use when the user asks how their social media
  did this week or last week, wants a weekly summary for a team or a client, or
  asks which posts or platforms worked best.
---

# Weekly social report

This skill only reads. It never posts, replies, sends a message or spends credits.

## Steps

1. Call `list_linked_accounts` first. Note each platform, account name and account id. If nothing is linked, tell the user to link their accounts in ZocialOne at https://app.zocialone.ai and stop.
2. Settle the week. By default use the last 7 full days in India time (IST), unless the user names another period or time zone.
3. Read the overview with `get_my_account_analytics` (period `7 days`, accounts `all`, or the accounts the user named). It returns posts, views, engagement, engagement rate and followers, each against the week before, and the top posts.
4. For the best and the weakest posts, read `get_my_post_analytics` to explain why each one did well or badly.
5. Add depth only where the user wants it, with the platform tools, for example `get_instagram_post_analytics`, `get_facebook_page_analytics`, `get_linkedin_content_analytics`, `get_youtube_channel_analytics`, `get_threads_insights`, `get_pinterest_overall_performance` and `get_google_business_analytics`.
6. Check what went out with `get_post_history`, and flag any post that failed (`get_post_status`).
7. If the user tracks links or QR codes, add clicks from `get_links_summary`.
8. If Google Business Profile is linked, count unanswered reviews with `get_google_review_metrics`.

## Report shape

1. Headline: one short paragraph on the week.
2. A table with one row per platform: posts, views, engagement, followers, and the change against the week before.
3. The top 3 posts and the weakest 3, each with a one-line reason.
4. What worked, what did not, and 3 concrete things to try next week.
5. How many comments, messages and reviews wait for an answer, with an offer to draft replies (the `reply-to-inbox` skill).

## Rules

- Use only numbers the tools return. If a tool fails or a platform has no data, say so; never estimate a number.
- Use account names in the report, not internal ids.
- Offer next steps, but never post, reply, send or generate a paid creative without the user's explicit yes.
