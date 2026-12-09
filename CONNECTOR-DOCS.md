# AI Tech Update Connector — API & MCP Documentation

Connects to the AI Tech Update YouTube channel (@AITechUpdateHQ, channel ID UCB4weQZ8aSbdLg4b2MUA0Wg) through the official YouTube Data API v3 and YouTube Analytics API. No scraping or unofficial endpoints. Server version 2.0.0.

## Endpoints

- MCP (Streamable HTTP, JSON-RPC 2.0 over POST): https://ai-tech-update-connector.onrender.com/mcp
- Raw REST API base: https://ai-tech-update-connector.onrender.com/api/v1
- OpenAPI 3.1 spec: see openapi.yaml (17 paths / 21 operations)
- Health: GET /health on the connector base returns 200 when live.

## Authentication

- All calls require a caller Bearer token (Authorization: Bearer <token>).
- Reads of public channel data need no end-user account, key, or payment; the YouTube API key is held server-side and never returned.
- Comment, caption, analytics, and all write tools additionally require the channel owner's OAuth approval (Google OAuth, scopes youtube.upload, youtube.force-ssl, yt-analytics.readonly, Brand Account "What's New in Tech"). Writes can only ever act on the channel owner's own channel — no other user can write to any channel through this connector.
- New uploads and playlists default to private.

## Tools (21)

### Reads (7)
- get_channel_info (1 unit) — channel title, stats, video count
- list_channel_videos (100 units) — recent uploads
- get_video_details (1 unit) — title, description, views, duration
- list_playlists (1 unit)
- search_channel (100 units) — search this channel's videos
- list_comments (1 unit, OAuth) — comments on a video
- list_captions (50 units, OAuth) — caption tracks on a video

### Analytics reads (2, OAuth)
- get_channel_analytics — channel-level views, watch time, subscribers
- get_video_analytics — per-video performance

### Writes (12, all OAuth-gated)
- update_video (50 units)
- set_video_chapters (50 units)
- upload_thumbnail (50 units)
- upload_caption (400 units, uploadType=multipart)
- create_playlist (50 units)
- update_playlist (50 units)
- delete_playlist (50 units, irreversible)
- add_to_playlist (50 units)
- remove_from_playlist (50 units)
- delete_caption (50 units, irreversible)
- reply_to_comment (50 units)
- initiate_video_upload (1600 units, resumable; bytes go directly to Google)

The REST API exposes the same operations under /api/v1 (for example GET /api/v1/channel, GET /api/v1/videos, GET /api/v1/playlists, POST /api/v1/search) with identical validation, OAuth gating, and quota costs.

## Quota and limits

YouTube Data API v3 quota: 10,000 units/day. Unit costs per tool are listed above.

## Support

Developer: Andrew MacKenzie (individual creator). Support email: AITechUpdateHQ@gmail.com. Product website: https://muse.ai/s/ai-tech-update-website-xat60fxy3bxcxa2/tSvHQPiLftk7lSh9waJEB0oX3MK5bCvCZM7DzvWhwLY
