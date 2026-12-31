# Agent instructions

Social Media Starter Pack by [RadarPost.ai](https://radarpost.ai).

## Use these skills

1. Pick the skill that matches the user's request from [README.md](README.md).
2. If the user wants a post for a specific network, also read that network's file in [post-templates-and-hooks/](post-templates-and-hooks/README.md).
3. Use the user's facts and voice. Never invent numbers, customers or results. Use a placeholder for a missing fact.
4. Use the user's own post history first when they share it. Treat research findings as patterns, not guarantees.
5. Name other companies or studies only when citing a source.
6. Write drafts unless the user separately asks you to publish them.

## Maintain this repository

- Edit the 14 writing and review skills in `skills/`. Keep their existing paths and frontmatter names.
- Don't edit files in `post-templates-and-hooks/` or the library section of `README.md` by hand. Run:
  ```bash
  node scripts/generate-library.mjs path/to/post-generator-data.js
  node scripts/generate-library.mjs --check
  ```
- Add only approved templates and hooks. Every library item needs a public citation.
- Keep existing file paths stable when adding content. Record changes in [CHANGELOG.md](CHANGELOG.md).
- Keep the [MIT License](LICENSE), [CREDITS.md](CREDITS.md) and every file in [licenses/](licenses/).
- Keep the "by RadarPost.ai" credit and the link to https://radarpost.ai.
- Use plain, direct copy.
- Before committing, check links and scan the full Git history for secrets, environment files, internal paths and private data.
