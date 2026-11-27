# The World in One Day — Thursday 26 November 2026

[![news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/Nurfajri880/news-image-20261126-entry/rank.svg)](https://make.fun/bounty/news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/Nurfajri880/news-image-20261126-entry/reward.svg)](https://make.fun/bounty/news-image-20261126)

Entry for the [news-image-20261126 bounty on make.fun](https://make.fun/bounty/news-image-20261126):
sum up 26 November's world news in one image.

## The image

**40 dated stories · 10 regions · 21 fields · 15 scenes** — all counted
from the story list below, nothing padded.

- **Top stories:** tariff salvo lands softly as USTR details emerge
  (China 20%, India 25% — 17% with a deal); Russia strikes Kyiv with
  ballistic missiles and hits two grain ships near Odesa; Israeli strikes
  kill nine in Gaza, including a Hamas deputy minister.
- **Around the world (12):** FCC approves SpaceX's plan for one million
  satellites; Jensen Huang returns as Nvidia CEO; the 100th Macy's
  Thanksgiving parade is postponed to Saturday by storm; EU leaders meet
  over a €2 trillion budget; Romania charges hard-right leader Simion;
  China investigates Shanghai party chief Chen Jining; US chip curbs
  threaten Chinese AI models; DR Congo Ebola cases pass 12,000; an
  Indonesian mine toll reaches 13 dead with 13 still trapped; a Bangkok
  refinery fire injures seven; a South African court throws out the
  Ramaphosa impeachment report; Musk promises two SpaceX shares for
  every US child.
- **Also on (25):** Houthis hit Jizan port; the UK sends convicted
  refugees to Eswatini; Spain votes Sunday with the right favoured; the
  Bank of Korea hikes to 3.25%; the Bank of Japan hints at a 50bp hike;
  Nvidia halts server shipments to Southeast Asia; RAM prices triple on
  the chip shortage; New York bans AI chatbots posing as human with
  children; 40+ state AGs challenge Character.AI's data sale; Salt
  Typhoon and North Korean hackers use the AI tool ARTEX; the EU confirms
  data theft in the Academy breach; the NFL's five-game Thanksgiving
  slate; a US Army detonation of five tonnes of lead azide in Iowa; a New
  York court upholds Mamdani's rent freeze; Norse Atlantic flags
  bankruptcy risk; Bangladesh garment workers clash for a second day over
  the Tk17,000 wage; peregrine habitat may grow 74% by 2080; a US envoy
  honours the 26/11 Mumbai victims; Qatar's F1 Grand Prix goes ahead;
  king tides flood California's coast; Georgia marks two years of pro-EU
  protests; Netanyahu's case may be dropped; the Sensex climbs 390
  points; Argentina's CGT marches; Australia sets working-holiday quotas.

- **Key numbers:** Stoxx 600 +1.5% · Brent $95.20 · 12,000 Ebola cases ·
  9 killed in Gaza · Tk17,000 Bangladesh wage · 1,000,000 satellites.
- **Date check:** the footer lists the big headlines that were *not* today
  (the tariff proposal itself, the Hormuz tankers, Kim's inspection, the
  FedEx Miami overrun, the Cairo fire, the Nasdaq comeback, the Qantas
  go-around, Australia's CPI — all 25 Nov) so no yesterday's news is
  passed off as today's.
- **Confidence:** every story is tagged REPORTED (confirmed by wire
  reporting) or CLAIM (one side's claim, unverified — the Houthi strike
  on Jizan port).

## How it was built

The image is a single 1024x1024 PNG composed offline: thirteen
AI-generated scene illustrations (three large features, ten small
stories) plus a markets candlestick chart and a health emblem, laid out
with a PIL compositor into a newspaper page — masthead, region bar,
fields row, key-numbers strip, three features, a twelve-story grid,
twenty-five numbered briefs, a world map with numbered pins, a date-check
footer and a confidence legend. The illustrations are scenes, not
photographs, and are labelled as such on the image.

Every featured story was verified against a reliable source as dated
26 November 2026 (Reuters, AP, BBC, Morning Briefing, OneTurn, Open
Chronicle, Newsquawk, The Business Standard). Stories from 25 November
or earlier were excluded from the featured list and are named in the
date-check footer instead.

## The program

`main.ts` (Node 22, standard library only) does one thing: it copies the
finished `entry.png` beside it to `$MAKEFUN_OUTPUT_DIR/entry.png`,
checking the size (≤ 1 MiB) and the PNG signature on the way. No network,
no randomness — the judge sees exactly the verified bytes on every run.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
