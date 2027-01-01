---
name: x-launch-post
description: >-
  Write an X launch post for a new product, feature, release or announcement from one
  template, with a main post, an optional follow-up thread, and a launch-day reply plan.
  Use when the user says "launch post", "announce", "we're launching", "new feature
  post", or "Product Hunt launch" for X.
---

# X Launch Post

Written for the RadarPost Starter Pack (see [Credits](../../CREDITS.md)).

## Choose one template

**Draft from one template. Never combine a hook with a template**, and never combine two templates.

Choose one template from [X Post Templates](../../post-templates-and-hooks/x-post-templates/SKILL.md) that fits the user's request and facts. Use the template the user names, if any; otherwise prefer one that matches their own past results.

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

## Why launch posts get their own skill

Launch posts were the biggest reliable lift in the research. On X, B2B SaaS posts that
open with a launch ("Introducing...", "NEW:", "Meet...") scored 2.76x the account's usual
engagement, and 60% reached 2x (55 posts, 22 accounts). They stayed strong later in the
period (2.90x). [evidence: first four categories, within-account] For AI and indie
founders, launch posts scored 2.10x, but from only 8 posts and 4 accounts, so treat that
as a hint. [weak evidence] Other categories had too few launch posts to judge.

A launch post works because it is news with something to show. Keep both.

## Inputs

- What is launching, who it is for, and the problem it solves.
- What is new or different, in plain words.
- Proof the user can share: a demo clip, screenshots, numbers, a customer quote. Only use
  what the user supplies.
- Optional: launch date, link, the author's past X posts or history with counts,
  category.

If the user has not said what is new or who it is for, ask that one question first.

## Step 1. Check the author's history (optional)

If history is supplied, compute ratio = engagement / the author's median engagement and
look at past launch or announcement posts. Say how they did and what they had in common
(video, screenshot, founder voice). With fewer than 3 past launches, treat it as a hint.

## Step 2. Confirm the launch template

Use the one X template chosen above. "Direct launch announcement" is a good starting
point if the user has not named a template. Use the same template for the main post and
any alternative version of that post.

## Step 3. Main post

- Say what launched and who it is for in the first line or two.
- One or two concrete benefits, not a feature list.
- Pair it with a visual: demo video, GIF or screenshot. Video scored 1.09x on X (1,185 posts, 126 accounts). [evidence: first four categories]
- Keep the main point in the post. Posts whose main content is a link scored 0.79x (100
  posts, 28 accounts). [evidence] If the launch needs visits, put the supplied link in the
  main post and add a link-free alternative for testing engagement. The effect of moving a
  link to a reply was not measured.
- Quote posts scored 0.83x (886 posts, 105 accounts), so do not plan the launch as a
  quote post of an earlier teaser. [evidence]
- Never invent numbers, customers or quotes. Use `{{your number}}` placeholders.

## Step 4. Follow-ups

- Optional thread or replies: how it works (short demo), who it is for, what changed
  from before, how to try it, and a thank-you to people who helped.
- Reply plan for launch day: 3 reply prompts for likely questions, answered with facts the
  user supplies. Where an answer is unknown, mark it `{{your answer}}`.

## Output

```
X LAUNCH POST for [product]
Basis: history ([n] posts) | research default

TEMPLATE
[name of the one template], because ...

MAIN POST
[post]
Visual: ...
ALTERNATIVE WITHOUT LINK: [if useful]

FOLLOW-UPS
1/ ...
2/ ...

LAUNCH-DAY REPLIES
Q: ... A: ...

NOTE: [history-based or research default, plus one line on judging the result against the account's median]
```

## Rules

- Do not invent facts, numbers or customers.
- This skill writes posts. It does not post anything.

---

by [RadarPost.ai](https://radarpost.ai)
