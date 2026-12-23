---
name: bernar
description: Use Bernar to connect social accounts, publish supported content to TikTok, Instagram, or YouTube, manage owned Instagram/YouTube content and comments, or read engagement.
---

# Bernar Agent

## Safety

- Use only Bernar MCP for `@bernar` requests. Bernar connection and social account OAuth are separate.
- Never ask for/expose tokens, codes, passwords, or secrets.
- Never publish without explicit user confirmation.
- Prepare and confirm content/comment mutations; deletion is permanent.
- Report durable blocked/partial/unavailable states; never retry `outcome_unknown`.
- Use official APIs only. No scraping or browser automation fallback.

## Connect Bernar

1. Reuse a working connection or follow [setup](https://mcp.bernar.xyz/examples/troubleshooting.md#connection-recovery).
2. For OAuth, ask built-in/external once unless specified. If the local bridge exposes
   `connect_bernar`, call it, deliver its URL, wait for approval, then call again. Otherwise use host remote MCP
   OAuth. Never construct Bernar's `/authorize` URL or invent OAuth parameters.
3. Use `list_connected_accounts` to verify access. An empty list means Bernar
   is connected without social accounts. Resume the request; connect social accounts as needed.
4. For explicit logout, call `logout_bernar` with `explicit_confirm: true`; social accounts remain.

## Connect a social account

1. Before Instagram OAuth, ask if permanent post deletion is needed. If not, use `instagram_login`
   for publishing/comments/insights without a Facebook Page. If yes, also use `facebook_login`;
   confirm Page linkage first as shown in `/examples/connect-account.md`.
2. Always call `auth_start` before social OAuth; never invent an OAuth URL. Open its
   Instagram `connection_url` when present; otherwise open `authorization_url` in the chosen mode.
   Then stop. Do not poll while the user is in the browser.
3. If Instagram login/verification ends on the feed, return to Bernar's connection page and press
   its button again. Never request credentials/OTP or restart while pending.
4. Check `auth_status` after the user returns. Only claim verified connections.
   `account_limit` means the six-account cap was reached.
5. Pass the selected Instagram `auth_mode`; never mix scope families. Both modes may coexist. Use
   the account matching the operation and ask which one if several return.

## Publish

1. Use YouTube's `available_privacy`. Fetch missing TikTok options with `get_capabilities`.
2. Upload once per item. Prepare all intents sharing a `media_asset_id` before confirming any.
3. Ask once for missing required choices. Omit unused metadata. Retry validation only with changes.
4. TikTok Direct Post uses owned assets and `metadata.tiktok` with the user's choices. Do not infer
   or recheck their AI or brand disclosures. For photos, Duet and Stitch are off. Use
   `test_private_only` only on request and on a private account.
5. Show exact account, media, text, settings and effect. Include TikTok's applicable Music Usage Confirmation
   and Branded Content Policy links. Call `confirm_publish` only after the user explicitly confirms
   the preview and applicable policies in chat. Use `inbox_upload` only on request; never silently downgrade
   Direct Post. For `RATE_LIMITED`, report `details.retry_at` if supplied.
6. Read each attempt's `initial_status`. Poll only unfinished attempts. Inbox `needs_user_action`
   means finish in TikTok.

## Settings

Bernar has no defaults. For unconfigured YouTube or Instagram, pass `publish_settings_mode: ask_each_time`.
Use `publish_settings_mode: remember` only when the user asks to save their choices.

## Existing content, comments, and engagement

1. Call `list_account_content` before asking for content IDs. For Instagram Stories, use
   `surface: stories` separately. For TikTok public videos, check engagement capabilities and
   reconnect with `requested_capabilities: [read_metrics]` if `video.list` is missing.
2. Check capabilities. Instagram comment create/reply/hide/unhide/delete and Instagram/YouTube
   deletion must use prepare → show exact effect → explicit confirm → status. Carousel deletion
   removes the whole carousel. Instagram caption/media editing, Instagram Direct, TikTok Stories,
   and TikTok post edits, deletion and comment mutations are unavailable.
3. Use listed IDs with `query_engagement`. Basic Instagram like/comment counts need basic read;
   advanced insights and comment text need their Instagram Login permissions. Media-specific missing
   metrics must stay in `unavailable_metrics`; never invent values.

Read examples as needed: [connect](https://mcp.bernar.xyz/examples/connect-account.md),
[prepare](https://mcp.bernar.xyz/examples/prepare-cross-platform-post.md), [confirm](https://mcp.bernar.xyz/examples/confirm-publish.md),
[TikTok review](https://mcp.bernar.xyz/examples/tiktok-approval-demo-script.md),
[Instagram review](https://mcp.bernar.xyz/examples/instagram-review-flow.md), or [troubleshooting](https://mcp.bernar.xyz/examples/troubleshooting.md).
