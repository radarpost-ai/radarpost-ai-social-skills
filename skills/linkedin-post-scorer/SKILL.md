---
name: linkedin-post-scorer
description: >-
  Score a LinkedIn draft against the author's own past posts, using post history the
  user supplies (pasted posts, a CSV, or a LinkedIn analytics export). No paid scraper
  needed. Falls back to a clearly labelled editorial review when there is no history.
  Use when the user says "score my post", "review my post", "rate this draft", or pastes
  a LinkedIn post and asks for feedback.
---

# LinkedIn Post Scorer

Adapted from `post-scorer` in charlie947/social-media-skills (MIT, Copyright (c) 2026
Charlie Hills). License text in [licenses/](../../licenses/).

The core idea: judge a draft against **the author's own** best posts,
not against generic best practices. Everything is measured relative to the author's own
median, so the score does not depend on how big the account is.

## Choose one template

**Draft from one template. Never combine a hook with a template**, and never combine two templates.

If you draft or rewrite a post, use one template from [LinkedIn Post Templates](../../post-templates-and-hooks/linkedin-post-templates/SKILL.md) for that whole draft and name it. Reviewing existing posts does not require changing them into templates.

Use the chosen template and its example for both the opening and the rest of the post. Name the template in the response. If this general skill guidance differs from the chosen template's structure, follow the chosen template. If a template is marked Example needed, work from its structure and do not invent an example that claims to be a real post.

If the template file is missing (for example, when only this skill is installed), look for the linkedin-post-templates folder next to this skill's folder, or ask the user to provide that file.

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

1. **The draft.** If it is not in the message, ask for it.
2. **The author's post history**, any of:
   - posts pasted with their engagement counts;
   - a CSV or spreadsheet with one row per post (text or first line, date, format,
     reactions, comments, reposts);
   - a LinkedIn analytics export (the Posts sheet has impressions and engagement per post);
   - screenshots of the profile's activity feed with counts visible.
3. Optional: `voice.md` / `about-me.md`, follower count, and business category
   (B2B SaaS, AI/indie founder, consumer app, e-commerce/DTC, or other).

Do not fetch history with a paid scraping service. If the user offers one, accept the
export it produces, but never require it.

## Step 1. Decide which mode applies

| History available | Mode |
| --- | --- |
| 20 or more posts from the last 6-9 months | **Full**: compare with the author's top and bottom posts |
| 8 to 19 posts | **Light**: compare, but label every pattern "low confidence" |
| 1 to 7 posts | **Thin**: show the posts, do not claim patterns |
| None | **Editorial fallback** (Step 5) |

Check whether the history names more than one profile or page. Note the
date range. If the newest post is more than 60 days old, say the history may be stale.

Separate company pages from personal profiles when both are present; score against the
one that will publish the draft.

## Step 2. Normalise the history

For each past post compute:

- `engagement` = reactions + comments + reposts. If only impressions and an engagement
  rate exist, use engagements, and say which metric you used.
- `ratio` = engagement / the author's median engagement across the history.
- `format`: text-only, single-image, multi-image, PDF document, video, article/link card,
  poll. Keep PDF documents separate from multi-image posts; they behave differently and
  are easy to lump together.
- `opening style` of the first line: question, number/metric, how-to, story, contrarian,
  launch, statement.
- length in words, and whether the post has a call to action.

Exclude reposts of other people's posts; their counts belong to the original author.

## Step 3. Find the author's patterns

- **Top posts**: ratio >= 2.0. **Repeatable winner**: a format, opening style or topic that
  appears in top posts at least 3 times. A single 5x post is a spike, not a pattern.
- **Bottom posts**: ratio <= 0.5.
- For each format with 3+ posts, give its median ratio and count.
- Note cadence: posts per week over the history's date range.

Report counts next to every pattern (for example "single-image: median ratio 1.4, n=9").

## Step 4. Score the draft

Five criteria, 1 to 10 each. Mark each as **history-based** or **editorial**.

