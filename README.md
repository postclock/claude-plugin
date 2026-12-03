# PostClock for Claude Code

Schedule posts to Instagram, TikTok, YouTube, Facebook, Threads, LinkedIn, Bluesky, Mastodon and Pinterest, and
check results and comments, without leaving Claude Code.

## Install

```
/plugin marketplace add postclock/claude-plugin
/plugin install postclock@postclock
```

Or from our own server: `/plugin marketplace add https://postclock.social/claude-plugin.git`.

Then run `/mcp`, choose `postclock` and sign in to PostClock.

## What you get

- The PostClock MCP server (`https://postclock.social/api/mcp`): accounts, uploads, posts, the inbox and results.
- `/postclock:post`: write, upload and schedule a post, one caption per network. Nothing goes out without your yes.
- `/postclock:check`: results, failed posts and new comments, in one short report.

Docs: https://postclock.social/mcp.md · Support: support@postclock.social
