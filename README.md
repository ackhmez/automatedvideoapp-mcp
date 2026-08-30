# Automated Video App — MCP Server

A hosted, remote [Model Context Protocol](https://modelcontextprotocol.io) server that turns
a topic or a script into a **narrated, captioned video**, and then lets you edit that video
**scene by scene** without regenerating anything.

Listed in the official MCP registry as **`com.automatedvideoapp/mcp`**.

```
https://automatedvideoapp.com/mcp
```

- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (RFC 9728 / 8414 / 7591, PKCE S256). Sign in once; access is refreshed
  automatically.
- **Hosted** — nothing to install, no local process, no package to run.

> This repository is **documentation only**. The application source is not public. Everything
> here describes the hosted endpoint above and how to talk to it.

---

## Connecting

In Claude: **Settings → Connectors → Add custom connector**, paste
`https://automatedvideoapp.com/mcp`, and leave authentication on its default. You will be
sent to sign in once and approve.

Then set which tools Claude may use under **Tool permissions** on the connector — read-only
and write tools are grouped separately, so you can let it check status freely while still
approving each video it creates.

Full walkthrough: <https://automatedvideoapp.com/connect-claude.html>

---

## Tools

| Tool | What it does |
|---|---|
| `get_video_options` | Lists every choice — shape, picture source, quality, motion, voice, length — **with what each one costs**. Meant to be called before generating, so the person chooses knowingly. |
| `create_video` | Generates a video from a topic or a full script. |
| `get_video_status` | Polls a job: status, progress, and when finished the `output_url` plus a scene-by-scene breakdown. |
| `list_scenes` | Lists a finished video's scenes — index, narration, duration, source, and whether each is currently kept. |
| `remove_scenes` | Drops scenes by index and rebuilds. **Nothing is regenerated**, so it is fast, free and reversible. |
| `set_end_card` | Turns the end card on or off, or sets a custom title, and rebuilds. |
| `recut_video` | Rebuilds from an explicit list of scenes to keep, optionally changing the end card. |

### Why scene editing is free

Every scene is stored as its own clip at render time. Removing one is a re-stitch of clips
that already exist — seconds, no generation, no cost — and because removed scenes keep their
clips, a shorter cut can always be widened again.

---

## What a video can be

- **Shape** — 16:9 for YouTube, 9:16 for Shorts / TikTok / Reels, 1:1 for feed posts.
  Captions sit higher in vertical so platform UI does not cover them.
- **Pictures** — free stock footage, free stock images, or AI stills.
- **Motion on stills** — a slow Ken Burns pan, or `hold` for slide decks and explainers,
  where each image stays perfectly still for exactly its narration line.
- **Narration** — 14 languages, six English voices. Free.
- **Length** — a target rather than a cap; scene timing follows the measured narration.

## What it costs

Stock footage and stock images are **unlimited and free**. AI image generation runs on the
account owner's own connected [Pollinations](https://pollinations.ai) balance — so the person
holding the account controls the spend, and `get_video_options` states the cost of each
choice before anything is generated. There is no subscription.

---

## Registry manifest

[`server.json`](./server.json) is the manifest published to the official MCP registry.

## Links

- App: <https://automatedvideoapp.com>
- Connect to Claude: <https://automatedvideoapp.com/connect-claude.html>
- REST API docs: <https://automatedvideoapp.com/docs/api.html>
- How Pollinations is used: <https://automatedvideoapp.com/docs/pollinations.html>

## Licence

Documentation in this repository is released under [CC0 1.0](./LICENSE) — use it freely.
The hosted service itself is proprietary.
