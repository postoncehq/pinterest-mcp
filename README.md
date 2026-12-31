<p align="center"><img src=".github/cover.png" alt="Pinterest MCP server for Claude, ChatGPT, Cursor and Codex" width="100%"></p>

# Pinterest MCP Server

Pinterest MCP server for Claude, ChatGPT, Cursor and Codex. Your AI agent can write, publish and schedule Pinterest pins, carousels and video pins, with a title, description, board and destination link, through Pinterest's official API. There's no scraping, no browser automation and no Pinterest developer app to set up.

It runs on [PostOnce](https://postonce.to?utm_source=github&utm_campaign=pinterest-mcp)'s hosted MCP server and comes with Pinterest skills, so your agent writes keyword-led pins, makes 1000×1500 pin images and turns one blog post into a month of fresh pins.

**[Start free for 7 days, no card →](https://postonce.to?utm_source=github&utm_campaign=pinterest-mcp)** ![Used by thousands of creators](https://img.shields.io/endpoint?url=https%3A%2F%2Fpostonce.to%2Fapi%2Fpublic-stats%2Fbadge&style=flat-square)

[![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=pinterest-mcp) [![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=pinterest-mcp) [![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=pinterest-mcp) [![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=pinterest-mcp) [![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white&logo=cursor)](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=pinterest-mcp) [![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=for-the-badge&logoColor=white&logo=googlegemini)](https://postonce.to/integrations/gemini?utm_source=github&utm_campaign=pinterest-mcp) [![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logoColor=white&logo=x)](https://postonce.to/integrations/grok?utm_source=github&utm_campaign=pinterest-mcp) [![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logoColor=white&logo=n8n)](https://postonce.to/integrations/n8n?utm_source=github&utm_campaign=pinterest-mcp) [![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logoColor=white&logo=make)](https://postonce.to/integrations/make?utm_source=github&utm_campaign=pinterest-mcp) [![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logoColor=white&logo=zapier)](https://postonce.to/integrations/zapier?utm_source=github&utm_campaign=pinterest-mcp) [![Any MCP client](https://img.shields.io/badge/Any_MCP_client-1D4ED8?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=pinterest-mcp)

```
You:    Make pins for my sourdough starter guide and spread them over the next
        four weeks. Link them to the article.
Claude: Used the pinterest-blog-to-pins skill. Here are 6 pins, each with its own
        image, title and description, all linking to the guide. Scheduled on
        PostOnce for Mon and Thu at 8:00 PM on your "Sourdough Baking" board.
```

Full setup guide with examples: [postonce.to/mcp/pinterest](https://postonce.to/mcp/pinterest?utm_source=github&utm_campaign=pinterest-mcp)

## What hosted PostOnce handles for you

| | |
| --- | --- |
| Approved platform apps | No developer app or platform review on your side. Connect your accounts and post. |
| Official APIs | Every post goes through each platform's official API. No scraping, no browser automation. |
| Retries | Temporary platform errors retry on their own, without posting twice. |
| Status per platform | Each post shows its status and live link on every platform. |

## What you can do

| Ask your agent to | How it works |
| --- | --- |
| Publish an image pin now | `create_upload_url`, upload, then `create_post` with `media` |
| Schedule a pin for later | `create_post` with `publish_at` |
| Post a carousel (up to 5 images) or a video pin (4 seconds to 5 minutes) | Pass the images in order, or one video, as `media` |
| Set the pin title, description and destination link | `title` and `link` in `platform_options`; the post text becomes the description (up to 500 characters) |
| Pick the board | `boardId` in `platform_options`. Without it, the pin goes to the account's default board, or a board named "PostOnce" that's created for you |
| Save a draft to finish later | `create_draft` |
| Check whether a pin went out, and get its URL | `get_post` |
| Change or cancel a scheduled pin | `update_post`, `cancel_post` |
| Post the same thing to Pinterest and other platforms | Add more targets to `create_post` (Instagram, TikTok, YouTube, LinkedIn, X, Threads, Facebook, Bluesky) |

Every pin needs an image or a video; text-only pins aren't possible. Not supported: alt text, Idea Pins, board sections, creating or renaming boards, analytics, comments, and editing or deleting pins that are already live. This server publishes; it doesn't browse Pinterest for you.

## What the server's tools can do

This plugin is made by [PostOnce](https://postonce.to?utm_source=github&utm_campaign=pinterest-mcp), not by Pinterest. The PostOnce MCP server it connects to (`https://postonce.to/mcp`) has tools that publish, change and delete things in your name. Your agent uses them only when you ask:

- **Publish and schedule:** `create_post` publishes a post now, or at a time you set, on the social accounts you choose. On networks that allow it, it can also publish follow-up comments or thread parts under that post; Pinterest doesn't. `publish_post` publishes an already scheduled post right away.
- **Change or cancel:** `update_post` changes a scheduled post before it goes out. `cancel_post` cancels a scheduled post, and any follow-up comments that haven't gone out yet.
- **Save drafts and upload media:** `create_draft` saves a draft without publishing it, and `update_draft` edits, archives or restores it. `create_upload_url` creates a link for uploading a photo or video; uploaded files get a public URL so the platforms can fetch them.
- **Automate:** `create_workflow` sets up automatic crossposting, so new posts on one account are published to the others without asking each time. `update_workflow` changes, pauses or restarts it. `delete_workflow` deletes it, along with any posts it had queued.
- **Change access:** `connect_account` gives you a link to connect a social account, which you approve in your own browser. `delete_account` disconnects a social account from PostOnce and clears its saved sign-in. Posts already published stay on the platform.

The other tools only read: accounts, brands, posts, drafts, media, workflows and analytics. The server can't send direct messages, make payments, or edit or delete posts that are already live on a platform.

## Setup (about a minute)

You need a [PostOnce account](https://postonce.to?utm_source=github&utm_campaign=pinterest-mcp) (free for 7 days, no card) with your Pinterest account connected.

**Claude (claude.ai and desktop) and ChatGPT:** add a custom connector with the URL below and sign in with PostOnce. No API key.

```
https://postonce.to/mcp
```

Step-by-step: [Claude](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=pinterest-mcp) · [ChatGPT](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=pinterest-mcp)

**Claude Code:** install the plugin. It adds the MCP connection and the skills together, and the first time it connects your browser opens to sign in with PostOnce. No API key.

**Cursor:** install the plugin, then click **Connect** next to `postonce` in Cursor's MCP settings and sign in with PostOnce. No API key.

**Codex:** install the plugin, then run `codex mcp login postonce` and sign in with PostOnce in the browser. No API key.

```bash
# Claude Code
claude plugin marketplace add postoncehq/plugins
claude plugin install pinterest-mcp@postoncehq
```

Step-by-step: [Claude Code](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=pinterest-mcp) · [Codex](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=pinterest-mcp) · [Cursor](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=pinterest-mcp)

**Any other MCP client:** point it at `https://postonce.to/mcp` (Streamable HTTP) and sign in with PostOnce when it asks. Clients without OAuth can send the header `Authorization: Bearer <your PostOnce API key>` instead (API keys are in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=pinterest-mcp) and need a paid plan).

## Skills included

| Skill | What it does |
| --- | --- |
| [`pinterest-pin-description-generator`](skills/pinterest-pin-description-generator/SKILL.md) | Writes keyword-led pin titles (up to 100 characters) and descriptions (up to 500) that match what people search on Pinterest. |
| [`pinterest-seo-keywords`](skills/pinterest-seo-keywords/SKILL.md) | Builds a keyword set for your niche and maps it to boards, titles and descriptions. |
| [`pinterest-board-ideas`](skills/pinterest-board-ideas/SKILL.md) | Suggests searchable board names and descriptions for your niche. You create the boards in Pinterest. |
| [`pinterest-pin-maker`](skills/pinterest-pin-maker/SKILL.md) | Designs 1000×1500 (2:3) pin images with a readable text overlay, rendered from HTML to PNG. |
| [`pinterest-blog-to-pins`](skills/pinterest-blog-to-pins/SKILL.md) | Turns one blog post URL into 5–10 fresh pins with different images and titles, scheduled over several weeks and linked to the post. |
| [`pinterest-content-calendar`](skills/pinterest-content-calendar/SKILL.md) | Plans 1–4 weeks of pins from your goals or a source, drafts each one and schedules them on approval. |
| [`postonce`](skills/postonce/SKILL.md) | Publishing workflow: pick the right account, upload media, schedule, and confirm the pin actually went live. |

## FAQ

**Does Pinterest have an official MCP server?**
This server uses Pinterest's official API through PostOnce. Your agent publishes through the permissions you grant when you connect, not through a browser or a scraped endpoint.

**Can Claude post to Pinterest?**
Yes, once it's connected to an MCP server that can publish, like this one. Claude writes the pin, uploads the image and calls `create_post`.

**Is it safe for my Pinterest account?**
Yes. Pins go through Pinterest's official API with the permissions you grant when you connect. There's no scraping and no browser session, and you can revoke access any time.

**Can it choose the Pinterest board?**
Yes. Pass the board's ID as `boardId`. If you don't, the pin goes to the account's default board, and if there isn't one, PostOnce creates a board named "PostOnce". The server can't create or rename boards for you, and it doesn't list your boards, so keep your board IDs handy or move pins in Pinterest afterward.

**Can it add a link to my pins?**
Yes. Set `link` in `platform_options` to any http or https URL. The link is optional.

**Do I need a Pinterest developer app or API approval?**
No. PostOnce holds the Pinterest API access; you just connect your account.

**Is it free?**
The skills and this repo are free and MIT-licensed. Publishing runs through a PostOnce account, which you can try free for 7 days without entering a card. After that, see [pricing](https://postonce.to/pricing?utm_source=github&utm_campaign=pinterest-mcp).

## Data and privacy

- The posts, captions and media you ask your agent to publish are sent to PostOnce and on to the platforms you choose. Nothing is published unless you ask for it, or you set up a workflow that crossposts automatically.
- Media files you upload go straight to PostOnce's file storage through a short-lived signed upload link, then publish from there. Uploaded media is publicly reachable so the platforms can fetch it.
- PostOnce stores your posts, media and connected account names so it can schedule them and show your publishing history. You can disconnect accounts and revoke access at any time in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=pinterest-mcp).
- The skills themselves run in your agent and send nothing anywhere else.

Full details: [privacy policy](https://postonce.to/privacy-policy?utm_source=github&utm_campaign=pinterest-mcp) · [terms](https://postonce.to/tos?utm_source=github&utm_campaign=pinterest-mcp).

## Other platforms

The same connection posts everywhere PostOnce supports. Platform repos with their own skills:
[LinkedIn MCP](https://github.com/postoncehq/linkedin-mcp) · [Instagram MCP](https://github.com/postoncehq/instagram-mcp) · [TikTok MCP](https://github.com/postoncehq/tiktok-mcp) · [YouTube MCP](https://github.com/postoncehq/youtube-mcp) · [Facebook MCP](https://github.com/postoncehq/facebook-mcp) · [X (Twitter) MCP](https://github.com/postoncehq/x-mcp) · [Threads MCP](https://github.com/postoncehq/threads-mcp) · [Bluesky MCP](https://github.com/postoncehq/bluesky-mcp)

## License

MIT. See [LICENSE](LICENSE).
