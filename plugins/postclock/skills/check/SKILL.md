---
name: check
description: Check how PostClock posts did and what needs attention - views, likes and comments per network, failed posts, and new comments to answer. Use when the user asks how their posts performed, what failed, or what people said.
---

# Check posts with PostClock

PostClock's MCP tools (server `postclock`) do the work. If they are not connected, tell the user to run `/mcp`, pick
`postclock` and sign in to PostClock, then try again.

## What to read

- **Results:** `get_metrics` for the window the user asked about (default: the last 7 days). Sum by network and
  name the top three posts by views. Say plainly when a network reports no numbers.
- **Problems:** `list_failed_deliveries`. For each, say the network, the post and why it failed in plain words.
  Offer `retry_delivery`; it sends again only with the user's yes (`userConfirmed: true`).
- **Comments:** `list_inbox` for new comments. Group them by post. Draft replies when the user asks, show them, and
  send with `reply_to_comment` only after the user approves each one.

## Report

Lead with what needs the user: failures, then unanswered comments, then results. Keep numbers exact and the words
short. Never reply to a comment or retry a post on your own.
