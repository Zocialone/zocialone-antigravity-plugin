<p align="center">
  <img src="assets/logo.png" alt="ZocialOne" width="96" height="96">
</p>

# ZocialOne for Antigravity

ZocialOne is an AI marketing platform with four products: **Zoe Social** (posts, analytics and replies across 7 social platforms), **Zoe WhatsApp** (templates, campaigns and customer chats), **Zoe Ads** (Meta, Google, LinkedIn, X and ChatGPT ads) and **Zoe Commerce** (Amazon and Flipkart listings, prices and orders). This plugin connects Antigravity to ZocialOne's hosted MCP server, so your agent can publish to 7 platforms, read analytics, answer comments and reviews, run WhatsApp campaigns, and plan LinkedIn and ChatGPT ads, all from a chat. Anything that posts, replies, sends or spends waits for your yes.

Platforms: Instagram, Facebook, LinkedIn, YouTube, Pinterest, Threads and Google Business Profile.

Languages: English, Hindi, Hinglish and Indian regional languages.

## What is in the plugin

| Part | What it does |
| --- | --- |
| `mcp_config.json` | Connects to ZocialOne's MCP server at `https://mcp.zocialone.ai/mcp` with your own API key. |
| `skills/weekly-social-report` | `/weekly-social-report`: a weekly report across your linked accounts, with what worked and what to try next. Read only. |
| `skills/reply-to-inbox` | `/reply-to-inbox`: finds unanswered comments, DMs and Google reviews, drafts replies, shows them, and sends only what you approve. |
| `skills/festival-offer-campaign` | `/festival-offer-campaign`: plans a festival or offer campaign as post drafts and a WhatsApp broadcast prepared for your approval. |

## Tool groups

The server has 164 tools. The live list is at https://www.zocialone.ai/mcp/tools/.

| Group | Tools | Examples |
| --- | --- | --- |
| Publish | 17 | One tool per platform, post now or at a set time, drafts, and checks on what went out |
| Generate the creative | 4 | Marketing images, short videos, joining clips |
| Report and analyse | 23 | Follower growth, engagement, demographics, per-post results |
| Reply and moderate | 23 | Comments, mentions, DMs, Google reviews, saved replies |
| Run WhatsApp | 21 | Templates, contact lists, broadcasts, delivery status |
| Plan LinkedIn Ads | 19 | Campaigns, audiences, ads, lead forms, results |
| Plan ChatGPT Ads | 20 | Campaigns, audiences, product feeds, spend limits, results |
| Keep the brand kit | 9 | Brand colours, voice, website pages, competitors |
| Track links and QR codes | 8 | Short links and QR codes that count every click |

Some ZocialOne features stay inside Zoe, ZocialOne's own assistant, and are not in this server: Meta and Google Ads, Zoe Commerce (Amazon and Flipkart), open research and trends. Use them in Zoe at https://app.zocialone.ai/zoe.

## Setup

You need a ZocialOne account with your social accounts linked. New to ZocialOne? Start at https://www.zocialone.ai.

1. Install the plugin from this repository: `agy plugin install https://github.com/Zocialone/zocialone-antigravity-plugin`. Once ZocialOne is listed in the Antigravity Marketplace, you will also be able to add it from **Customizations**, then **Marketplace**.
2. Get your API key. Sign in at https://app.zocialone.ai/zoe, open **Ask Zoe**, then **API Keys**, and generate a key.
3. Paste the key when Antigravity asks. The plugin stays off until its key is set. In the Antigravity App, open **Customizations**, then **Installed**, then **ZocialOne**, turn it on and paste the key. In the Antigravity CLI, run `agy plugin enable zocialone` or open `/plugin`.
4. Try it: "Which of my accounts are connected?", then one of the starter prompts.

Step-by-step instructions and troubleshooting are in [docs/plugin-installation.md](docs/plugin-installation.md).

## Safety

- **Your approval first.** Posts, replies, WhatsApp sends and ad changes act only after your yes. The publish and reply tools act as soon as they are called, so the server and the skills tell the agent to show you the exact words and get your explicit yes first. Drafts wait in ZocialOne for you. WhatsApp broadcasts are prepared first, with the people and the cost shown, and sent only after your yes. Ads are drafted here and approved by you in Zoe.
- **Credits.** Images and videos use ZocialOne credits. The agent tells you the cost before it makes one.
- **The key is your own.** It belongs to one brand in your ZocialOne workspace and can reach only that brand's channels. Your social passwords are never shared: your channels stay connected to ZocialOne through each platform's own sign-in.
- **The key stays out of the plugin.** Antigravity asks for it when you turn the plugin on and sends it to ZocialOne in an HTTPS `Authorization` header, never in a URL. This repository holds no key. Never commit your key or paste it into a chat.
- **Revoke at any time.** Delete the key in ZocialOne under **Ask Zoe**, then **API Keys**. Access stops at once for every client using it. Your channels stay connected and anything already scheduled is unaffected. To use the plugin again, generate a new key and paste it into the plugin's settings.
- **One brand at a time.** Each key is scoped to one brand. To work on another brand, replace the key in the plugin's settings.

More on security: https://www.zocialone.ai/mcp/security/

## Documentation

- ZocialOne MCP server: https://www.zocialone.ai/mcp/
- All tools: https://www.zocialone.ai/mcp/tools/
- Setup guide: https://www.zocialone.ai/mcp/setup/
- Security: https://www.zocialone.ai/mcp/security/
- Installing this plugin: [docs/plugin-installation.md](docs/plugin-installation.md)

## For developers

```
zocialone-antigravity-plugin/
  plugin.json            manifest
  mcp_config.json        the hosted MCP server and its API key variable
  assets/logo.png        square logo, 640 x 640
  skills/<name>/SKILL.md the three skills
  docs/                  installation guide
```

- The server is remote streamable HTTP at `https://mcp.zocialone.ai/mcp`. It takes the API key as `Authorization: Bearer <key>`. OAuth is not supported.
- Every request also carries `X-ZocialOne-Client: antigravity-plugin`, so ZocialOne can tell plugin traffic apart.
- Check the plugin before a change: `agy plugin validate --strict .`
- At runtime Antigravity names the server `zocialone_zocialone` (the plugin name, then the server key).

## Support

Contact ZocialOne through https://www.zocialone.ai/contact/.

## License

Apache-2.0. See [LICENSE](LICENSE).
