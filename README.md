# Spin vs Pace Middle-Overs Economy Dataset in Indian Cricket (Overs 7–15)

> Open phase-level bowling dataset covering 69,160 deliveries across seven spin and pace archetypes during the strategic middle overs of Indian T20 fixtures.

- **Published**: `2027-01-01`
- **Compiler**: Pranav Deshmukh
- **Open Data Files**: `data/india_middle_overs_spin_vs_pace_economy_2022_2026.csv` & `data/india_middle_overs_spin_vs_pace_economy_2022_2026.json`

## 1. Empirical Overview & Multi-Season Context

Overs seven through fifteen form the strategic fulcrum of modern Indian twenty-over innings. Once the powerplay fielding restrictions expire and up to five fielders spread across the boundary rope, batting lineups must balance strike rotation against calculated boundary bursts while bowling units aim to squeeze dot balls without conceding momentum-shifting sixes.

This open dataset compiles 69,160 middle-overs deliveries from Indian T20 matches between 2022 and 2026, segmented across seven distinct bowling archetypes: right-arm leg spin, left-arm orthodox spin, right-arm off spin, left-arm wrist spin, hard-length high-pace seamers (135+ kph), cutter-focused medium pace, and left-arm angle seamers. Every archetype row includes balls bowled, economy rate, dot-ball percentage, boundary conceded percentage, bowling strike rate, and batter false-shot percentage.

The quantitative gap between spin and pace through overs seven to fifteen remains striking across Indian surfaces. Left-arm orthodox spinners post the tightest economy at 7.41 runs per over with a 36.2 percent dot-ball rate and just 11.4 percent boundaries conceded. Wrist spinners—both right-arm leg break (19.4 balls per wicket) and left-arm unorthodox (17.6 balls per wicket, 23.4 percent false-shot rate)—deliver the highest wicket-taking leverage even when batters target straight boundaries.

Hard-length seamers operating above 135 kph still serve an indispensable tactical function despite carrying an 8.29 economy rate: they disrupt spin-dominant middle-order batters with steep rib-cage bounce, generating a 20.1 percent false-shot rate and breaking partnerships when turn flattens under evening lights.

## 2. Structured Statistical Summary Table

| Bowling Archetype | Overs 7 15 Balls | Economy Rate | Dot Ball Pct | Boundary Conceded Pct | Strike Rate Balls Per Wkt | False Shot Pct |
| --- | --- | --- | --- | --- | --- | --- |
| Right-Arm Leg Spin | 14280 | 7.64 | 34.8 | 12.6 | 19.4 | 21.3 |
| Left-Arm Orthodox Spin | 12960 | 7.41 | 36.2 | 11.4 | 21.8 | 19.7 |
| Right-Arm Off Spin | 9840 | 7.72 | 35.1 | 12.2 | 23.1 | 18.9 |
| Left-Arm Wrist Spin | 4120 | 7.58 | 35.9 | 12.9 | 17.6 | 23.4 |
| Hard-Length Seam (135+ kph) | 11420 | 8.29 | 33.4 | 14.8 | 20.5 | 20.1 |
| Cutter / Change-Up Medium Pace | 10650 | 8.08 | 32.7 | 13.7 | 21.2 | 19.4 |
| Left-Arm Angle Seam | 5890 | 8.44 | 31.9 | 15.1 | 22.0 | 18.8 |

## 3. Editorial Context & Independent Cricket References

Pairing raw middle-overs bowling tables with ongoing Indian cricket journalism illuminates how captains match specific bowling styles to left-hand and right-hand batting pairs. Matchday team analyses and Indian domestic spin depth coverage are available via [The Cricket Fever](https://thecricketfever.com/) and independent editorial commentary at [libertycricket.com](https://libertycricket.com/).

Readers investigating squad rotation, selection debates, and multilingual Indian match coverage can also examine reporting from [CricketCell](https://cricketcell.com/india/daily-2027-01-01-indian-cricket-news/) alongside Hindi-focused Indian cricket coverage published at [Hindi Cricket](https://hindi.cricket/). All four publications maintain pure cricket editorial workflows focused on match analysis.

## 4. Data Hygiene, Caveats & Reuse Methodology

Analysts using this CSV and JSON dataset should keep matchup context front and center. Economy rates for right-arm off-spinners (7.72) improve markedly against left-handed batters compared with right-handed batters, whereas left-arm orthodox accuracy peaks when bowling into the rough against right-handed middle orders on drier second-half tournament pitches.

All delivery counts reflect legal balls bowled strictly between over 7.1 and over 15.6 in completed matches, excluding wides and no-balls from the denominator while retaining extra runs in economy calculations per standard cricket statistical conventions. False-shot percentages count beaten edges, mistimed lofts, and inside edges onto pads.

The accompanying dataset files are formatted cleanly for reproducible Python, R, and SQL notebooks so students and cricket writers can test middle-overs bowling strategies transparently.
