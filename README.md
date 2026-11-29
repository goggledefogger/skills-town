# skills-town

Public, audited Agent Skills you can install across tools. Every skill here passed a
sanitization + readiness audit before it was published — no personal data, no half-finished
work, works for someone who isn't me.

These are showcased at the [Skills Gallery](https://skills.roytown.net). Private,
in-progress skills live elsewhere and are not published here.

## How a skill here gets showcased (behind the scenes)

This repo is a **source**, not the website. The [Skills Gallery](https://github.com/goggledefogger/skills-gallery)
reads each skill's **live `SKILL.md`** straight from here at build time — it never stores a copy, so
the cards can't drift from the real skill.

```
push a skill to main
   │  .github/workflows/notify-gallery.yml fires a repository_dispatch at the gallery
   ▼
gallery rebuilds live: extract → sanitization firewall (fail-closed) → trust detection → visibility
   ▼
deploys to both frontends:
   • skills.roytown.net        (public — everyone)
   • skills-admin.roytown.net  (admin — login-gated, also shows in-progress skills)
```

Skills in **this** repo are the audited, public ones, so they're published to the public frontend.
In-progress skills live in a private source repo and only appear on the login-gated admin frontend
until they're promoted. The full pipeline is documented in the gallery's
[`docs/PUBLISHING.md`](https://github.com/goggledefogger/skills-gallery/blob/main/docs/PUBLISHING.md).

## Install

```bash
npx skills add goggledefogger/skills-town
```

Or add as a Claude Code plugin marketplace:

```
/plugin marketplace add goggledefogger/skills-town
```

## Skills

| Skill | What it does |
|---|---|
| [job-search-copilot](skills/job-search-copilot/) | A careful job-hunt helper — drafts in your voice, explains every application field, fills forms for your review (never submits on its own). |
| [firecrawl-search](skills/firecrawl-search/) | Make Firecrawl the web search for a chat. Walks you through setup (try it with no account, or a free key), knows what the free credits cover, and says plainly when it falls back. |
| [conductor](skills/conductor/) | Run the chat as the planner on a strong model and hand the work to cheaper helpers: Haiku to search, Sonnet to build, Opus for hard parts and review. Turn it on for a long build. |
| [token-saver](skills/token-saver/) | Cut token spend with three reading rules and get a report card at the end: a grade, the tokens saved, and whether saving them cost you anything. Turn it on when a session gets expensive. |
| [browser-ai-bridge](skills/browser-ai-bridge/) | Walk through your app with an AI helper in a real browser it can read and act on while you talk. |
| [playwright-browser-bridge](skills/playwright-browser-bridge/) | The shared browser layer the two browser skills build on — careful by default. |
| [walkthrough-video](skills/walkthrough-video/) | Make a captioned how-to video of any web app from one script: it records the real screens and adds title cards and captions. Re-run it after the app changes for a fresh video. |
| [scrappy-video-understanding](skills/scrappy-video-understanding/) | Scrappy multi-pass video understanding: takes any video link or file, grabs keyframes and contact sheets, pulls audio/subtitles, and explains what happened. |
| [astrohuh](skills/astrohuh/) | Something in Astrolabe made you go huh? Point at it, and AstroHuh drafts a GitHub issue for Dan and Danny to read, with one approval to file. |
| [skill-forge](skills/skill-forge/) | Turn something you keep doing by hand into a skill with its own button. Skill Forge skims your open Astrolabe chats, offers about 3 ideas, and makes the one you pick. |
| [gamepad-support](skills/gamepad-support/) | Guide a developer through adding cross-platform USB and Bluetooth gamepad support to any app or game: control mapping UX, minimalist open-source libraries, hardware quirks, and verification. |

## The audit gate

A skill is only published here once it passes all of:

1. Firewall clean — no personal/family data, no private paths
2. No hardcoded personal config — vault names, machine paths, account IDs
3. Works for someone who isn't the author
4. Actually finished, not a work in progress
5. License clear (MIT)
