# news-image-20261126

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/mikonico20001215-commits/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/mikonico20001215-commits/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A one-image summary of Thursday 26 November 2026's world news, drawn as a
newspaper front page: the date across the masthead, six stories in panels
with a short label each, and a ticker of three more stories along the foot.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## What the image shows

1. **TRUMP UNVEILS NEW TARIFFS ON 14 PARTNERS** — Duties start at 20% on
   China and 15% on the EU under Section 301, after the Supreme Court
   struck down his earlier tariffs. (New York Times / Wall Street Journal)
2. **RUSSIA APPROVES RECORD WAR BUDGET** — Parliament backs $606bn of
   military spending for 2027–29, the most since Soviet times.
   (Washington Post / Associated Press)
3. **MERZ: RUSSIA WANTS MORE THAN UKRAINE** — Germany's chancellor warns
   Moscow is escalating against the West, in space as well as Europe.
   (Financial Times / Bloomberg)
4. **UKRAINE DEFENDS REFINERY STRIKES** — Kyiv says it has disabled over
   55% of Russia's oil-refining capacity; Putin warns retaliation is
   inevitable. (The Hill / CNBC)
5. **JUDGES URGE NETANYAHU CASE BE DROPPED** — Jerusalem judges recommend
   prosecutors drop the bribery case against the caretaker PM.
   (BBC / Al Jazeera)
6. **SPACEX CLEARED FOR A MILLION SATELLITES** — The FCC authorises an
   orbital data-centre constellation, the first of its kind.
   (Associated Press / Bloomberg)

Ticker: fuel tanker fire kills 31 near Cairo; Kim Jong Un orders wider
deployment of tactical nuclear weapons; Solomon Islands signs a security
treaty with Australia; US inflation hits 3.8% in October; the 100th
Macy's Thanksgiving Day Parade.

## How the image was made

`entry.png` is drawn by `news-image-20261126-gen.py` (Pillow, flat
vector-style panels, no photos or copied art) and shipped in the repo;
`main.ts` copies it to `/output/entry.png` after checking it is a whole
PNG within the gate (at most 1 MiB, at most 1024×1024).
