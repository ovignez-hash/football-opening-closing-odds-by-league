# Premier League Opening & Closing Odds — Pinnacle, Bet365, 1xBet, Betfair Exchange, Unibet (2020–2026)

2,400 Premier League matches, 2020/2021 to 2026/2027 (up to November 30, 2026): the opening and the closing odds of Pinnacle, Bet365, 1xBet and Unibet, and the closing odds of Betfair Exchange, on three markets: 1X2, Over/Under goals and Asian handicap, on the main line. Every price comes with the time it was recorded (UTC). One row per match, 114 columns.

## At a glance

|  |  |
|---|---|
| Matches | 2,400 |
| Seasons | 2020/2021 to 2026/2027 (the last one up to November 30, 2026) |
| Bookmakers | Pinnacle · Bet365 · 1xBet · Unibet (opening and closing) · Betfair Exchange (closing) |
| Markets | 1X2 · Over/Under goals, main line · Asian handicap, main line |
| Prices | 148,174, decimal odds, each with the time it was recorded (UTC) |
| Columns | 114 |

## Files

| File | Content |
|---|---|
| PremierLeague_Opening_Closing_Odds_2020-2026.csv | 2,400 rows. Comma-separated, UTF-8 with BOM, "." decimals. |
| PremierLeague_Opening_Closing_Odds_2020-2026.xlsx | The same table, typed: numbers are numbers, text stays text, header frozen, filters on. |
| README.md | This file. |
| MANIFEST.csv | Rows, size and SHA-256 of each file. |

Load in pandas: `pd.read_csv("PremierLeague_Opening_Closing_Odds_2020-2026.csv")`.

## Coverage by season

Share of the played matches with a price, rounded down. Each cell: 1X2 / Over-Under / Asian handicap.

**Closing**

| Season | Matches | Pinnacle % | Bet365 % | 1xBet % | Betfair Ex. % | Unibet % |
|---|---|---|---|---|---|---|
| 2020/2021 | 380 | 100 / 100 / 59 | 100 / 100 / 100 | 100 / 100 / 100 | 97 / 97 / 97 | 100 / 98 / 100 |
| 2021/2022 | 380 | 100 / 100 / 100 | 99 / 100 / 99 | 100 / 100 / 99 | 97 / 97 / 97 | 99 / 99 / 99 |
| 2022/2023 | 380 | 100 / 100 / 98 | 99 / 98 / 99 | 98 / 97 / 98 | 97 / 97 / 97 | 100 / 100 / 100 |
| 2023/2024 | 380 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 100 | 98 / 98 / 98 | 100 / 100 / 99 |
| 2024/2025 | 380 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 99 |
| 2025/2026 | 380 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 98 |
| 2026/2027 | 120 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 100 | 100 / 100 / 98 |

**Opening**

| Season | Matches | Pinnacle % | Bet365 % | 1xBet % | Unibet % |
|---|---|---|---|---|---|
| 2020/2021 | 380 | 57 / 57 / 57 | 100 / 88 / 99 | 100 / 100 / 100 | 97 / 96 / 96 |
| 2021/2022 | 380 | 100 / 100 / 100 | 100 / 83 / 94 | 98 / 98 / 98 | 100 / 97 / 98 |
| 2022/2023 | 380 | 100 / 100 / 98 | 100 / 86 / 97 | 98 / 98 / 98 | 99 / 97 / 99 |
| 2023/2024 | 380 | 100 / 100 / 100 | 100 / 89 / 98 | 99 / 98 / 99 | 97 / 94 / 96 |
| 2024/2025 | 380 | 100 / 100 / 100 | 100 / 87 / 98 | 100 / 99 / 99 | 99 / 97 / 98 |
| 2025/2026 | 380 | 100 / 100 / 100 | 100 / 84 / 96 | 100 / 100 / 100 | 99 / 97 / 99 |
| 2026/2027 | 120 | 100 / 100 / 100 | 100 / 81 / 94 | 100 / 100 / 100 | 100 / 97 / 100 |

## How the prices are defined

