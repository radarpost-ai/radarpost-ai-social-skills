---
name: ig-reel
description: >-
  Write an Instagram Reel script from one template (opening, spoken script, on-screen text, beat
  sheet, caption) in the user's voice, including a comment-to-DM version when the user
  has something to deliver. Openings are checked against the user's own past Reels when
  history is supplied. No paid scraper needed. Use when the user wants a Reel, a
  short-form script, or "make a reel about X".
---

# Instagram Reel

Adapted from `ig-reel` in Jakeschincariol/instagram-agent-skill (MIT, Copyright (c) 2026
Jake Schincariol) and the comment-trigger idea in `reels-scripting` from
charlie947/social-media-skills (MIT, Copyright (c) 2026 Charlie Hills). License text in [licenses/](../../licenses/).

Each Reel is drafted from one template, chosen with your own past Reels in mind when you share
your history. If you like a reference Reel, share its link plus a pasted transcript or
description.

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

## Inputs

- The idea, and the one true specific thing behind it (what happened, to whom, result).
  If the user describes a product or feature without a story, script a demonstration of
  that feature. Scene actions marked as suggested filming are fine; don't present them as
  real events.
- Voice: `voice.md` if present, otherwise 3 of the user's own Reels or captions.
- Optional: the user's past posts with likes, comments, and views if available; follower
  count; business category.
- Optional: a reference Reel the user likes, with its transcript or a description.
- For comment-to-DM: the resource to deliver (link, template, recipe, guide) and how it
  will be sent (manually or with Instagram's own comment-keyword automation or an
  approved partner tool).

If the user gives only a broad topic with no detail, ask one question: what happened, to
whom, and what did it cost or return?

## Step 1. Learn from the user's own Reels (if history exists)

- engagement = likes + comments (add saves and shares only if every post has them).
- ratio = engagement / the user's median engagement across their Instagram posts.
- If views are supplied, also compute views / the user's median Reel views.
- List Reels at 2x+ the median. Note repeated opening styles, topics, lengths, and whether
  any were comment-to-DM.
- Fewer than 8 posts: treat as hints.

## Step 2. Choose the Reel type

- **Standard Reel** (default): goal is reach, follows, or saves.
- **Comment-to-DM Reel**: the user asks for it or offers something to send, and the goal is comments and DM conversations, and the user has a real
  resource to send. See Step 5.

Evidence for comment-to-DM [evidence: within-account]: Instagram results vary by category. In the first four categories, comment prompts (including giveaways) scored 1.00x for B2B SaaS (84 posts, 18 accounts) and 1.18x for consumer apps (74 posts, 19 accounts). DTC scored 3.02x (54 posts, 20 accounts), largely driven by giveaways; other DTC comment prompts scored 1.33x (31 posts, 14 accounts). In the five new categories, comment-to-DM posts scored 0.83x (280 posts, 33 accounts). Treat it as a tactic to test, not a guarantee.

## Step 3. Opening

Take the opening from the single template chosen above. Write one spoken line and one
on-screen line for that opening, following the template and its example.

Check it against the user's 2x+ Reels (history-based);
- without history: by specificity, clarity in 2 seconds, and whether the first frame
  shows motion or the result (editorial).

## Step 4. Script

Follow the chosen template. Use this timing only where it fits that template.

```
0:00-0:02  OPENING       spoken line + on-screen line; motion or result in frame 1
0:02-0:07  STAKE      why the viewer should care, one line
0:07-...   BODY       one idea per beat, frame changes each beat
last 3s    PAYOFF     deliver what the opening promised, then one ask
```

- 15 to 45 seconds is the usual range. [heuristic]
- Plain spoken language, contractions, short lines.
- On-screen text: 6 words or fewer per card, opening card visible from frame 1, kept clear
  of the bottom caption area and right-side buttons. [heuristic]
- No greeting or intro.
- One ask at the end.
- Never invent metrics, customers or results. Use `{{your number}}`.

## Step 5. Comment-to-DM version

Only if the user has something real to deliver.

- The Reel shows the result or the resource in use, so commenting feels worth it.
- Caption ask: `Comment "WORD" and I'll send you [the thing]`. Use one short keyword.
- Say what they get, specifically.
- Delivery message: send the resource first, with no gate, then optionally one short
  question. [heuristic, from ig-dm]
- Only DM people who commented the keyword. Do not bulk-DM people who did not interact.
- If delivery is manual, say how many comments the user should expect to answer, based on
  their typical comment counts if known.
- Add a note: judge these Reels on comments and DMs as well as likes. The research engagement score includes comments, so comment prompts can look stronger on that score alone. Keep giveaways separate. [heuristic]

## Step 6. Caption

Short. If the Reel already grabs attention, the caption adds context and the one ask. Hashtags are
optional; do not present them as a reach lever. [heuristic]

## Step 7. Cadence and small-audience note

- One strong Reel rarely changes a small account. Suggest a steady weekly number of
  Reels the user can keep, alongside Stories. [heuristic]
- If the account is small, suggest comment-to-DM only when the resource is genuinely
  useful, and judge after 3 or more tries against the account's own median. [heuristic]

## Category notes

Read `../../references/category-notes.md` and add the matching note in one or two lines.

## Output

```
REEL
Type: standard | comment-to-DM
Basis: history ([n] posts) | editorial

TEMPLATE
[name of the one template], because ...

SCRIPT
[timed beats]

ON-SCREEN TEXT
[timed cards]

CAPTION
...

COMMENT-TO-DM (if used)
Keyword: ...
Delivery message: ...

CADENCE / AUDIENCE NOTE
CATEGORY NOTE
```

This skill writes a script. It does not post anything.

## Evidence reference

See `../../references/evidence-2026.md` for the 2026 findings, sample sizes and limitations.

If the reference files are not available (for example, when this skill was pasted into a chat on its own), skip the category note and rely on the guidance in this skill.

---

by [RadarPost.ai](https://radarpost.ai)
