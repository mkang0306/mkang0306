# Minho Kang

Finance, Organization & Management, and Data Science student at Emory (frontier tech × institutional finance). Everything below runs in production, in daily use, built with Claude Code since May 2026.

## What I've built

| Project | What it is | Stack |
|---|---|---|
| [health-dashboard](https://github.com/mkang0306/health-dashboard) | Whoop biometrics → 78-correlation lifestyle engine and a weekly deep-analysis pass with permanent novelty memory (a finding returns only when it materially changes). Running daily since May. | Next.js 15, Python, SQLite, Whoop API v2, Claude API, launchd |
| [news-pipeline](https://github.com/mkang0306/news-pipeline) | Daily AI newsletter: 20 sources fetched, Haiku curates, Sonnet writes the editorial, delivered by 6 AM. Every article read in full before it's summarized. 140+ published issues. | Python, Gmail API, RSS, two-model pipeline |
| [portfolio-dashboard](https://github.com/mkang0306/portfolio-dashboard-public) | Local-first, YAML-driven portfolio dashboard with written sell triggers, AI thesis-fit scans, tax-aware rebalancing. First external user: my brother. | Next.js 15, Python (yfinance), GitHub Actions |
| [fantasy-football-pipeline](https://github.com/mkang0306/fantasy-football-pipeline) | ESPN fantasy football waiver and trade-market report: transparent value model (VORP), recency-bias buy-low/sell-high with guardrails, and a live crowd-market lens. Ran every week of the 2026 season. | Python, ESPN API, FantasyCalc |
| [reels-capture](https://github.com/mkang0306/reels-capture) | Telegram bot → knowledge vault: captures reels/posts/links with fully local Whisper transcription (Korean included). | Python (stdlib), yt-dlp, ffmpeg, mlx_whisper |
| [second-brain-architecture](https://github.com/mkang0306/second-brain-architecture) | The memory system underneath all of the above: session protocols, transcript capture hooks, nightly synthesis, weekly accountability reviews. | Markdown vault, Claude Code hooks, launchd |

## Research

| Paper | Summary |
|---|---|
| [Tokenized US Treasuries](https://github.com/mkang0306/tokenized-treasuries-research) | How real-world assets actually work on-chain: market structure, issuer strategies (BUIDL, Ondo, BENJI, USTB), the DeFi integration problem, and layering risk. Blockchain at Emory Research Division, April 2026. |

## How I work

Systems first: written contracts the AI operates inside, precomputed facts so models narrate instead of guessing, feedback loops that grade the output (a calibration scorecard grades the newsletter's portfolio calls against subsequent price action; the health briefing is prompt-blocked from classifying what Python can compute). The interesting failures are documented in each README: UTC date-boundary bugs, macOS TCC silently killing launchd jobs, alert mechanisms that fired daily until they were redesigned as events instead of themes.
