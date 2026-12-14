# HN Wind Tunnel

I use this prompt-only Agent Skill to test a Show HN draft against 50 real submissions. An offline judge ranks the entries by likely reader interest and explains why readers might click or hesitate.

## How I run the blind test

1. **Collect two batches.** I query [HN Search](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn) for Show HN posts 3–14 days old, newest first. I take 50 consecutive unique posts for calibration and reserve the next 50 for testing. I keep low-scoring and link-only posts.
2. **Anonymize and shuffle.** I strip scores, comment counts, authors, links, IDs, and dates. I shuffle the entries, number them, and keep the key private. The judge sees only labels, titles, and body text.
3. **Calibrate first.** Before the first round, I set a target for the three highest-scoring posts. At least two must rank in the top three and all three in the top five. I run this round without a draft and stop if the judge misses the target.
4. **Test the draft.** I mix it into the second batch, anonymize and shuffle again, and use the same model, prompt, and formatting. I check the draft's overall and category ranks, revise one thing, and reshuffle for each retest.

Every round, including calibration, uses a fresh, stateless offline judge. I lock the ranking and audit the full tool history before revealing the key. I reject a round if the judge attempts network access or unauthorized reads, remembers an outcome, or leaves gaps in the logs or ranking.

## Calibration results

In one batch of 50, the three highest-scoring posts earned **638, 434, and 351 points**. The judge ranked them **1st, 5th, and 2nd**, respectively. That put **two in the top three** and **all three in the top five**.

![The three highest-scoring Show HN posts ranked 1st, 2nd, and 5th in the blind test.](assets/hn-wind-tunnel-accuracy.png)

A random ranking would put all three in the top five about **0.05%** of the time (10 of 19,600 possible sets of positions). One run tells me little about how often the judge will repeat that result.

## Install and use

Point your agent at [SKILL.md](SKILL.md) directly, or copy it to one of these project paths.

| Agent | File |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/hn-wind-tunnel/SKILL.md` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/hn-wind-tunnel/SKILL.md` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/hn-wind-tunnel/SKILL.md` |

> Use hn-wind-tunnel to test my Show HN draft in draft.md. Calibrate first, then show me where it ranks and suggest one edit.

The collector needs internet access. The judge needs an isolated offline session with an inspectable tool history. The prompt alone can't enforce isolation.

[MIT License](LICENSE)
