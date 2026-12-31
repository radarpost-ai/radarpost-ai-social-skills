# RadarPost AI Social Skills

The RadarPost Starter Pack.

14 free skills that help Claude, ChatGPT and other AI assistants write, plan and review
social media posts for LinkedIn, Instagram and X. Each skill compares posts with **your
own** usual results, so the advice fits your account rather than generic best practices.

## Quick start

**Any assistant (ChatGPT, Claude chat, Gemini, Grok and others)**

1. Open the `SKILL.md` file for the skill you want.
2. Copy all of it and paste it into your chat, or into your assistant's custom
   instructions or project instructions.
3. Send your request, for example: *"Write a LinkedIn post about what we learned from 20
   customer interviews."* Add your past posts with their engagement counts if you have
   them.

**Claude (Claude Code) and other tools that load skill folders**

Copy the skill folders from `skills/` into your skills directory (for Claude Code,
`.claude/skills/` in your project or `~/.claude/skills/`). Then ask for what you need in
plain words.

**Cursor**

Copy the skill folders from `skills/` into `.cursor/skills/` in your project (or `~/.cursor/skills/` for every project). Ask Cursor for what you need in Agent chat, or type `/` and choose the skill name.

No account, login or paid scraping tool is needed. The skills work from what you paste:
posts, a CSV, an analytics export or screenshots.

## Skills

### LinkedIn

| Skill | What it does |
|---|---|
| [linkedin-post-writer](skills/linkedin-post-writer/SKILL.md) | Drafts a LinkedIn post in your voice, using the formats that repeat in your top posts |
| [linkedin-hooks](skills/linkedin-hooks/SKILL.md) | Writes 6 opening lines of different types and ranks them |
| [linkedin-post-scorer](skills/linkedin-post-scorer/SKILL.md) | Scores a LinkedIn draft against your own past posts, or gives an editorial review if you have no history |
| [linkedin-history-review](skills/linkedin-history-review/SKILL.md) | Finds your repeatable winners, weak formats and cadence from your post history |

### Instagram

| Skill | What it does |
|---|---|
| [ig-reel](skills/ig-reel/SKILL.md) | Writes a Reel script: hooks, spoken script, on-screen text, caption, optional comment-to-DM version |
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
| [x-hooks](skills/x-hooks/SKILL.md) | Writes 8 opening lines for X and ranks them |
| [x-history-review](skills/x-history-review/SKILL.md) | Reviews your past X posts against your own median |

## How the skills judge posts

- Every comparison divides a post's engagement by **your own median**, so results don't
  depend on account size.
- A **repeatable winner** is a format, hook or topic that reached 2x your median in at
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

Download page: [radarpost.ai/starter-pack](https://radarpost.ai/starter-pack/)

This pack is made by [RadarPost](https://radarpost.ai). RadarPost tracks trends and
top-performing content and distills them into formats you can use.

## Credits and license

The LinkedIn and Instagram skills are adapted from two MIT-licensed open-source projects
by Charlie Hills and Jake Schincariol. See [CREDITS.md](CREDITS.md) and
[licenses/](licenses/) for the required notices. This pack is released under the
[MIT License](LICENSE).
