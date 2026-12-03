# PostClock

Schedule posts to Instagram, TikTok, YouTube, Facebook, Threads, LinkedIn, Bluesky, Mastodon and Pinterest from
Claude, and check how they did. PostClock publishes short video, images and text to every account you connect, with
a caption written for each network, at the time you choose.

## What it adds

- **The PostClock MCP server** (`https://postclock.social/api/mcp`): your connected accounts, media uploads, posts,
  the comments inbox, and views, likes and comments per post. You sign in to PostClock once; nothing else to set up.
- **`/postclock:post`**: writes the captions, uploads a local video or image, and schedules the post. It stays a draft
  until you say to publish it, and for TikTok it asks for the privacy level and TikTok's music agreement first.
- **`/postclock:check`**: one short report on failed posts, comments waiting for an answer, and results. It never
  replies or sends a post again without your yes.

## Setup

1. Install the plugin.
2. Run `/mcp`, choose `postclock`, and sign in with your PostClock account. New to PostClock? Every account starts
   with a free 14-day trial at https://postclock.social.

## Support

Docs: https://postclock.social/mcp.md · Email: support@postclock.social
