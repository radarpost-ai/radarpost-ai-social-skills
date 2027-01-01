---
name: x-history-review
description: >-
  Review an account's own X post history (pasted posts, CSV, or an X analytics export)
  to find repeatable winners, weak formats, cadence, and what to try next. Use when the
  user says "analyse my X", "what's working on my Twitter", "review my past tweets", or
  shares past X posts with engagement counts.
---

# X History Review

Written for the RadarPost Starter Pack, following the within-account method of the
LinkedIn History Review skill in this pack (see [Credits](../../CREDITS.md)).

## Choose one template

**Draft from one template. Never combine a hook with a template**, and never combine two templates.

If you draft or rewrite a post, use one template from [X Post Templates](../../post-templates-and-hooks/x-post-templates/SKILL.md) for that whole draft and name it. Reviewing existing posts does not require changing them into templates.

Use the chosen template and its example for both the opening and the rest of the post. Name the template in the response. If this general skill guidance differs from the chosen template's structure, follow the chosen template. If a template is marked Example needed, work from its structure and do not invent an example that claims to be a real post.

If the template file is missing (for example, when only this skill is installed), look for the x-post-templates folder next to this skill's folder, or ask the user to provide that file.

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

Any of: pasted posts with counts, CSV or spreadsheet, X analytics export (post-level
impressions, likes, replies, reposts), screenshots with visible counts. Optional:
follower count, business category, personal vs brand account.

## Step 1. Check the data

- Record date range and post count. Prefer the last 6 to 9 months.
- Exclude replies and reposts of other accounts; replies are conversations, and repost
  counts belong to the original author. Keep quote posts, tagged as quote posts.
- Modes: 20+ posts = full; 8 to 19 = light, low confidence; under 8 = describe only.

## Step 2. Normalise

- engagement = likes + replies + reposts + quotes (bookmarks if supplied). Say which
  counts were used.
- ratio = engagement / median engagement of this account.
- If impressions exist, also compute engagement rate = engagements / impressions, and
  ratio against the account's median engagement rate.
- Format: short text (280 characters or fewer), long post (over 280), video, photo,
  multi-photo, quote post, link post, thread starter, Article.
- Opening style of the first line; topic; launch or announcement; links; hashtags; length.

## Step 3. Analyse

1. **Repeatable winners**: formats, opening styles or topics with 3+ posts at 2x+ the median.
2. **Spikes**: single posts at 5x+ that did not repeat. Say what was different, but do
   not build a plan on one spike.
3. **Format table**: for each format with 3+ posts, median ratio, count, and number of
   2x+ posts. Mention formats with fewer posts separately.
4. **Links and quote posts**: compare link posts and quote posts with the account's
   other posts.
5. **Cadence**: posts per week over the dates the history covers, and whether weeks with
   more posts had higher median ratios. Report it as an observation, not a cause.
6. **Trend**: median engagement by month, if dates exist.
7. If impressions exist: posts with high impressions but low engagement, and the reverse.

## Step 4. Compare with research defaults (only to fill gaps)

Use these only where the account has too little history, and label them as defaults:

- First four categories: video 1.09x (1,185 posts, 126 accounts), short text 1.08x (811 posts, 104 accounts), long posts 1.06x (100 posts, 35 accounts), multi-photo 1.00x (353 posts, 83 accounts), photo 0.97x (837 posts, 122 accounts), quote posts 0.83x (886 posts, 105 accounts), link posts 0.79x (100 posts, 28 accounts). [evidence]
- AI and indie founders: short text 1.27x (336 posts, 44 accounts); quote posts 0.82x (571 posts, 45 accounts) even though they are their most common format. [evidence]
- Five new categories: long posts 1.17x (51 posts, 16 accounts), quote posts 0.83x.
  [evidence]
- B2B SaaS launch posts: 2.76x (55 posts, 22 accounts). [evidence]

## Step 5. Small-audience check

- Under about 5,000 followers or median engagement under 20: results will be noisy and
  depend on consistency over weeks. [heuristic]
- Under 1 post a week: too little signal to judge formats. [heuristic]
- High volume with low median engagement: volume alone is not working; suggest posts
  with proof (screenshots, numbers, demos) and replies to relevant larger accounts.
  [heuristic]

## Step 6. Recommendations

Give 3 to 5 recommendations. Each names the evidence (counts and ratios), whether it is
history-based or a default, and a test: what to post, how many times, and what result
would count as a win (for example "3 short text posts with a screenshot, at least 2 at or
above your median").

## Output

```
X HISTORY REVIEW
[n] posts | [start] to [end] | median engagement [x] | [personal | brand]
Mode: full | light | describe only

FORMAT TABLE
format            n   median ratio   posts at 2x+
...

REPEATABLE WINNERS
...
SPIKES (did not repeat)
...
LINKS AND QUOTE POSTS
...
CADENCE
[posts/week], [observation]

SMALL-AUDIENCE NOTE
...

RECOMMENDATIONS
1. ... (evidence: ..., test: ...)
```

## Rules

- Compare within the account only.
- Never invent numbers. Missing counts are missing, not zero.
- Label history-based findings vs defaults.
- Work only from supplied data; do not claim any analytics integration.

---

by [RadarPost.ai](https://radarpost.ai)
