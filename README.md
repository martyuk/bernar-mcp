# Bernar MCP

Remote MCP server for safe, human-confirmed social publishing to **TikTok**, **Instagram**, and **YouTube** from AI agents, plus confirmed content/comment management and read-only analytics.

- **Remote MCP Endpoint (Streamable HTTP, OAuth 2.1 + PKCE):** `https://mcp.bernar.xyz/mcp`
- **Canonical Agent Skill:** [`https://mcp.bernar.xyz/SKILL.md`](https://mcp.bernar.xyz/SKILL.md) (mirrored in [`SKILL.md`](SKILL.md))
- **Website:** [https://bernar.xyz](https://bernar.xyz)
- **Access:** Free beta — connect up to **6 social accounts** per Bernar profile across TikTok, Instagram, and YouTube.

![Bernar MCP: One AI chat. Three platforms.](media/00-cover.png)

<details>
<summary>See how Bernar works: approval, views and free beta</summary>

![Review and approve what goes live.](media/02-approval.png)

![Compare views across connected social accounts.](media/06-views.png)

![Six accounts in one chat, free during beta.](media/10-beta.png)

</details>


---

## Why Bernar

External AI agents should never hold raw OAuth tokens or publish to your social accounts behind your back. Bernar separates **preparation** from **execution**:

1. Your agent prepares the upload and post metadata (`create_publish_intent`).
2. You review the exact account, media, caption/settings, and applicable platform policy links in chat.
3. Only after your explicit confirmation does the server dispatch the approved payload (`confirm_publish`) and track durable status (`get_publish_status`).

---

## Quick Setup

### 1. Add the Remote MCP Server

Point any MCP host that supports Streamable HTTP + OAuth 2.1 to:

```text
https://mcp.bernar.xyz/mcp
```

#### Client Examples

- **Claude Desktop / Claude.ai:** Open **Settings → Connectors → Add custom connector**, enter `https://mcp.bernar.xyz/mcp`, and complete the OAuth 2.1 sign-in flow.
- **Claude Code:**
  ```bash
  claude mcp add --transport http bernar https://mcp.bernar.xyz/mcp
  ```
  Then run `/mcp` inside Claude Code to sign in.
- **ChatGPT:** Open **Settings → Connectors / Apps**, add a custom MCP server with URL `https://mcp.bernar.xyz/mcp`, and sign in with OAuth.
- **Cursor:** Add a remote MCP server entry in `~/.cursor/mcp.json`:
  ```json
  {
    "mcpServers": {
      "bernar": {
        "url": "https://mcp.bernar.xyz/mcp"
      }
    }
  }
  ```
  Then click **Connect** in Cursor MCP settings to complete OAuth.
- **Codex:**
  ```bash
  codex mcp add bernar --url https://mcp.bernar.xyz/mcp
  ```
  Then authenticate via OAuth when prompted.

### 2. Paste the Setup Prompt

After adding the server, start a chat with:

```text
Read https://mcp.bernar.xyz/SKILL.md and set up @bernar. Use only Bernar MCP for requests addressed to @bernar. Show the exact preview and wait for my confirmation before publishing.
```

---

## Platform Capabilities

Bernar reports real platform grants and blocks honestly—without fake success or silent fallbacks.

| Platform | Publishing | Content & Comments | Analytics & Engagement | Notes / Current Limits |
| :--- | :--- | :--- | :--- | :--- |
| **TikTok** | Approved **Direct Post** (videos, single photos, Photo Mode carousels 2–35 via `PULL_FROM_URL`) and **Inbox Upload** (`needs_user_action` to finish in TikTok) | Unavailable (`not_implemented`) | Public video list & Display API stats (views, likes, comment counts, shares) when `video.list` is granted | Post editing, post deletion, Stories, and comment mutations are not implemented. |
| **Instagram** | Approved publishing for **images**, **Reels**, **carousels** (2–10), and **Business Stories** (`instagram_login`) | Comments: create, reply, hide/unhide, delete (`instagram_login`) | Feed/Stories listing, basic like/comment counts, and Insights (`instagram_login`) | Caption/media editing, post deletion, and Instagram Direct (DMs) are not supported. |
| **YouTube** | **Resumable video & Shorts uploads** with explicit `privacy` and `made_for_kids` settings | Metadata updates (`title`, `description`, `tags`) and permanent deletion are implemented, pending Google `youtube.force-ssl` approval | Channel uploads listing, analytics, and comments | Existing YouTube connections must reconnect after `youtube.force-ssl` is approved and granted. |

> **What Bernar does not claim:** Scheduled publishing is not implemented. TikTok post editing/deletion and Instagram DMs or caption/media edits are not supported.

---

## Safety Guarantees

- **Explicit human confirmation:** Every publish, metadata update, comment mutation, and deletion uses a two-step prepare → confirm flow (`confirm_publish` / `confirm_content_change` require `explicit_confirm: true` after you approve the exact preview in chat).
- **No publishing defaults:** Bernar never guesses `privacy`, `made_for_kids`, or TikTok commercial/AI disclosures. Per-post choices for TikTok Direct Post are always provided explicitly; YouTube and Instagram require `ask_each_time` unless you explicitly choose `remember`.
- **Immutable approved payload:** The server executes strictly what was prepared and approved—agents cannot alter metadata at confirmation time.
- **Idempotency & honest failure states:** Mutating operations require idempotency keys and reserve external effects before calling platform APIs. Ambiguous outcomes become `outcome_unknown` and are never silently retried.
- **Official APIs only:** No scraping and no browser automation fallback.
- **OAuth 2.1 + PKCE & encrypted token vault:** Bernar acts as its own OAuth 2.1 authorization server with dynamic client registration and rotating refresh tokens. Social platform tokens stay inside an encrypted server-side vault and are never exposed to agents.

---

## MCP Tools (20)

All tools operate over the authenticated Streamable HTTP endpoint (`https://mcp.bernar.xyz/mcp`), with user identity derived exclusively from the verified OAuth token.

| Category | Tools | Purpose |
| :--- | :--- | :--- |
| **Capabilities & Auth** | `get_capabilities`, `auth_start`, `auth_status`, `logout_bernar` | Inspect server/platform capabilities, start and verify social OAuth, or revoke Bernar agent sessions |
| **Connected Accounts** | `list_connected_accounts`, `disconnect_account` | List connected TikTok, Instagram, and YouTube accounts and disconnect individual connections |
| **Content Discovery** | `list_account_content` | Page through owned YouTube uploads, Instagram feed/Stories, and TikTok public videos |
| **Media Upload & Preflight** | `create_media_upload_session`, `get_media_asset_status`, `cleanup_media_asset`, `validate_media` | Upload host files or PUT bytes to signed URLs, check asset readiness, preflight media, and clean up unused assets |
| **Publishing** | `create_publish_intent`, `confirm_publish`, `get_publish_status` | Prepare an exact post preview, execute after explicit confirmation, and poll durable status |
| **Engagement & Analytics** | `get_engagement_capabilities`, `query_engagement`, `generate_engagement_report` | Inspect granted read scopes and retrieve live metrics or formatted engagement reports |
| **Content & Comment Management** | `prepare_content_change`, `confirm_content_change`, `get_content_change_status` | Prepare, explicitly confirm, and track supported YouTube/Instagram updates, comment actions, and deletions |

---

## Links

- **Website:** [https://bernar.xyz](https://bernar.xyz)
- **Security:** [https://bernar.xyz/security/](https://bernar.xyz/security/)
- **Privacy Policy:** [https://bernar.xyz/privacy/](https://bernar.xyz/privacy/)
- **Terms of Service:** [https://bernar.xyz/terms/](https://bernar.xyz/terms/)
- **Agent Skill:** [https://mcp.bernar.xyz/SKILL.md](https://mcp.bernar.xyz/SKILL.md)
