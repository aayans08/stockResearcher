# Flags — proposed by daily briefs, decided by the Sunday weekly

- [2026-12-29] [DATA-ISSUE] ai-infrastructure/CLF — `scoreboard.py`'s cached fallback (`data/scoreboard_latest.json`, as_of 2026-12-28) has no price for CLF ("no data in window"), even though the same-dated `crowding.py` cache prices CLF fine (+45.7% 6mo); scoreboard hit-rate math for this week is 2/5 instead of 2/6 as a result ([price cache refresh commit](https://github.com/learn-programing1223/stockResearcher/commit/f9474540c65b766d1c8ef1d1a5df07c58e513013), 2026-12-28).
