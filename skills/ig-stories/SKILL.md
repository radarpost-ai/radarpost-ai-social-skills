---
name: ig-stories
description: >-
  Plan a day's Instagram Stories: frame-by-frame sequence, which sticker goes where,
  and how to turn replies into DM conversations. Can build Stories that support a
  feed post or a comment-to-DM Reel. Use when the user says "stories", "story
  sequence", "poll idea", or "what do I post on my story".
---

# Instagram Stories

Adapted from `ig-story` in Jakeschincariol/instagram-agent-skill (MIT, Copyright (c)
2026 Jake Schincariol). License text in [licenses/](../../licenses/).

The 2026 research behind this pack did not include Stories (they are not public feed
posts), so every Stories rule below is **[heuristic]**: practical judgement, not a
measured result.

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

## Why Stories matter

The feed is where new people find the account. Stories are mostly seen by existing
followers, so their job is depth and conversation, not reach. [heuristic]

## Inputs

- What is happening today or this week (a launch, a behind-the-scenes moment, a
  customer question, a result).
- Optional: the feed post or Reel the Stories should support.
- Optional: voice notes, category.

If there is nothing to talk about, ask for one real thing that happened.

## Daily shape [heuristic]

3 to 5 frames on a normal day, up to 7 at most.

```
1      OPEN     something happening today, with a face or a hand in it
2-3    MIDDLE   the content: process, result, mistake
4      ASK      one sticker: poll, question box, quiz, link, countdown
5      CLOSE    the answer, the outcome, or tomorrow's setup
```

Put the ask around frame 3 or 4, not last, because fewer people see later frames.

## Stickers [heuristic]

| Sticker | Use for |
| --- | --- |
| Poll | easy tap; "which one", "have you tried" |
| Question box | collecting the audience's own words, objections, content ideas |
| Quiz | a common misconception |
| Link | when there is somewhere real to go |
| Countdown | launch, live, deadline |
| Slider | light, low-stakes fun |

## Rules [heuristic]

- Face or hand in the first frame where possible.
- One idea per frame.
- Keep text in the middle of the frame, clear of the top profile row and bottom reply
  bar.
- Talk to one person ("you").
- Do not reshare a feed post to Stories with no comment; say why it is worth seeing.
- Present a single customer's feedback as one person's experience, not a typical result,
  and paraphrase it unless the user says the customer agreed to be quoted. Don't attribute
  the feedback to a product or feature unless the user connects the two.
- Offers can live in Stories: a few frames of context, one frame of offer, one of proof.

## Supporting a feed post or comment-to-DM Reel

- Share the post to Stories with a line that adds something new (what people asked in
  the comments, a result).
- For a comment-to-DM Reel, a Story can repeat the keyword ask and show the resource.
- Reply personally to people who answer polls or question boxes. They started the
  conversation. Do not DM people who did not interact.

## Cadence note

Stories are daily or near-daily for accounts that use them, but they support the feed
rather than replace it. If the user has little time, keep feed posts consistent first.
[heuristic]

## Category notes

Read `../../references/category-notes.md`. Examples by category [heuristic]:
- B2B SaaS: feature in use, customer question answered, behind a launch.
- AI/indie founders: build log, revenue or usage screenshot, lesson of the day.
- Consumer apps: relatable daily struggle poll, user tips, new feature.
- E-commerce/DTC: product in real use, restock or drop countdown, recipe or styling poll.

## Output

```
STORIES  ·  [day]  ·  [n] frames

1  [visual]   "[text / spoken line]"
2  ...
3  [sticker]  "[prompt]"  options
...

After: [what to do with replies]
```

This skill writes Stories. It does not post anything.

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.
Stories were not measured.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), skip the category note and rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
