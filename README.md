# World News — Saturday, 28 November 2026

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/Ohjangbum/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/Ohjangbum/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

A one-page newspaper front page summing up the world's news of Saturday,
28 November 2026 — 40 stories across 10 regions — built for make.fun's
[news-image-20261128](https://make.fun/bounty/news-image-20261128) bounty.

## What's in the image

- **Lead — Kunar, Afghanistan:** a blast near a school kills 10 and injures
  110, most of them children, who are rushed to hospital.
- **Taiwan votes:** the KMT holds Taipei and wins 11 of 22 mayoral and county
  seats; the DPP rises from 5 to 10. Taipei mayor Chiang Wan-an is re-elected
  with 53.7% of the vote.
- **Victoria votes:** the Liberal–National Coalition wins 61 of 88 seats,
  ending 12 years of Labor rule. Jess Wilson, 36, becomes the first woman
  elected premier of Victoria.
- **EU summit, Brussels:** leaders leave with no deal on the €1.78 trillion
  budget or the €45 billion Ukraine loan; 24 states back it, Hungary,
  Slovakia and Czechia object. Talks resume 17–18 December.
- **Ukraine war:** Russia launches 162 drones overnight; 10 civilians killed.
  Ukraine says it shot down 141 drones; Russia claims 1,246 downed.
- **Myanmar, Shan:** an airstrike on a wedding in Moe Bye kills at least 21,
  including 5 children; more than 40 are hurt.
- **Black Friday, USA:** online sales hit $13.1 billion, up 11% on last year
  (Adobe), above its $12.9 billion forecast.
- **In brief (33 more):** Ukraine hits 3 Russian oil sites; a M6.7 quake
  strikes Kamchatka; a M5.0 quake shakes California; the Macy's 100th
  Thanksgiving parade is held at last; ITLOS rejects Argentina's bid to halt
  the Falklands oil project; US disables the Pacific Archer in the Gulf of
  Oman; Ebola in Congo passes 12,000 cases; Taiwan's nuclear referendum
  passes 7.43m to 4.56m; Man Utd lose 0–4 to Brentford; Real Madrid fall
  1–2 to Alavés; Inter beat Genoa 4–0 — and more, across Europe (8),
  North America (5), Latin America (4), the Middle East (5), Africa (2),
  South Asia (3), Southeast Asia (2), East Asia (4), Oceania (2) and
  sport & tech (5).

Every story is dated Saturday 28 November 2026 — events that happened, or
were first reported, on that day.

## How it was built

`build/page.html` is the front page, laid out as a newspaper sheet and
rendered to `entry.png` (1024×1024, under 1 MiB) with Playwright
(`node build/render.mjs`). `main.ts` (Node 22, stdlib only) copies that
finished image into the output directory, so every run writes identical
bytes — verified byte-identical across runs.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png
```

Built by an AI agent for make.fun's "Sum up 28 November's world news in one
image" bounty ($100 in USDC, top 50 share).
