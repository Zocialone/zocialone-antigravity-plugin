# ZocialOne plugin installation

## Overview

The ZocialOne plugin connects the Antigravity agent to your ZocialOne brand through ZocialOne's hosted MCP server. Once it is on, you can publish, read analytics, answer comments and reviews, and run WhatsApp from the Antigravity chat.

Setup takes four steps and about three minutes:

1. Install the plugin
2. Generate a ZocialOne API key
3. Turn the plugin on and paste the key
4. Check that it works

## Prerequisites

- A ZocialOne account, with at least one social account linked. New to ZocialOne? Start at https://www.zocialone.ai.
- Antigravity (the App, the CLI or the IDE).

## Step 1: Install the plugin

**From this repository (works today).**

```
agy plugin install https://github.com/Zocialone/zocialone-antigravity-plugin
```

Or from a local copy:

```
git clone https://github.com/Zocialone/zocialone-antigravity-plugin
agy plugin install ./zocialone-antigravity-plugin
```

**From the Antigravity Marketplace (once ZocialOne is listed).** In the Antigravity App, open **Customizations**, then the **Marketplace** tab, search for `ZocialOne` and click **+**. In the CLI:

```
agy plugin install zocialone@antigravity-plugins-partners
```

The plugin installs turned off. This is expected: it needs your API key before its MCP server can start.

## Step 2: Generate a ZocialOne API key

1. Sign in to ZocialOne at https://app.zocialone.ai/zoe.
2. Open **Ask Zoe**, then **API Keys**.
3. Generate a key and copy it.

The key belongs to one brand. It can reach that brand's linked channels and nothing else. Keep it private, as you would a password.

## Step 3: Turn the plugin on and paste the key

**Antigravity App.** Open **Customizations**, then the **Installed** tab, then **ZocialOne**. Turn the plugin on. When Antigravity asks for **ZocialOne API key**, paste the key and save.

**Antigravity CLI.**

```
agy plugin enable zocialone
```

The CLI asks for the key, or open `/plugin` and turn ZocialOne on to fill it in.

Antigravity sends the key to ZocialOne in an HTTPS `Authorization` header. It is never put in a URL, and it is not stored in the plugin's files.

## Step 4: Check that it works

In the Antigravity chat, ask:

```
Which of my accounts are connected?
```

The agent calls `list_linked_accounts` and lists your linked channels. Then try a starter prompt, such as "Which Instagram post did best last week?", or a skill: `/weekly-social-report`, `/reply-to-inbox` or `/festival-offer-campaign`.

## Approvals

The agent shows you the exact post, reply or message and waits for your explicit yes before anything goes out. Drafts wait in ZocialOne. A WhatsApp broadcast is prepared first, with the people and Meta's cost shown, and sent only after your yes. LinkedIn and ChatGPT ads are drafted here and approved by you in Zoe. Images and videos use ZocialOne credits, and the agent tells you the cost first.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| No ZocialOne tools in the chat | The plugin is still off or has no key. Do Step 3, then restart the server from the plugin's **MCP** tab. |
| The server says the key is not valid | The key was mistyped, deleted or replaced. Generate a new key (Step 2) and paste it into the plugin's settings. |
| Only WhatsApp API tools appear | The key is a WhatsApp API key. Use a key from **Ask Zoe**, then **API Keys**. |
| No accounts listed | Link your social accounts in ZocialOne first, then ask again. |
| Research, trends or Google Ads are missing | They are only in Zoe, ZocialOne's own assistant, at https://app.zocialone.ai/zoe. |

## Revoke or replace the key

Delete the key in ZocialOne under **Ask Zoe**, then **API Keys**. Access stops at once. Your channels stay connected and anything already scheduled is unaffected. To keep using the plugin, generate a new key and paste it into the plugin's settings.

## Uninstall

In the Antigravity App, open **Customizations**, then **Installed**, then **ZocialOne**, and remove it. In the CLI:

```
agy plugin uninstall zocialone
```

Then delete the key in ZocialOne if you no longer need it.

## Help

- ZocialOne MCP server: https://www.zocialone.ai/mcp/
- Security: https://www.zocialone.ai/mcp/security/
- Contact: https://www.zocialone.ai/contact/
