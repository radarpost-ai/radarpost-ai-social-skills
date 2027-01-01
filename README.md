<p align="center">
  <a href="https://radarpost.ai"><img src="assets/radarpost-logo.svg" alt="RadarPost logo" width="64" height="64"></a>
</p>

<h1 align="center">RadarPost AI Social Skills</h1>

<p align="center">by <a href="https://radarpost.ai"><strong>RadarPost.ai</strong></a></p>

<p align="center"><strong>Write better social posts with your AI.</strong></p>

<p align="center">
  <a href="https://radarpost.ai/starter-pack/">Social Media Starter Pack</a> ·
  <a href="https://radarpost.ai/templates/">Post Templates</a> ·
  <a href="https://radarpost.ai/tools/">Free Tools</a>
</p>

This is the open-source [Social Media Starter Pack](https://radarpost.ai/starter-pack/). You get 14 writing and review skills, plus 111 standalone templates drawn from research across 23,565 real social posts. Works with Claude, ChatGPT, Grok, Gemini, Cursor and other AI agents.

## What's inside

- **[skills/](skills/)**: 14 skills for writing, planning and reviewing posts on LinkedIn, Instagram and X.
- **[post-templates-and-hooks/](post-templates-and-hooks/README.md)**: 111 standalone templates for 8 social networks, each with one example (or marked Example needed), why it works and public citations.
- **[references/](references/)**: research findings and notes for nine business categories.
- **[examples/](examples/)**: sample post histories you can use to try the review skills.

MCP config templates coming when the RadarPost MCP launches

## Quick start

1. Open [linkedin-post-writer](skills/linkedin-post-writer/SKILL.md) and [LinkedIn Post Templates](post-templates-and-hooks/linkedin-post-templates/SKILL.md). Copy both, or download them and attach them to your AI chat.
2. Tell your AI: *"Follow these instructions. Write a LinkedIn post about what we learned from 20 customer interviews."*
3. Add a few of your past posts and their engagement counts if you have them. The skills use your own results when you share them.

Each draft uses exactly one template from start to finish. Draft from one template; never combine a hook with a template. If you want alternative drafts, write each one as a separate draft from its own template.

No RadarPost account is needed. The skills work from what you paste: posts, a CSV, an analytics export or screenshots.

## Post Templates

<!-- library:start -->
111 templates for 8 social networks, plus 1 timing note. Browse [post-templates-and-hooks/](post-templates-and-hooks/README.md).

| Network | Templates | Browser tool |
|---|---:|---|
| [LinkedIn](post-templates-and-hooks/linkedin-post-templates/SKILL.md) | 19 | [Open generator](https://radarpost.ai/tools/linkedin-post-generator/) |
| [X](post-templates-and-hooks/x-post-templates/SKILL.md) | 30 | [Open generator](https://radarpost.ai/tools/tweet-generator/) |
| [Instagram](post-templates-and-hooks/instagram-post-templates/SKILL.md) | 22 | [Open generator](https://radarpost.ai/tools/instagram-caption-generator/) |
| [Threads](post-templates-and-hooks/threads-post-templates/SKILL.md) | 9 | [Open generator](https://radarpost.ai/tools/threads-post-generator/) |
| [TikTok](post-templates-and-hooks/tiktok-post-templates/SKILL.md) | 12 | [Open generator](https://radarpost.ai/tools/tiktok-caption-generator/) |
| [Facebook](post-templates-and-hooks/facebook-post-templates/SKILL.md) | 8 | [Open generator](https://radarpost.ai/tools/facebook-post-generator/) |
| [YouTube](post-templates-and-hooks/youtube-post-templates/SKILL.md) | 8 | [Open generator](https://radarpost.ai/tools/youtube-description-generator/) |
| [Bluesky](post-templates-and-hooks/bluesky-post-templates/SKILL.md) | 3 | [Open generator](https://radarpost.ai/tools/bluesky-post-generator/) |

Library version 2027.01.01-1. Last updated Jan 1, 2027.
<!-- library:end -->

## Writing and review skills

### LinkedIn

| Skill | What it does |
|---|---|
| [linkedin-post-writer](skills/linkedin-post-writer/SKILL.md) | Drafts a LinkedIn post in your voice, using the formats that repeat in your top posts |
| [linkedin-hooks](skills/linkedin-hooks/SKILL.md) | Writes and ranks up to 6 alternative LinkedIn posts, each drafted from one template |
| [linkedin-post-scorer](skills/linkedin-post-scorer/SKILL.md) | Scores a LinkedIn draft against your own past posts, or gives an editorial review if you have no history |
| [linkedin-history-review](skills/linkedin-history-review/SKILL.md) | Finds your repeatable winners, weak formats and cadence from your post history |

### Instagram

| Skill | What it does |
|---|---|
| [ig-reel](skills/ig-reel/SKILL.md) | Writes a Reel script from one template: spoken script, on-screen text, caption, optional comment-to-DM version |
| [ig-carousel](skills/ig-carousel/SKILL.md) | Writes carousel slides, recap, caption and alt text |
| [ig-stories](skills/ig-stories/SKILL.md) | Plans a day's Stories frame by frame, with stickers |
| [ig-weekly-plan](skills/ig-weekly-plan/SKILL.md) | Plans a week of feed posts and Stories at a cadence you can keep |
| [ig-audit](skills/ig-audit/SKILL.md) | Reviews your past Instagram posts against your own median |
| [ig-comment-to-dm](skills/ig-comment-to-dm/SKILL.md) | Designs a comment-keyword post and the DM that delivers your resource |

### X

| Skill | What it does |
|---|---|
| [x-post-writer](skills/x-post-writer/SKILL.md) | Writes short posts, long posts and threads in your voice |
| [x-launch-post](skills/x-launch-post/SKILL.md) | Writes a launch or announcement post, follow-ups and launch-day replies |
| [x-hooks](skills/x-hooks/SKILL.md) | Writes and ranks up to 8 alternative X posts, each drafted from one template |
| [x-history-review](skills/x-history-review/SKILL.md) | Reviews your past X posts against your own median |

## Install

For a one-off chat, paste or attach any `SKILL.md` file. To keep the skills, download the repository from GitHub with **Code → Download ZIP**, unzip it, and open a terminal in that folder. You can also clone the repository with Git.

The commands below are for macOS and Linux and run from the root of the downloaded repository. Copy only one skill folder if you don't want all of them.

When you install, paste or attach a writing skill, also include the template file for that network. Writing and review skills link to shared research in `references/`. They still work from their own contents if those files are missing. To keep the full context when opening the repository in an agent, leave the whole repository together.

### Claude

**Claude app**

1. Start a chat at [claude.ai](https://claude.ai) and attach the `SKILL.md` files you want.
2. Send your request and tell Claude to follow the attached instructions.

To install a skill for later chats, zip the skill folder and upload it as a custom skill in Claude's settings. If your account doesn't offer custom skills, attach the file to a chat or add it to a Claude Project.

**Claude Code (this project)**

```bash
mkdir -p .claude/skills
cp -R skills/* post-templates-and-hooks/*-post-templates .claude/skills/
```

For all projects, use `~/.claude/skills` instead. Start a new Claude Code session, then ask for a post or type `/` and choose a skill.

### ChatGPT

1. Start a chat at [ChatGPT](https://chatgpt.com) and attach the `SKILL.md` files you want, or paste their contents.
2. Send your request and tell ChatGPT to follow those instructions.
3. To reuse them, create a ChatGPT Project, upload the files to it and add this project instruction: *"Follow the attached social media skills when writing or reviewing posts."*

For Codex, copy the skill folders into `.agents/skills/`:

```bash
mkdir -p .agents/skills
cp -R skills/* post-templates-and-hooks/*-post-templates .agents/skills/
```

### Grok

1. Start a chat at [Grok](https://grok.com).
2. Attach the `SKILL.md` files you want. If attachments aren't available, copy the file contents and paste them into the message.
3. Send: *"Follow these instructions. Write three X posts about [your topic]."*
4. For a persistent setup, save the instructions in Grok's custom instructions or add the files to a Grok Project, if your account has one.

### Gemini

**Gemini app**

1. Start a chat at [Gemini](https://gemini.google.com) and attach the `SKILL.md` files you want, or paste their contents.
2. Send your request and tell Gemini to follow those instructions.
3. To reuse one, create a Gem (or a saved skill, depending on your account), paste the skill instructions into it and save.

**Gemini CLI**

```bash
mkdir -p .gemini/skills
cp -R skills/* post-templates-and-hooks/*-post-templates .gemini/skills/
```

For all projects, use `~/.gemini/skills` instead. Start Gemini CLI again and ask for a post. If you opened this repository directly, ask Gemini to read [AGENTS.md](AGENTS.md) first.

### Cursor

```bash
mkdir -p .cursor/skills
cp -R skills/* post-templates-and-hooks/*-post-templates .cursor/skills/
```

For all projects, use `~/.cursor/skills` instead. Ask Cursor in Agent chat for a post, or type `/` and choose the skill.

### Generic agents

1. If your agent loads skill folders, copy the folders you want from `skills/` and `post-templates-and-hooks/` into its skills directory. A common location is `.agents/skills/`.
2. If your agent reads local files, point it to this repository and ask it to start with [AGENTS.md](AGENTS.md).
3. Otherwise, paste the `SKILL.md` contents into the system prompt or the chat, followed by your request.

## Updating

Download a fresh copy of the repository or run `git pull`, then copy the skill folders again. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

The library is generated from RadarPost's public template data. To regenerate it with Node.js 20 or later, with no dependencies to install:

```bash
node scripts/generate-library.mjs path/to/post-generator-data.js
node scripts/generate-library.mjs --check
```

With no input file, the script uses the saved public copy in `scripts/library-data.json`. Each item's structure notes and citations are in `scripts/library-supplement.json`. To refresh those at the same time, pass `--research <file>` with the research JSON and `--details <file>` with a trusted module that exports the structure notes as `META`. New items can also include `structure`, `angle`, `when` and `citations` fields directly in the input data.

## How the skills judge posts

- Every comparison divides a post's engagement by **your own median**, so results don't
  depend on account size.
- A **repeatable winner** is a format, opening style or topic that reached 2x your median in at
  least 3 posts. One big post is a spike, not a pattern.
- Findings are labelled **history-based** (from your posts), **evidence** (from
  RadarPost's 2026 research, with sample sizes) or **heuristic** (practical judgement).
- The research is summarised in [references/evidence-2026.md](references/evidence-2026.md),
  with notes for nine business categories in
  [references/category-notes.md](references/category-notes.md). Your own history always
  comes first.
- The skills never invent numbers, customers or results. Where a number is missing they
  use a placeholder like `{{your number}}`.

## Examples

`examples/` has three sample post histories (made-up data) you can paste in to try the
review skills:

- [sample-linkedin-history-b2b-saas.csv](examples/sample-linkedin-history-b2b-saas.csv)
- [sample-instagram-history-consumer-app.csv](examples/sample-instagram-history-consumer-app.csv)
- [sample-x-history-indie-founder.csv](examples/sample-x-history-indie-founder.csv)

## About RadarPost

This pack is by [RadarPost.ai](https://radarpost.ai). RadarPost is the social media scheduler built for AI agents. It tracks post templates across social networks and feeds your results back to your AI. Free for up to 10 accounts.

- [Social Media Starter Pack](https://radarpost.ai/starter-pack/)
- [Post Templates](https://radarpost.ai/templates/)
- [Free Tools](https://radarpost.ai/tools/)

**[Start for Free (up to 10 accounts)](https://radarpost.ai/)**

## Follow Sujan Patel

RadarPost doesn't have its own social profiles yet. Follow Sujan for updates:

- [X: @sujanpatel](https://x.com/sujanpatel)
- [LinkedIn: Sujan Patel](https://www.linkedin.com/in/sujanpatel/)
- [Threads: @sujanfive](https://www.threads.com/@sujanfive)
- [Instagram: @sujanfive](https://www.instagram.com/sujanfive/)

## Credits and license

Released under the [MIT License](LICENSE). The LinkedIn and Instagram skills are adapted from two MIT-licensed open-source projects by Charlie Hills and Jake Schincariol. See [CREDITS.md](CREDITS.md) and [licenses/](licenses/) for their notices.