- **Opening**: the first price the bookmaker published on that line. Median time before kickoff on the 1X2: Pinnacle 13 days, Bet365 13, 1xBet 13, Unibet 12. When the first price is not known, the opening is left empty: it is not replaced by a later price. One exception, 1xBet since August 2025: see below.
- **Closing**: the last price recorded before the match starts. A price is recorded when it changes, so an older time usually means a price that no longer moved. 25 closing sets (1xBet) are stamped 1 to 2 minutes after the scheduled kickoff.
- **Main line**: one line per match and per market, shared by Bet365, 1xBet, Betfair Exchange and Unibet. Over/Under: 2.5 goals, as long as no other line is quoted by more of these four books. Asian handicap: among the lines quoted by the most of them, the most balanced one at the closing (home and away sides nearest to 50/50, margin removed). The opening is given on that same line.
- **Over/Under**: the main line is 2.5 goals on 2,399 of the 2,400 played matches.
- **Asian handicap**: 1xBet does not quote the ±0.5 lines (the same bet as a 1X2 win), so the main line is never ±0.5: where -0.5 would be the balanced line, the file usually gives -0.25 or -0.75 instead.
- **Pinnacle's line**: the main line above whenever Pinnacle priced it at that moment, otherwise Pinnacle's own main line. The four `pinnacle_*_line` columns state it: check them before comparing Pinnacle with the other books.
- **Scores**: after 90 minutes plus added time, the score these markets settle on. Extra time and shoot-outs are in their own columns.
- **Times**: ISO 8601 UTC with the T and the Z. Kickoff is the scheduled one.

## How the file was checked

