---
name: linkedin-history-review
description: >-
  Review an author's own LinkedIn post history (pasted posts, CSV, or a LinkedIn
  analytics export) to find repeatable winners, weak formats, cadence, and what to do
  next. No paid scraper needed. Use when the user says "analyse my LinkedIn", "what's
  working on my LinkedIn", or shares past posts with engagement counts.
---

# LinkedIn History Review

Adapted from `analytics-dashboard` and the history analysis in `post-scorer` from
charlie947/social-media-skills (MIT, Copyright (c) 2026 Charlie Hills). License text in [licenses/](../../licenses/).

Pasted posts, a CSV or a LinkedIn analytics export all work. A chart is only built if
the user asks and the tools are available.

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

Any of: pasted posts with counts, CSV/spreadsheet, LinkedIn analytics export (xlsx),
screenshots with visible counts. Optional: follower count, business category, personal
profile vs company page.

## Step 1. Check the data

- Record date range and post count. Prefer the last 6 to 9 months.
- Flag missing columns, duplicate rows, and reposts of other people's posts (exclude
  those; their counts belong to the original author).
- Modes: 20+ posts = full; 8 to 19 = light, low confidence; under 8 = describe only.

## Step 2. Normalise

- engagement = reactions + comments + reposts (or engagements from the export).
- ratio = engagement / median engagement of this account.
- If impressions exist, also compute engagement rate = engagements / impressions, and
  ratio against the account's median engagement rate.
- Format: text-only, single-image, multi-image, PDF document, video, article/link card,
  poll. Keep PDF documents separate from multi-image posts.
- Opening style of first line; topic; call to action; hashtags; links.

## Step 3. Analyse

1. **Repeatable winners**: formats, opening styles or topics with 3+ posts at 2x+ the median.
2. **Spikes**: single posts at 5x+ that did not repeat. Say what was different, but do
   not build a plan on one spike.
3. **Format table**: for each format with 3+ posts, median ratio, count, and number of
   2x+ posts. List formats with fewer posts separately as too few to judge.
4. **Cadence**: posts per week over the dates the history actually covers, and whether
   weeks with more posts had higher median ratios. Report it as an observation, not a cause.
5. **Trend**: median engagement by month, if dates exist. Note partial months and small
   counts; don't call a change a trend from a few posts.
6. If impressions exist: posts with high impressions but low engagement, and the reverse.

## Step 4. Small-audience check

- If followers are under about 5,000 or median engagement is under 20, explain that
  results will be noisy and depend on consistency over weeks. [heuristic]
- If the account posts under once a week, say there is too little signal to judge
  formats. [heuristic]
- If the account posts very often but median engagement stays low, say volume alone is
  not working and suggest proof-based posts and commenting on relevant larger accounts.
  [heuristic]

## Step 5. Recommendations

Give 3 to 5 recommendations. Each one names the evidence (counts and ratios), whether it
is history-based or a category default, and a test: what to post, how many times, and
what result would count as a win (for example "3 single-image posts, at least 2 at or
above your median").

## Category notes

Read `../../references/category-notes.md`. Use category defaults only to fill gaps where
the account has too little history, and label them as defaults.

## Output

```
LINKEDIN HISTORY REVIEW
[n] posts | [start] to [end] | median engagement [x] | [profile | company page]
Mode: full | light | describe only

FORMAT TABLE
format            n   median ratio   posts at 2x+
...

REPEATABLE WINNERS
...
SPIKES (did not repeat)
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
- Never invent numbers.
- Label history-based findings vs defaults, and evidence vs heuristic.
- Do not claim any analytics integration; use only supplied data.

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), skip the category note and rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
