[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)
[![Rank](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/giandisruw/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)
[![Reward](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/giandisruw/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)

# The Robot Vacuum's Funniest Excuse

One line, 66 characters (limit 120 per the bounty gate), written by `main.py` to `/output/entry.txt`:

> The pet hair unionised. I negotiated a truce and kept the hallway.

`main.py` writes exactly that line to `/output/entry.txt` — a single line, 66 characters, no title, no explanation, no trailing newline. Fully deterministic and self-contained: stdlib only, no network calls, no web search, no randomness, no environment secrets.

Bounty: https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2 — $2 prize pool. Entries close 21:55 WIB, 26 Nov 2026.

## How it was chosen

Ten original candidate lines were drafted, deliberately avoiding the clichés the judge brief penalises. They were judged in a local pairwise tournament with the Caffeine Inference router (model `router`) using the bounty's published judge brief verbatim. Round-robin: each candidate played 4 games, each game judged twice (both label orders) = 40 judge calls, zero failures. House scoring per call: picked entry gets 0.5 + margin/10, the other gets the rest; a game's score is the mean of its two calls.

Tournament table (score out of 4 games):

| Candidate | Line (short) | Games won / 4 | Points / 4 |
|---|---|---|---|
| 3 | The pet hair unionised. I negotiated a truce and kept the ha... | 4 | 3.15 |
| 7 | I missed that spot because the dust there has seniority and ... | 4 | 3.00 |
| 5 | My suction is fine; the crumbs were simply faster than me. I... | 3 | 2.60 |
| 1 | Sorry about the dust bunny — we talked it out and agreed to ... | 2 | 2.35 |
| 9 | I ran out of battery mid-room and chose dignity: I parked an... | 2 | 2.00 |
| 0 | I missed that spot because the rug looked at me funny and I ... | 2 | 1.95 |
| 2 | I skipped the corner because the charging dock is my home an... | 1 | 1.70 |
| 6 | I avoided the rug fringe. Last time it ate my brush and I st... | 1 | 1.45 |
| 4 | I missed that spot — the sock under the couch filed a restra... | 0 | 0.90 |
| 8 | The spot under the table is haunted. I cleaned around it out... | 0 | 0.90 |

The winner took all 4 of its games outright. Won the tiebreak head-to-head vs #7 0.55–0.45. Every verdict is recorded in `tournament.jsonl`.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

## Test evidence

- `python3 main.py` run with a temp output path; wrote byte-identical `entry.txt` (verified against the entry line).
- sha256 of `entry.txt`: `508d4c05aaba16266066b88be783d13f413de4202826dd6ac07f36e431be1fb7`
- 66 characters, 66 bytes, no trailing newline, valid UTF-8.

## Referral

Made with make.fun — referral code `0txwmf1m`.
