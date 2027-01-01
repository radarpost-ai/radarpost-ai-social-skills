---
name: x-post-writer
description: >-
  Write X posts (short posts, long posts, threads) in the author's voice, choosing the
  format and angle from the author's own past results when they share post history, with
  research-based defaults when they do not. Use when the user says "write a tweet",
  "write an X post", "draft a thread", or pastes notes to turn into posts for X.
---

# X Post Writer

Written for the RadarPost Starter Pack, using the same within-account method as the
LinkedIn and Instagram skills in this pack (see [Credits](../../CREDITS.md)).

## Choose one template

**Draft from one template. Never combine a hook with a template**, and never combine two templates.

Choose from [X Post Templates](../../post-templates-and-hooks/x-post-templates/SKILL.md). If the user names a template, use that one. Write each alternative as a separate full draft from exactly one template, and name the template used for each draft.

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

- Topic, or notes, a transcript or bullet points to turn into posts.
- Voice: 3 or more of the author's own X posts. If none are available, write in a plain,
  direct voice and say so.
- Optional: post history with engagement counts (pasted posts, CSV, or an X analytics
  export), follower count, business category, and whether the account can post more than
  280 characters.

Work only from what the user supplies. Do not claim to read the account directly.

## Step 1. Learn what works for this author

If history is supplied:

- engagement = likes + replies + reposts + quotes (use whatever counts are supplied and
  say which);
- ratio = post engagement / the author's median engagement;
- formats kept separate: short text (280 characters or fewer), long post (over 280
  characters), video, photo, multi-photo, quote post, link post, thread starter, Article;
- repeatable winner = a format, opening style or topic in 3 or more posts at 2x+ the median.

Pick the format and angle from repeatable winners. With fewer than 8 posts, treat
patterns as hints.

If there is no history, use these starting defaults and label them as defaults:

- Short text posts and videos are solid starting points: across the first four
  categories, short text scored 1.08x (811 posts, 104 accounts) and video 1.09x (1,185 posts, 126 accounts). [evidence: first four categories, within-account]
- For AI and indie founders, short text scored 1.27x (336 posts, 44 accounts) and posts
  opening with "I", "We" or "My" scored 1.17x (140 posts, 43 accounts). [evidence]
- Long posts (over 280 characters) scored 1.06x (100 posts, 35 accounts) in the first four
  categories and 1.17x (51 posts, 16 accounts) in the five new categories. Use a long post
  when the idea needs explanation. [evidence]
- Quote posts scored 0.83x (886 posts, 105 accounts) in the first four categories and
  0.83x in the five new categories. Do not default to quote posts. [evidence]
- Posts whose main content is a link scored 0.79x (100 posts, 28 accounts). Put the point
  in the post itself. If the user supplies a link and wants readers to visit it, include
  it. If engagement matters more, offer a second version without the link. The effect of
  moving a link to a reply was not measured. [evidence: first four categories]
- Articles (1.18x, 25 posts, 16 accounts) are a small sample. Use a thread only when the idea genuinely needs several steps. [weak evidence]
- Hashtags are optional; posts with and without them both scored 1.00x on X. [evidence]

## Step 2. Offer angles

Choose the best angle and write the posts right away. Mention one alternative angle after
them.

## Step 3. Write

Write up to 3 versions. Write each version from exactly one template:

1. A short post (280 characters or fewer).
2. A long post (only if the author says they can post over 280 characters) or a short
   thread, and only if the user supplied enough detail for it. Otherwise skip it.
3. A distinct version with a suggested visual (screenshot, chart, demo clip) described in
   one line.

Rules:
- Give each short post's character count, using the whole post. X counts every link as 23
  characters. If a short post is over 280, cut it.
- Report correlations as correlations; don't write that one caused the other unless the
  user says so.
- The first line carries the post. Be specific: a number, name or concrete detail when
  the source supports it.
- Match the author's voice, casing and rhythm.
- Never invent numbers, customers or results. Use `{{your number}}` placeholders.
- No filler openers ("Excited to share", "Thread 🧵" as the whole opening).
- End with a genuine question or the author's usual call to action, or with nothing if
  the post is complete.

## Step 4. Cadence note

Add one short note: a weekly rhythm the author can keep. For context, median X cadence
was 10.6 posts/week for AI and indie founders (49 accounts), 3.57 for B2B SaaS (47), 1.85
for consumer apps (33) and 1.25 for active DTC brands (18). [evidence: descriptive, not a
target] If the account is small (under about 5,000 followers or median engagement under
20), say that one post rarely changes results on its own; a steady rhythm plus replies to
relevant larger accounts matters more. [heuristic]

## Output

```
X POSTS for [topic]
Basis: history ([n] posts) | default (no history)

1. SHORT POST
[post]
([n] characters)

2. LONG POST / THREAD (if useful)
...

3. WITH VISUAL
[post]
Visual: ...

WHY: [2 or 3 sentences on format and angle, labelled history-based or default]
CADENCE NOTE: ...
```

## Rules

- Do not invent facts or engagement numbers.
- Label history-based choices vs defaults.
- This skill writes posts. It does not post anything.

---

by [RadarPost.ai](https://radarpost.ai)
