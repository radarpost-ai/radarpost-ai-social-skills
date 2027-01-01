---
name: ig-weekly-plan
description: >-
  Plan a week of Instagram feed posts and Stories: what to post, which format, and a
  realistic cadence, based on the user's own past results when history is supplied and
  on category defaults when it is not. Includes small-audience warnings. Use when the
  user says "plan my week", "what should I post", or "content calendar" for Instagram.
---

# Instagram Weekly Plan

Adapted from `ig-plan` in Jakeschincariol/instagram-agent-skill (MIT, Copyright (c)
2026 Jake Schincariol). License text in [licenses/](../../licenses/).

## Choose one template

**Draft from one template. Never combine a hook with a template**, and never combine two templates.

Assign exactly one template from [Instagram Post Templates](../../post-templates-and-hooks/instagram-post-templates/SKILL.md) to each planned post or Story, and name it. Different planned posts may use different templates.

Use the chosen template and its example for both the opening and the rest of the post. Name the template in the response. If this general skill guidance differs from the chosen template's structure, follow the chosen template. If a template is marked Example needed, work from its structure and do not invent an example that claims to be a real post.

If the template file is missing (for example, when only this skill is installed), look for the instagram-post-templates folder next to this skill's folder, or ask the user to provide that file.

## Before you start

- Deliver the finished result in the same reply whenever the user has given you the main
  input. Ask one question only if that essential input is missing; otherwise use the
  fallbacks below.
- Use only the facts the user supplies about their business. You may suggest general
  tips, but do not present them as the user's practices, results, or customer experiences.
  Use a `{{placeholder}}` for an essential missing fact, or rewrite around it.
- Take a history the user shares as their own unless the data shows different accounts.
  If it does, analyse each account separately.
- Use the same engagement metric for every post. Add an optional metric only if every
  compared post has it. If a needed count is missing, exclude that post from the
  calculation and say so. If the median is zero, report raw counts instead of ratios.
- If no pattern reaches the repeatable-winner threshold, say so. Then point out any
  format or topic that is consistently above the account's median, labelled as a steady
  strength rather than a repeatable winner.
- Cadence = number of posts / number of weeks from the first to the last date, counting
  both days. Compare busy and quiet periods only if there is enough variation.
- If the history contains only first lines, use them for openings and topics; do not judge
  full-post length, endings, or voice from them alone.
- In this pack, the first four categories are B2B SaaS, AI/indie founders, consumer apps
  and e-commerce/DTC. The five new categories are agencies and B2B consultants, local and
  home services, creators and coaches, real estate and short-term rentals, and fitness and
  wellness. When you show research to the user, describe it in plain words rather than
  repeating bracketed labels.
- Keep the response concise and tailored to the user's details. State the basis
  (history-based or editorial) once at the top and wherever the basis changes.

## Format mix

- In the first four categories, median engagement ratios were close: Reels 0.98x (2,471 posts, 120 accounts), carousels 1.03x (1,667 posts, 120 accounts), single images 1.00x (543 posts, 96 accounts). Reels reached 2x somewhat more often (25.7% vs 21.6% for
  carousels and 23.4% for single images). [evidence: first four categories, within-account]
- In the five new categories, carousels scored 1.07x (913 posts), Reels 1.00x (1,908 posts)
  and single images 0.85x (466 posts). Reels reached 5x more often: 10.1% vs 5.6% for
  carousels and 5.8% for single images. [evidence: 76 Instagram accounts]
- Choose the format mix from the user's own history, keeping Reels in the mix for breakout
  chances. [heuristic] These data do not measure non-follower reach.
- The weekly plan covers feed posts and Stories.

## Inputs

- What the user sells and to whom; 3 or 4 themes.
- What happened recently that could become posts.
- Optional: past posts with likes, comments, views; follower count; current posts per
  week; business category.
- Optional: `voice.md`, a log of recent posts.

## Step 1. Set the cadence

- Start from what the user says they currently post per week. If their history shows a
  different pace, mention both in one line and use the pace they say they want now.
- Keep within any time limits the user gives.
- Default target: 3 to 5 feed posts a week, plus Stories on most days. [heuristic]
- Median Instagram cadence: DTC 5.25 posts/week (45 accounts), consumer apps 4.01 (38 accounts), B2B SaaS 2.16 (33 accounts), AI/indie founders 1.27 (8 accounts). [evidence: first four categories, descriptive]
- Do not jump from 1 to 7 posts a week; increase by 1 or 2 per week if the user can keep
  it up. [heuristic]
- Under 1 feed post a week gives too little to learn from. [heuristic]

## Step 2. Choose the format mix

With history (8+ posts):
- Compute ratio = engagement / user's median engagement for each post.
- For each format with 3+ posts: median ratio and count of 2x+ posts.
- Give more slots to formats that repeat at 2x+. If none do, give more slots to the format
  with the highest median ratio (among formats with 3+ posts). Keep 1 Reel a week as a test
  when the plan has 3 or more posts, unless the user's Reels clearly underperform.
  [heuristic]

Without history:
- Mix Reels and carousels roughly evenly, plus single images if the brand is visual.
  [heuristic; formats were close in the first four categories. For local and home services, favour Reels and carousels over single images; see ../../references/category-notes.md]
- Optionally add 1 comment-to-DM Reel if the user has a resource worth sending. [evidence: mixed, see ig-reel]

## Step 3. Fill the slots

For each feed slot give: day, format, theme, a specific angle from something real, and
the name of one template from the Instagram library. Rotate themes; avoid the same format three times in a row. [heuristic]

Plan Stories for each day in 1 line each: a visual plus a question, poll, behind-the-scenes
moment or a reshare. Don't invent events, customers or results to fill days; suggest a
story type and let the user fill in what happened (see ig-stories).

## Step 4. Engagement block

Suggest 15 to 20 minutes a day commenting on relevant accounts: larger accounts in the
niche, peers, and potential customers. Comments should add something specific.
[heuristic] This matters most for small accounts.

## Step 5. Small-audience warning

If followers are under about 5,000 or typical engagement is low, add:

- Expect uneven results for the first weeks. Judge formats after 8 to 10 posts, against
  the account's own median.
- A single big post is not a strategy; the accounts that grow post consistently and
  engage with others. [heuristic]
- Do not copy the posting volume of very large accounts.

## Category notes

Read `../../references/category-notes.md` and apply the matching note.

## Output

```
WEEK OF [date]
Cadence: [n] feed posts (currently [n]/week) + Stories
Basis: history ([n] posts) | category default | general default

MON  [format]  [theme]  [angle]  | Stories: ...
TUE  ...
...

ENGAGEMENT: [daily block]
SMALL-AUDIENCE NOTE: ...
CATEGORY NOTE: ...
HOW TO JUDGE NEXT WEEK: compare each post with your median; note formats at 2x+.
```

This skill writes a plan. It does not schedule or post anything.

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), skip the category note and rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
