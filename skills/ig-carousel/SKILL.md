---
name: ig-carousel
description: >-
  Build an Instagram carousel: cover, slide-by-slide copy, recap slide, caption, and
  an optional comment-keyword ask. Checks the format choice against the user's own
  past results when history is supplied. Use when the user says "carousel", "slides",
  or "swipe post".
---

# Instagram Carousel

Adapted from `ig-carousel` in Jakeschincariol/instagram-agent-skill (MIT, Copyright (c)
2026 Jake Schincariol). License text in [licenses/](../../licenses/).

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

## Format notes

- Carousels, Reels and single images are close on engagement. In the first four categories, the three formats had close median ratios within accounts (carousel 1.03x, 1,667 posts, 120 accounts; Reel 0.98x, 2,471 posts, 120 accounts; single-image 1.00x, 543 posts, 96 accounts). In the five new categories, carousels had a slight edge (1.07x, 913 posts) over Reels (1.00x, 1,908 posts) and single images (0.85x, 466 posts). These data measure engagement, not dwell time. [evidence: within-account]
- Format choice is based on the idea and the user's own history.
- The last slide can carry an optional comment-keyword ask.

## When a carousel fits [heuristic]

- The idea has steps, a list, a before/after, or something worth saving and sending.
- A single claim usually works better as a Reel or a single image.

If the user supplied history, compare their own carousel and Reel median ratios and say
which has done better for them, with counts.

## Structure

6 to 10 slides is the usual range; up to 20 is allowed.

Follow the structure of the chosen template and its example. If the chosen template does
not describe slides, use this default sequence:

```
1        COVER    opening of the chosen template, about 6 words, readable as a grid thumbnail
2        STAKE    why it matters, written so it works as a second cover
3..N     ONE IDEA PER SLIDE, headline plus at most about 25 words
N+1      RECAP    the whole thing as a list; the slide people screenshot and send
LAST     ASK      one action: save, share, comment a keyword, or follow
```

## Slide copy rules [heuristic]

- The cover carries most of the result.
- Build at 1080x1350 and keep cover text away from the edges so grid crops do not cut it.
- Number the slides (3/8).
- No paragraph slides.
- Handle on each slide, small, if the user supplied one; otherwise leave it out.
- Write alt text for the cover and include it after the caption.

## Comment-keyword option

Use a save or share ask by default. Use a comment-keyword ask only if the user asks for
one or their own comment-keyword posts did well. The last slide and caption can then say
`Comment "WORD" and I'll send you [resource]`. Only offer this with a real resource,
and only DM people who commented. [heuristic for carousels; the research groups comment prompts across formats. In the five new categories, Instagram comment-to-DM posts scored 0.83x (280 posts, 33 accounts)]

## Caption

For carousels the caption does real work because the cover is short. First line adds a
reason to swipe; end with the one ask. Hashtags optional. [heuristic]

## Output

```
CAROUSEL  ·  [n] slides
Basis: history ([n] posts) | editorial

1  COVER   ...
2  STAKE   ...
...
RECAP      ...
ASK        ...

CAPTION
...

WHY THIS FORMAT: [history-based | heuristic]
```

This skill writes carousel copy. It does not post anything.

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