1. **Opening**: does the first line match an opening style or topic that repeats in the author's
   top posts? Is it specific? Questions are allowed; judge them by the author's history.
2. **Format fit**: is the planned format one that repeats among the author's winners? If
   the draft has no format yet, suggest the author's best repeatable format.
3. **Value**: does it teach, show proof, or tell a story the way the author's top posts do?
4. **Structure**: length and line breaks compared with the author's top posts.
5. **Voice**: match to `voice.md` or to the author's own posts. If neither exists, or only
   short excerpts are available, mark unavailable and score out of 40.

A score is an editorial judgement informed by history. It does not predict reach.

## Step 5. Editorial fallback (no history)

Say plainly: "No post history supplied, so this is an editorial review, not a comparison
with your results." Then review opening-line clarity, specificity, format, structure and call to
action. Offer the fallback baseline below as a starting point to test, and ask for 10+
past posts so the next review can be history-based.

Fallback baseline when there is no history [heuristic, supported directionally]:
- LinkedIn single-image posts led with a median ratio of 1.12x (1,194 posts, 98 accounts),
  ahead of multi-image 1.05x (322 posts, 80 accounts), video 1.04x (1,457 posts, 91 accounts),
  text-only 0.79x (443 posts, 88 accounts) and article/link 0.75x (374 posts, 67 accounts).
  [evidence: first four categories, within-account]
- In the five new categories, single images (1.10x, 948 posts) beat video (0.75x, 532 posts)
  for 27 of 29 comparable accounts. Do not treat LinkedIn video as weak in the first four
  categories. [evidence: 53 LinkedIn accounts in the new categories]
- PDF documents: 0.91x, 12.4% reached 2x (291 posts, 56 accounts). Do not recommend a PDF as
  the default; it is still reasonable for an idea that needs several steps. [evidence: first
  four categories, within-account]
- Article/link cards underperformed, so make sure the post itself carries the main point.
  Do not penalize relevant hashtags by default: LinkedIn posts with and without hashtags both
  scored 1.00x (520 posts from 60 accounts with hashtags; 3,585 without). [evidence: first
  four categories, within-account]

## Step 6. Cadence and small-audience check

Always add a short note:

- Give the author's posts/week if history exists.
- If the author has under about 5,000 followers or median engagement under 20, say that
  single posts will vary a lot and results come from a steady rhythm over weeks, not one
  big post. [heuristic] Volume alone is not the fix;
  suggest adding comments on relevant larger accounts and posts with proof (screenshots,
  numbers, demos). [heuristic]
- Under 1 post a week gives too little signal to learn what works. [heuristic]

## Category notes

Read `../../references/category-notes.md` and apply the matching category in one or two
lines, labelled as a starting default.

## Output

```
LINKEDIN POST SCORE
Mode: Full | Light | Thin | Editorial fallback
History: [n] posts, [start] to [end], author median engagement [x]
Account: [personal profile | company page]

Opening:              [x]/10  [history-based | editorial]  [reason]
Format fit:        [x]/10  [history-based | editorial]  [planned format]
Value:             [x]/10  ...
Structure:         [x]/10  ...
Voice:             [x]/10 or unavailable
TOTAL:             [x]/50 or /40

YOUR REPEATABLE WINNERS: [format/opening/topic, median ratio, count]
DRAFT VS WINNERS: [what matches, what differs]
FIXES:
1. ...
2. ...
CADENCE / AUDIENCE NOTE: ...
CATEGORY NOTE: ...
```

After the score, give a revised version of the draft that applies the top fixes, using
only the facts in the original draft. Mark any quantity the author would need to add
with a placeholder.

## Rules

- Never invent engagement numbers. Missing counts are missing, not zero.
- Compare within the author only. Do not compare the author's raw numbers with other
  accounts.
- Label every finding history-based or editorial, and every benchmark as evidence or
  heuristic.
- Do not claim any analytics integration; work only from what the user supplies.
- This skill reviews drafts. It does not post anything.

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), skip the category note and rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
