---
name: linkedin-hooks
description: >-
  Write and rank alternative LinkedIn posts for a topic, each drafted from one template,
  shaped by the author's own top posts when history is supplied. Use when the user asks
  for several LinkedIn draft options or different ways to write a LinkedIn post.
---

# LinkedIn Draft Options

Adapted from `hook-generator` in charlie947/social-media-skills (MIT, Copyright (c) 2026
Charlie Hills). License text in [licenses/](../../licenses/).

## Choose one template

**Draft from one template. Never combine a hook with a template**, and never combine two templates.

Choose from [LinkedIn Post Templates](../../post-templates-and-hooks/linkedin-post-templates/SKILL.md). If the user names a template, use that one. Write each alternative as a separate full draft from exactly one template, and name the template used for each draft.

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

## Drafting rules

Follow the structure of the template chosen for each draft. Questions are allowed when
they are genuine. [heuristic]

- LinkedIn question openings scored below the account median in B2B SaaS (0.83x, 102 posts,
  36 accounts) and consumer apps (0.87x, 49 posts, 15 accounts). AI/indie founders: 0.98x
  (26 posts, 6 accounts, **weak: small sample**). Allow genuine questions, but do not use a
  question as the default opening. [evidence: first four categories, within-account]
- B2B SaaS launch openings scored 1.38x on LinkedIn (81 posts, 28 accounts). Consumer apps'
  founder or team story openings scored 1.33x on LinkedIn (53 posts, 20 accounts); founder stories were lower in the other three of the first four categories: B2B SaaS 0.99x (112 posts, 33 accounts), AI/indie founders 0.94x (69 posts, 12 accounts), DTC 0.87x (28 posts, 11 accounts, **weak: small sample**). [evidence: first four
  categories, within-account]
- In the five new categories, question openings on X scored 1.21x (54 posts, 21 accounts).
  **Weak for LinkedIn:** this was measured on a different channel.
- Opening-line labels in this research come from simple rules on the first line. Prefer the author's
  own results.

## Inputs

- Topic and any facts, numbers or experiences the author supplies.
- Optional: post history with engagement, planned format (text, image, document, video),
  business category.

## Step 1. Find the author's winning openings (if history exists)

- Compute ratio = engagement / author's median engagement.
- Take posts at 2x+ the median. Group their first lines by opening style: question,
  number/metric, how-to, story, contrarian, launch, short caption.
- Note which types repeat (3+ times) and which formats they were attached to.
- If there are fewer than 8 posts, say the sample is thin.

## Step 2. Write 6 alternative drafts

Choose up to 6 different LinkedIn templates from the library that fit the supplied facts.
Write one separate draft per template. Each draft uses exactly one template, including for
its opening. If fewer than 6 templates fit, write fewer drafts rather than forcing one.

Rules:
- Be specific: a number, name, or concrete detail when the source supports it.
- Keep line 1 short enough to read before "see more" (about 140
  characters on mobile), but do not enforce a 40-character cap. [heuristic]
- Follow the chosen template's structure from the first line to the last.
- Never invent results. Use `{{your number}}` if a number is needed but unknown.
- If history exists, mark which openings match the author's repeatable winners.

## Step 3. Rank

List all drafts in ranked order. Rank them by fit with the author's history (history-based) or by specificity and clarity
(editorial). Say which basis you used.

## Output

```
LINKEDIN DRAFTS for [topic]
Basis: history ([n] posts) | editorial (no history)

1. [template] [history match: yes/no]
   [draft]
...
Recommended: #[n], because ...
```

## Category notes

Use `../../references/category-notes.md` for one line of category context when known.

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), skip the category note and rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
