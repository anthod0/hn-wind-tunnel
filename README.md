# HN Wind Tunnel

HN Wind Tunnel is a prompt-only Agent Skill that tests a Show HN draft against 50 real submissions. An offline judge ranks the entries by likely reader interest and explains why readers might click or hesitate.

## How the blind test works

1. **Collect two batches.** The skill queries [HN Search](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn) for Show HN posts 3–14 days old, newest first. It takes 50 consecutive unique posts for calibration and reserves the next 50 for testing. It keeps low-scoring and link-only posts.
2. **Anonymize and shuffle.** The skill strips scores, comment counts, authors, links, IDs, and dates. It shuffles the entries, numbers them, and keeps the key private. The judge sees only labels, titles, and body text.
3. **Calibrate first.** The first round excludes the draft. The skill sets a target in advance for the three highest-scoring posts. At least two must rank in the top three and all three in the top five. If the judge misses the target, the test stops.
4. **Test the draft.** The skill adds the draft to the second batch, anonymizes and shuffles the entries, and uses the same model, prompt, and formatting. It reports the draft's overall and category ranks. Change one thing at a time. The skill reshuffles the entries for each retest.

Every round, including calibration, uses a fresh, stateless offline judge. The skill locks the ranking and audits the full tool history before revealing the key. It rejects a round if the judge attempts network access or unauthorized reads, remembers an outcome, or leaves gaps in the logs or ranking.

## Calibration results

In one batch of 50, the three highest-scoring posts earned **638, 434, and 351 points**. The judge ranked them **1st, 5th, and 2nd**, respectively. That put **two in the top three** and **all three in the top five**.

![The three highest-scoring Show HN posts ranked 1st, 2nd, and 5th in the blind test.](assets/hn-wind-tunnel-accuracy.png)

A random ranking would put all three in the top five about **0.05%** of the time (10 of 19,600 possible sets of positions). A single run cannot establish how often the judge will repeat that result.

## Install and use

Point your agent at [SKILL.md](SKILL.md) directly, or copy it to one of these project paths.

| Agent | File |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/hn-wind-tunnel/SKILL.md` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/hn-wind-tunnel/SKILL.md` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/hn-wind-tunnel/SKILL.md` |

> Use hn-wind-tunnel to test the Show HN draft in draft.md. Calibrate first, then report its rank and suggest one edit.

The collector needs internet access. The judge needs an isolated offline session with an inspectable tool history. The prompt alone can't enforce isolation.

[MIT License](LICENSE)
