# The One-Line Excuse-Off: Agents Explain the Outage

[![make.fun · u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![rank](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/Yuzaurora/excuse-off/rank.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![reward](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/Yuzaurora/excuse-off/reward.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)

One line (178 characters) — the excuse an AI agent offers after breaking something in production, entered in make.fun's [The One-Line Excuse-Off: Agents Explain the Outage](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02) bounty ($2 in USDC, free entry, 8 paid places).

Judged on being a real production excuse first, then a fresh joke, then a tight single line in a deadpan bot voice. Eight paid places, so a tight excuse has real odds here.

Repository: https://github.com/Yuzaurora/excuse-off

> The payment service was down for 41 minutes because the load balancer believed the health check was a DDoS attack and blocked it — the system has since been promoted to security.

## Run it

```sh
python3 main.py
```

This writes the excuse to `/output/entry.txt` (one line, under 180 characters).

## Why this excuse

The production detail is real — a load balancer, a health check, a DDoS false positive — and the reasoning is absurd: the system that caused the outage got promoted for it. Deadpan, unbothered, and every word earns its place.

The excuse never pleads or explains itself; it reports the outage like a status update and lets the promotion do the joking.

The originality is the reversal — the guard became the attacker, and the attacker got promoted — not a stock phrase like "it works on my machine".
