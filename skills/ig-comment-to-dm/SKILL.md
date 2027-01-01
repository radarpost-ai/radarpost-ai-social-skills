---
name: ig-comment-to-dm
description: >-
  Design an Instagram comment-to-DM post: the Reel or carousel idea, the keyword ask,
  the caption, and the DM delivery message, plus how to judge whether it worked for
  this account. Use when the user says "comment to get", "comment keyword", "DM
  automation", or wants more comments and DM conversations from a post.
---

# Instagram Comment-to-DM

Draws on the keyword delivery and
consent rules in `ig-dm` and the Stories DM funnel in `ig-story` from
Jakeschincariol/instagram-agent-skill (MIT, Copyright (c) 2026 Jake Schincariol), and
the optional comment trigger in `reels-scripting` from charlie947/social-media-skills
(MIT, Copyright (c) 2026 Charlie Hills). License text in [licenses/](../../licenses/).

## Choose one template

**Draft from one template. Never combine a hook with a template**, and never combine two templates.

Choose one template from [Instagram Post Templates](../../post-templates-and-hooks/instagram-post-templates/SKILL.md) that fits the user's request and facts. Use the template the user names, if any; otherwise prefer one that matches their own past results.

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

## What it is

A post that offers something specific in exchange for a comment keyword, for example
`Comment "RECIPE" and I'll send it to you`. People who comment get the resource by DM.

## Evidence

Instagram comment prompts, within each account [evidence]:
- B2B SaaS: 1.00x (84 posts, 18 accounts).
- Consumer apps: 1.18x (74 posts, 19 accounts).
- E-commerce/DTC: 3.02x (54 posts, 20 accounts). Comment prompts mentioning a giveaway scored 7.04x (23 posts, 13 accounts, **weak: small sample**); other comment prompts scored 1.33x (31 posts, 14 accounts).
- AI/indie founders: 2.08x (12 posts, 3 accounts, **weak: small sample**).
- Five new categories: comment-to-DM posts scored 0.83x (280 posts, 33 accounts).

The first four categories group giveaways together with comment-to-DM prompts. Engagement
includes comments, so giveaways and other comment prompts can raise that score without
producing DMs or sales.

Conclusion: comment-to-DM is not a reliable way to raise engagement. Use it when the user has a useful resource to deliver. Test it and judge on the account's own comments, DMs and engagement.

## Inputs

- The resource to deliver: template, recipe, guide, link, checklist, episode.
- How delivery happens: manually, or Instagram's own comment-keyword automation or an
  approved partner tool.
- Optional: past posts with counts, follower count, category.

If there is no real resource, do not use this mechanic. Suggest a normal post instead.

## Step 1. Check fit

- If history includes past comment-keyword posts, compare them with the account's
  median on total engagement and on likes, and report comments separately. If past ones
  did poorly, suggest a different format or a single low-effort test, and keep manual
  delivery predictable by stating the recent typical comment count.
- If the account is small and has never tried it, plan 3 tries before judging.
  [heuristic]

## Step 2. Design the post

- Format: use the format that does best in the user's history. Without history, use a
  Reel that shows the resource in use, or a carousel when the resource is a list or steps.
  [heuristic]
- Opening: follow the chosen template and show the outcome the resource gives.
- Keyword: one short word, easy to spell, related to the resource.
- Ask: `Comment "WORD" and I'll send you [specific thing]`.
- Optional: mention following only if the delivery method requires it; do not add
  friction otherwise. [heuristic]

## Step 3. Delivery message

```
Hey [name], here it is: [resource or link]
[one line on how to use it]
[optional short question]
```

- Send the resource first, with no gate. If the user hasn't supplied a link, write
  `{{attach the resource}}`.
- Only message people who commented the keyword.
- No bulk DMs to people who did not interact.

## Step 4. Support with Stories

Share the post to Stories with a frame that shows the resource and repeats the keyword.
[heuristic]

## Step 5. Judge the result

After posting, compare with the account's own median:
- engagement multiple;
- comments vs the account's typical comments;
- DMs delivered and any replies or sign-ups the user tracks.

Keep using it if at least 2 of 3 tries deliver the resource to people who wanted it and
show follow-through (replies, saves, sign-ups, or whatever the user tracks). Comments alone
are not enough, because the post asks for comments. If there is no history yet, set this
baseline after the first 3 tries. [heuristic]

## Category notes

Read `../../references/category-notes.md`. Resource ideas [heuristic]:
- B2B SaaS: template, prompt, demo link, teardown.
- AI/indie founders: repo, skill, checklist, build log.
- Consumer apps: guide, challenge, feature walkthrough.
- E-commerce/DTC: recipe, styling guide, restock link.

## Output

```
COMMENT-TO-DM POST
Format: Reel | carousel
Fit check: [history-based | first test]

TEMPLATE
SCRIPT / SLIDES
KEYWORD: ...
CAPTION: ...
DELIVERY DM: ...
STORIES SUPPORT: ...
HOW TO JUDGE: ...
```

This skill writes the post and messages. It does not post or send anything.

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), skip the category note and rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
