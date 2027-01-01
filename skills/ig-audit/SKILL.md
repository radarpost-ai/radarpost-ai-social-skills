---
name: ig-audit
description: >-
  Review what an Instagram account has already posted, using posts and insights the
  user supplies. Ranks posts by how far each beat the account's own median, separates
  repeatable winners from one-off spikes, checks Reels, carousels, single images and
  comment-to-DM posts separately, and recommends what to do more of. Use when the user
  says "audit my Instagram", "what's working", or "why did this flop".
---

# Instagram Audit

Adapted from `ig-audit` in Jakeschincariol/instagram-agent-skill (MIT, Copyright (c)
2026 Jake Schincariol). License text in [licenses/](../../licenses/).

Ranks each post by how far it beat the account's own median, uses sends per reach when
available, separates opening-line problems from profile problems, and says when the sample is
too small. It also separates repeatable winners from one-off spikes and checks
comment-to-DM posts and cadence.

## Choose one template

**Draft from one template. Never combine a hook with a template**, and never combine two templates.

If you draft or rewrite a post, use one template from [Instagram Post Templates](../../post-templates-and-hooks/instagram-post-templates/SKILL.md) for that whole draft and name it. Reviewing existing posts does not require changing them into templates.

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

## Inputs

Any of:
- a list of past posts with format, date, likes, comments (caption text helps);
- insights per post: views, reach, saves, shares/sends, follows, non-follower share;
- screenshots of insights.

Optional: follower count, business category.

No scraping or login is needed. If the user only has the public grid, likes and comments
are enough for a first pass.

## Step 1. Check the data

- Add the confidence level to the top of the output.
- Record count and date range. Prefer the last 6 to 9 months.
- 30+ posts: full audit. 10 to 29: patterns labelled low confidence. Under 10: describe
  only.
- Note pinned posts; they may be older.

## Step 2. Compute

- engagement = likes + comments (+ saves + shares only if every post has them).
- outlier multiple = engagement / the account's median engagement. If views or reach
  exist, also compute views / median views.
- sends per reach = shares / reach, when available.
- Tag each post: format (Reel, carousel, single image), comment-to-DM (caption asks to
  comment a keyword to receive something), giveaway, topic.

## Step 3. Find patterns

- **Repeatable winners**: a format, topic or mechanic with 3+ posts at 2x+ the median.
- **Spikes**: single posts at 5x+ that did not repeat.
- **Format table**: per format, n, median multiple, count at 2x+, count at 5x+.
- **Comment-to-DM**: compare those posts with the account's other posts on median multiple and on comments. Keep giveaways separate. Say whether it repeats. In the five new categories, Instagram comment-to-DM posts scored 0.83x (280 posts, 33 accounts). [evidence: 33 accounts]
- **Cadence**: posts per week, and gaps.
- Top 5 and bottom 5 side by side: what differs (opening, format, topic, length). With fewer
  than 10 posts, rank the posts once instead of listing overlapping top and bottom groups.

Views and reach are not comparable across formats unless supplied for each post. Do not
claim Reels reach more non-followers from likes and comments alone.

If non-follower reach is high but follows are low, the profile may be the issue rather
than the openings. [heuristic]

## Step 4. Small-audience and cadence check

- Under about 5,000 followers: expect noisy results; judge over 8 to 10 posts.
- Under 1 post a week: too little signal; recommend a sustainable increase first.
- High volume with low median engagement: volume alone is not working; look at proof,
  openings, and engagement with other accounts.
All three are [heuristic].

## Step 5. Recommendations

3 to 5 items, each with evidence (counts, multiples), and a test for the next 2 to 4
weeks.

## Category notes

Read `../../references/category-notes.md`.

## Output

```
INSTAGRAM AUDIT  ·  [n] posts  ·  [start] to [end]  ·  median engagement [x]

TOP 5 BY MULTIPLE
  [x]x  [date]  [format]  [comment-to-DM?]  [engagement]  [first line]
BOTTOM 5
  ...

FORMAT TABLE
format        n   median multiple   2x+   5x+

REPEATABLE WINNERS
SPIKES
COMMENT-TO-DM CHECK
CADENCE
SMALL-AUDIENCE NOTE
RECOMMENDATIONS
CATEGORY NOTE
```

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), skip the category note and rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
