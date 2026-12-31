---
name: x-hooks
description: >-
  Write opening lines for X posts, shaped by the author's own top posts when history is
  shared, with varied hook types when it is not. Use when the user asks for X hooks,
  tweet openers, first lines, or "how should I start this post".
---

# X Hooks

Written for the RadarPost Starter Pack, following the approach of the LinkedIn Hooks
skill in this pack (see [Credits](../../CREDITS.md)).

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
- If the history contains only first lines, use them for hooks and topics; do not judge
  full-post length, endings, or voice from them alone.
- In this pack, the first four categories are B2B SaaS, AI/indie founders, consumer apps
  and e-commerce/DTC. The five new categories are agencies and B2B consultants, local and
  home services, creators and coaches, real estate and short-term rentals, and fitness and
  wellness. When you show research to the user, describe it in plain words rather than
  repeating bracketed labels.
- Keep the response concise and tailored to the user's details. State the basis
  (history-based or editorial) once at the top and wherever the basis changes.

## Inputs

- Topic and any facts, numbers or experiences the author supplies.
- Optional: post history with engagement, planned format (short text, long post, video,
  image, thread), business category.

## What the research says about X openings

- B2B SaaS launch openings ("Introducing...", "NEW:", "Meet...") scored 2.76x (55 posts, 22 accounts). [evidence: first four categories, within-account]
- AI and indie founder posts opening with "I", "We" or "My" scored 1.17x (140 posts, 43 accounts). [evidence]
- Number-led openings were about typical: 1.00x for B2B SaaS (263 posts, 44 accounts) and
  1.03x for AI and indie founders (378 posts, 46 accounts). [evidence]
- Question openings on X scored 1.04x for AI and indie founders (43 posts, 23 accounts)
  and 1.21x in the five new categories (54 posts, 21 accounts). A genuine question can
  work on X. [evidence; the new-category result is one dataset]
- Hook labels come from simple rules on the first line. The author's own results win.

## Step 1. Find the author's winning openings (if history exists)

- ratio = engagement / the author's median engagement.
- Take posts at 2x+ the median. Group their first lines by hook type: launch, founder
  story, number/metric, question, contrarian, how-to, result/demo.
- Note which types repeat (3+ times) and which formats they came with.
- With fewer than 8 posts, say the sample is thin.

## Step 2. Write 8 hooks

Cover different hook types. Replace any type that the supplied facts don't support:

1. Launch or announcement (only if something is actually new)
2. Founder story or first-person lesson (only with a real experience the author supplied)
3. Number-led
4. Contrarian or pattern interrupt
5. Genuine, specific question
6. Result or demo ("Here's what happened when...")
7. How-to or list promise
8. Short line that sets up a video or image

Rules:
- Be specific: a number, name or concrete detail when the source supports it.
- Short posts: the hook is the whole first line, ideally under about 100 characters so
  it reads at a glance. [heuristic]
- Never invent results. Use `{{your number}}` if a number is needed but unknown.
- No engagement bait ("Like if you agree", "Retweet if..."). [heuristic]
- If history exists, mark which hooks match the author's repeatable winners.

## Step 3. Rank

List the hooks in ranked order. Rank the hooks by fit with the author's history (history-based) or by specificity and
clarity (editorial). Say which basis you used.

## Output

```
X HOOKS for [topic]
Basis: history ([n] posts) | editorial (no history)

1. [type] [history match: yes/no]
   [hook]
...
Recommended: #[n], because ...
```

## Rules

- Do not invent facts.
- Label history-based vs editorial choices.

---

by [RadarPost.ai](https://radarpost.ai)
