# HN Wind Tunnel

I use this prompt-only Agent Skill to blind-test a Show HN draft offline against 50 real Show HN posts.

## What happened when I tried it

I started with 50 real submissions and left my draft out. The three biggest hits had **638, 434, and 351 points**. The blind judge put two of them in its top three and all three in its top five.

A random ranking would put all three in the top five about **0.05%** of the time (10 possible sets of positions out of 19,600). That's one calibration run. I don't know how well it generalizes.

I then mixed my draft into a different batch of 50 consecutive Show HN posts. Across three rounds of edits, it moved from **30th to 14th to 8th**.

The reality check came when I sorted the real posts by points. Places 6–10 had just **5–9 points**. That's the steep end of the Show HN power law in practice. Even a top-ten finish can mean little traffic and few signups. I use the ranking to spot unclear writing, and I keep the product's positioning intact.

## How it works

1. Collect 50 consecutive Show HN posts from [HN Search](https://hn.algolia.com/api), usually 3–14 days old. Store the results privately.
2. Strip scores, comment counts, IDs, authors, links, and dates. Shuffle and assign random labels. Keep the key separate.
3. Calibrate on real posts alone. Check whether the judge picked out the biggest hits before mixing drafts into a second pool.
4. Have a fresh, stateless judge rank the anonymous entries offline. Audit every tool call before revealing the key. Reject any round with network access, unauthorized reads, or an incomplete audit trail.
5. Compare overall and category ranks with actual point ranges. Read the judge's objections, revise one thing, and reshuffle.

## Try it

Point your agent at [SKILL.md](SKILL.md) directly, or copy it to one of these project paths.

| Agent | File |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/hn-wind-tunnel/SKILL.md` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/hn-wind-tunnel/SKILL.md` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/hn-wind-tunnel/SKILL.md` |

> Use hn-wind-tunnel to test my Show HN draft in draft.md. Calibrate first, then show me where it ranks and suggest one edit.

The collector needs internet access. The judge needs an isolated offline session with an inspectable tool history. The prompt alone can't enforce isolation.

[MIT License](LICENSE)
