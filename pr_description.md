Hey @olliepro 👋

I ran your skills through `tessl skill review` at work and found some targeted improvements. Here's the full before/after:

| Skill | Before | After | Change |
|-------|--------|-------|--------|
| reflect-codex-skills | 89% | 94% | +5% |

![Score Card](score_card.png)

Your skill was already in great shape (89% out of the gate!) — the description scored a perfect 100%. The content dimension had room to grow, so I focused there.

<details>
<summary>Changes made</summary>

- **Added inline example with expected output** — a complete, copy-paste-ready command (`--project ExampleProject --limit 2 --output-style human`) with sample output so agents can see what to expect without needing to read the reference docs first
- **Added validation step to the workflow** — step 3 now covers checking for empty results, stderr errors, and recovery actions (broaden filters, `--list-projects`, `--sequential` for timeouts)
- **Added troubleshooting section** — covers the four most common failure modes (no sessions found, timeouts, missing Codex binary, stale cache) with specific fixes for each

These changes moved the content score from 73% → 85%, specifically improving actionability (2/3 → 3/3) and workflow clarity (2/3 → 3/3).

</details>

Honest disclosure — I work at @tesslio where we build tooling around skills like these. Not a pitch - just saw room for improvement and wanted to contribute.

Want to self-improve your skills? Just point your agent (Claude Code, Codex, etc.) at [this Tessl guide](https://docs.tessl.io/evaluate/optimize-a-skill-using-best-practices) and ask it to optimize your skill. Ping me - [@yogesh-tessl](https://github.com/yogesh-tessl) - if you hit any snags.

Thanks in advance 🙏