- Built from the raw price histories, then recalculated by a second, separate program and compared cell by cell: 273,600 cells, no difference.
- A set of prices (all outcomes of one market, opening or closing) is kept only when complete and plausible: no price at 1.01 or less, no margin outside -2 % to 15 %.
- Each closing set was compared with the median of the other books on the same line (at least three): 1 set (on 1 match) more than 10 points of no-vig probability away from that median was left empty.
- 2 older closing sets, last recorded more than 2 hours before kickoff and more than 5 points away from that median, were left empty too.
- 8 Asian handicap sets at the price of another line (checked against the same bookmaker's 1X2) were left empty.
- Final and half-time scores were cross-checked match by match with Pinnacle's settlement: 2,222 matches compared, 0 different.
- No opening after its closing, no duplicated match.

## Said plainly, before you pay

- **Pinnacle before January 2021** (155 matches): closing prices only, on the 1X2 and Over/Under. No opening, no Asian handicap. Its Over/Under is on Pinnacle's own main line on 111 of them.
- **Pinnacle, first weeks of January 2021**: no opening on 8 matches, already on sale when the price record starts.
- **Bet365 openings** are known on 100 % of the matches for the 1X2, 86.4 % for the Over/Under and 97.2 % for the Asian handicap. The rest is empty, not filled with a later price.
- **1xBet openings since August 2025**: from that date, the price history kept for 1xBet starts 7 days before kickoff. On 451 of the 500 matches since then, the 1xBet 1X2 opening is its price 7 days before the match, not its first price (455 for the Over/Under, 446 for the Asian handicap). The time column shows it.
- **Betfair Exchange odds are net of a 5 % commission.** The price on the exchange itself is 1 + (odds - 1) / 0.95: 2.90 in this file is 3.00 on Betfair.
- **Betfair Exchange**: closing prices only. Its first prices on a new market are placeholders or come from an empty market, so openings are not kept. Closing empty on 37 matches: the last recorded change was more than 2 hours before kickoff, and an exchange price never stands still that long. On 2 more matches, one or two of the three markets are empty for the same reasons or an implausible margin.
- **Bet365, 1xBet, Unibet**: a closing set is empty when the bookmaker had no price on that line, had withdrawn it more than 2 hours before kickoff, when the record had stopped before the match, when its only recorded prices came after kickoff, or when it failed one of the checks above (53 sets out of 21,600).
- **Closing times differ by bookmaker** (median gap between the 1X2 closing price and kickoff): Pinnacle 1 min, Bet365 22 min, 1xBet 6 min, Betfair Exchange 6 min, Unibet 14 min. Compare the `_close_time_utc` columns before comparing closing prices across books.
- **Prices that stood still**: Bet365 and Unibet can leave a price unchanged for more than a day. The closing price was set more than 24 hours before kickoff on 13 / 27 / 2 matches for Bet365 (1X2 / Over-Under / Asian handicap) and 0 / 14 / 5 for Unibet. No later price was recorded.
- **First prices**: a bookmaker's first price is sometimes far from the others, and corrected within minutes or hours, Pinnacle included. It is kept as published.
- **Postponed matches**: `kickoff_utc` is when the match was played. Some openings were published for the first date, weeks or months earlier: the time columns show it.
- Pinnacle Asian handicap missing on 5 matches since January 2021 (April 1, 2023).
- Since January 2021, Pinnacle's closing is on its own line, not the common one, on 49 matches for the Over/Under and 5 for the Asian handicap (see the line columns).
- **Late starts**: 5 matches started late, with betting still open after the scheduled kickoff: the closing price was recorded up to 29 minutes after it. `kickoff_utc` stays the scheduled time.
- **Bournemouth - Luton** (ENG_PL-20232024-0279) was abandoned on December 16, 2023 and replayed in full on March 13, 2024: the prices are those of the replay.
- **2026/2027** runs to November 30, 2026. The monthly updates add the next matches.
- No corners, no cards, no player props, no live odds in this file. Pinnacle corners and cards odds are a separate file.

## Column dictionary

| Column | Meaning |
|---|---|
| `match_id` | Unique id: competition - season - number of the match in the season, in kickoff order. Same id in the corners & cards file. |
| `competition / season` | Competition and season (2024/2025 form, stays text in Excel). |
| `round / stage` | Matchday number, or the round name in play-offs and cups, and the stage. Stage in this file: Regular season. |
| `kickoff_utc` | Scheduled kickoff, ISO 8601 UTC (2024-10-26T19:00Z). Excel keeps it as text: never converted into a local date. |
| `home_team / away_team` | Team names, short forms such as "Newcastle Utd" or "Nottingham". |
| `ft_home / ft_away` | Score after 90 minutes plus added time: the score 1X2, handicap and total markets settle on. |
| `ht_home / ht_away` | Half-time score. |
| `aet_home / aet_away` | Score after extra time, cumulative. Empty when no extra time was played. |
| `pen_home / pen_away` | Penalty shoot-out score. Empty when there was no shoot-out. |
| `result` | Result after 90 minutes: H home win, D draw, A away win. |
| `status` | played. |
| `ou_line` | Over/Under goals main line shared by Bet365, 1xBet, Betfair Exchange and Unibet. |
| `ah_line_home` | Asian handicap main line of the HOME team, shared by the four books. Quarter lines averaged (0, -0.5 -> -0.25). |
| `pinnacle_ou_open_line / pinnacle_ou_close_line` | Pinnacle's Over/Under line at the opening / closing: ou_line whenever Pinnacle priced it, else Pinnacle's own main line. |
| `pinnacle_ah_open_line_home / pinnacle_ah_close_line_home` | Pinnacle's Asian handicap line (home team) at the opening / closing, same rule. |
| `{book}_1x2_{open|close}_{home|draw|away}` | Decimal odds of the 1X2: home win, draw, away win. |
| `{book}_ou_{open|close}_{over|under}` | Decimal odds of Over and Under the line. |
| `{book}_ah_{open|close}_{home|away}` | Decimal odds of the home side and the away side of the Asian handicap. |
| `{book}_{market}_{open|close}_time_utc` | Time the opening / closing price was recorded, ISO 8601 UTC. For a set of outcomes, the earliest opening and the latest closing time. |
| `{book}` | pinnacle, bet365, 1xbet, unibet (opening and closing), betfair_ex (closing only, net of a 5 % commission). |
| `empty cell` | No price known for that book, market and side on that match. Nothing is imputed, interpolated or averaged. |

## Monthly updates

This file runs through November 30, 2026. The monthly updates subscription adds the new matches month by month, starting with December 2026: same 114 columns, ready to append (drop duplicate match_id).

## License

Single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

A question, an invoice or a custom extract: contact@oliviersportsdata.com

Olivier Sports Data — From Chicken Area 🐔
