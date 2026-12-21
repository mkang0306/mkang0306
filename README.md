# Minho Kang

BBA in Finance and Organization & Management at Emory's Goizueta Business School, double major in Data Science. Director of Research at Blockchain at Emory. I work where frontier technology meets institutional finance, and I learn a field by building in it.

I don't write code by hand. I design the system, write the rules the AI works inside, and debug by reading what it produced. Everything below was built with Claude Code since May 2026.

## Built and running

| Project | What it does | Proof it works |
|---|---|---|
| [news-pipeline](https://github.com/mkang0306/news-pipeline) | A 6 AM newsletter: fetches 20+ sources, a small model curates, a larger one writes the analysis, and every article is read in full before it's summarized | 140+ daily and 25+ weekly issues since May |
| [health-dashboard](https://github.com/mkang0306/health-dashboard) | Turns Whoop data into decisions: a lifestyle engine tracking 78 correlations and a weekly deep analysis that only reports findings it hasn't already told me | Running daily since May |
| [fantasy-football-pipeline](https://github.com/mkang0306/fantasy-football-pipeline) | Prices every trade in a 12-team league for both sides' lineups, and exploits other managers' recency bias with guardrails against my own | Ran every week of the 2026 season |
| [portfolio-dashboard](https://github.com/mkang0306/portfolio-dashboard-public) | My portfolio with written sell triggers, AI thesis checks and tax-aware rebalancing, all data kept local | First outside user: my brother |

## Research

[**Tokenized US Treasuries: How Real-World Assets Actually Work On-Chain**](https://github.com/mkang0306/tokenized-treasuries-research) (April 2026). Market structure, issuer strategies (BlackRock BUIDL, Ondo, Franklin Templeton BENJI, Superstate), why permissioned assets struggle on permissionless rails, and where the layering risk sits. Paper and deck.

## Infrastructure

- [second-brain-architecture](https://github.com/mkang0306/second-brain-architecture): the memory system underneath the projects above. A markdown vault that gives my AI tools context across sessions, with capture hooks, nightly synthesis and a weekly accountability review. The vault itself stays private; this is the design.
- [reels-capture](https://github.com/mkang0306/reels-capture): a Telegram bot that saves reels, posts and links into the vault, with transcription that runs entirely on the laptop (Korean included).

## What building these taught me

- **Let code count; let the model narrate.** Whenever a model classified something from summary numbers, it got it wrong. Now Python computes the facts and the model only explains them.
- **An alert that fires every day is noise.** My portfolio tags fired about 8 times a day until I rebuilt them to need a named trigger plus a hard new datapoint. Now most days correctly show nothing.
- **Silent failures are the expensive ones.** macOS quietly killing scheduled jobs, and a time-zone bug that only appeared after 2 AM, each meant no output and no error message. Each README documents its failures and what fixed them.
