# Lab 8: Profile and join check (Task 8)

**Team project:** [data-integration-projekt](https://github.com/chaymaeloukili/data-integration-projekt), topic: cinema visits in Germany (2001–2025)

## Links

- Join check and profile: [PR #63](https://github.com/chaymaeloukili/data-integration-projekt/pull/63) (closes issue #60)
- Notebook: [`notebooks/combined/combined_dataset.ipynb`](https://github.com/chaymaeloukili/data-integration-projekt/blob/main/notebooks/combined/combined_dataset.ipynb)
- Script: [`scripts/combined_dataset.py`](https://github.com/chaymaeloukili/data-integration-projekt/blob/main/scripts/combined_dataset.py)
- Dataset: [`data/processed/combined_dataset.csv`](https://github.com/chaymaeloukili/data-integration-projekt/blob/main/data/processed/combined_dataset.csv)
- My earlier pull requests: [#37](https://github.com/chaymaeloukili/data-integration-projekt/pull/37) (Q6 cleaning), [#44](https://github.com/chaymaeloukili/data-integration-projekt/pull/44) (Q6 data dictionary), [#50](https://github.com/chaymaeloukili/data-integration-projekt/pull/50) (timeline checks)
- My reviews: [#55](https://github.com/chaymaeloukili/data-integration-projekt/pull/55), [#57](https://github.com/chaymaeloukili/data-integration-projekt/pull/57), [#59](https://github.com/chaymaeloukili/data-integration-projekt/pull/59)

## Join check

Key: `year`. Every merge uses `validate="one_to_one"`, `indicator=True` and `how="outer"`.

| Join | Both | Only left | Only right |
|---|---|---|---|
| Q3 tickets + Q6 population | 25 | 0 | 0 |
| + FFA price | 25 | 0 | 0 |
| + FFA reason (timeline) | 25 | 0 | 0 |
| + number of clues (timeline) | 25 | 0 | 0 |

The timeline has several rows per year, so it was turned into one row per year before the join.

## Profile

One row is one year in Germany. 25 rows × 12 columns, 2001–2025, 0 missing values. Tickets per person range from 0.46 (2020, cinemas closed during Covid-19) to 2.16 (2001, record year).

## Pitches for the World Café

- **D · Integration:** We joined four sources on `year` and checked every join. Number: 25 of 25 years match in all four joins. Problem: the timeline has several rows per year and had to be turned into one row per year first.
- **E · Dataset:** One row is one year, 25 × 12, 0 missing values. Number: 2.16 tickets per person in 2001, 0.46 in 2020. Problem: the census corrections in 2011 and 2022 change the population, not the tickets.

## Research question (UF 5)

**How did cinema attendance change before and after the launch of Netflix and Amazon Prime Video in Germany (2014)?** The COVID-19 years (2020 onwards) are excluded.

- Notebook: [`notebooks/combined/uf5_streaming_launch.ipynb`](https://github.com/chaymaeloukili/data-integration-projekt/blob/main/notebooks/combined/uf5_streaming_launch.ipynb), [PR #72](https://github.com/chaymaeloukili/data-integration-projekt/pull/72) (closes issue #71)
- Method: `groupby()` on two periods, 2001–2013 and 2014–2019, with the mean, minimum and maximum of tickets per person and the mean ticket price.

| Period | Years | Visits per person (mean) | Min | Max | Ticket price (mean) |
|---|---|---|---|---|---|
| Before (2001–2013) | 13 | 1.72 | 1.52 | 2.16 | 6.44 € |
| After (2014–2019) | 6 | 1.47 | 1.27 | 1.69 | 8.45 € |

**Result:** After 2014 there were on average 15 % fewer cinema visits per person (1.47 instead of 1.72). The decline had already started before 2014, and ticket prices rose at the same time, so the data does not show that streaming caused it.

![UF 5 chart](https://github.com/chaymaeloukili/data-integration-projekt/blob/main/notebooks/combined/uf5_streaming_launch.png?raw=true)
