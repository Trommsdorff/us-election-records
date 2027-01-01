# U.S. Election Records — PolitiFinder

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20768539.svg)](https://doi.org/10.5281/zenodo.20768539)

A small, tidy file of the most striking records in American election history:
biggest landslides, closest races, most votes, the presidents who won while losing
the popular vote, the youngest and oldest senators, and more — across President,
U.S. Senate, U.S. House, and Governor.

Compiled by [PolitiFinder](https://politifinder.com) (137 Finder LLC). Licensed
**CC BY 4.0** — free to use, including commercially, with attribution.

## At a glance

| | |
|---|---|
| **File** | `politifinder_election_records.csv` (+ `.json`) |
| **Rows** | 115 (one per record entry, ~12 record categories) |
| **Version** | 1.0.5 · data current as of 2027-01-01 |
| **License** | CC BY 4.0 |
| **Landing page** | https://politifinder.com/data |

This file is the public "greatest hits" already shown on PolitiFinder's
[records & rankings](https://politifinder.com/rankings) pages, packaged for reuse.
Every record reconciles to its live ranking page. It contains **names and public
URLs only** — no internal identifiers and no underlying race-by-race data.

## Records included

Presidents who won while losing the popular vote · biggest presidential landslides ·
closest presidential elections · most popular votes in one election · highest
popular-vote percentage · most electoral votes in one election · closest U.S.
Senate / House / Governor elections · strongest third-party & independent runs ·
youngest and oldest U.S. senators · most career popular votes (named-candidate basis).

## Columns

| field | type | description |
|---|---|---|
| `record` | string | the record category, e.g. "Biggest presidential landslides" |
| `rank` | integer | 1..N within that record |
| `subject` | string | candidate name or election (display text) |
| `detail` | string | short context, e.g. "def. James M. Cox" or "Minnesota · def. Norm Coleman" |
| `metric` | string | what is measured, e.g. "popular-vote margin (pts)" |
| `value` | number | the figure |
| `unit` | string | points / votes / % / electoral votes / years |
| `year` | integer | election year (blank for career records) |
| `office` | enum | President / U.S. Senate / U.S. House / Governor |
| `url` | uri | the public PolitiFinder page for that record or candidate |

## Note on career records

Career totals count a person **only as the named candidate**; running-mate (vice-
presidential) ticket votes are **excluded**. There are no grand totals and no party
sums in this file.

## Sources

Records are derived from PolitiFinder's compilation of official U.S. election
results: the FEC and the Clerk of the U.S. House (federal, 1976+), the MIT Election
Data and Science Lab, the Constituency-Level Elections Archive (historical
Senate/House), official state canvasses (governors), and official/public returns
(ICPSR; *A New Nation Votes*) with electoral votes from the National Archives. See
https://politifinder.com/methodology and `NOTICE.md`.

## How to cite

PolitiFinder. (2027). *U.S. Election Records* (Version 1.0.5) [Data set]. 137 Finder
LLC. https://politifinder.com/data

Attribution (CC BY 4.0):

> Data source: U.S. Election Records by PolitiFinder (politifinder.com), licensed
> under CC BY 4.0.

## Changelog

- **1.0.5 (2027-01-01):** Two record lists changed; the other eleven are identical to
  1.0.4. "Strongest third-party / independent runs" #5, the Progressive run of 1924,
  now reads Robert M. La Follette, 4,822,856 votes. The Clerk of the House's
  statistics of that election and the National Archives both print that total; 1.0.4
  had 4,831,706. His page is now https://politifinder.com/p/robert-m-la-follette (the
  address in 1.0.4 redirects to it). "Youngest U.S. senators ever elected" now counts
  the Wisconsin special election of 1925: Robert M. La Follette Jr., elected at 30,
  enters at #3, so Edward M. Kennedy and Don Nickles are one place lower and
  Russell B. Long leaves the top five.
- **1.0.4 (2026-11-27):** Two record lists changed; the other eleven are identical to
  1.0.3, and no record moved. "Closest U.S. House elections" #5 (Indiana 1960, 12
  votes) now names its winner George O. Chambers, the name on his profile since the
  two men stored as one were separated; 1.0.3 printed "William E Chambers".
  "Highest popular-vote percentage": Herbert Hoover (1928) and Andrew Jackson (1828)
  read 58 and 56 in both files; the CSV printed 58.0 and 56.0, which a JSON reader
  reads as 58 and 56. Same figures, now printed alike.
- **1.0.3 (2026-11-19):** One record list changed; the other twelve are identical to
  1.0.2. "Strongest third-party / independent runs": Horace Greeley (1872) leaves the
  list. He was the Liberal Republican nominee and the Democratic convention also
  nominated him, so PolitiFinder now counts him as the Democratic nominee, as it counts
  any major party's nominee carried on another line. Jo Jorgensen (2020) moves to 9th and
  Jill Stein (2016, 1,457,218 votes) enters at 10th. PolitiFinder also added the
  third-party and independent presidential candidates of 1920-2020 with at least 400,000
  votes that it had not recorded, from the Clerk of the House's election statistics and
  the FEC's Federal Elections reports; none of them reaches this top 10.
- **1.0.2 (2026-11-06):** Four record lists changed; the other nine are identical
  to 1.0.1. The three all-time closest lists (U.S. House, U.S. Senate, governor) are
  now ranked by the exact vote margin, winner's votes minus runner-up's, with ties
  broken by the gap in vote share; their `metric` is now "vote margin (votes)" and
  `value` is that vote count. In 1.0.1 they were ranked by the share gap rounded to
  two decimals, so races decided by 4 and by 12 votes both read 0.00 and their order
  was arbitrary. Closest House now runs Indiana 1984 (4 votes), Iowa 2020 (6),
  Indiana 1930 (9), Wisconsin 1944 (11), Indiana 1960 (12); Ohio 1900, Colorado 1952
  and Illinois 1930 enter, Missouri 1990, Illinois 1922 and Indiana 1986 leave.
  Closest Senate: New Hampshire 1974 (2 votes), Nevada 1964 (48), North Dakota 1974
  (186), Minnesota 2008 (312); Delaware 1922, South Dakota 2002, Utah 1922, South
  Dakota 1962 and Nevada 1974 enter, Iowa 1924, Washington 2000, Missouri 1944,
  Florida 2018 and New Hampshire 2016 leave. Closest governor: Kansas 1912 (29 votes)
  is now first, ahead of Maine 1840 (67), New Hampshire 1856 (88) and Minnesota 1962
  (91); New Hampshire 1856 and 1890, Connecticut 1871 and Wisconsin 1857 and 1855
  enter, Kansas 1940, Michigan 1950, New York 1850 and 1854 and Maryland 1919 leave.
  "Strongest third-party / independent runs" now includes Gary Johnson (2016,
  4,489,341 votes) and Jo Jorgensen (2020, 1,865,535 votes), from the FEC-official
  third-party totals for 2004–2024 that PolitiFinder added after 1.0.1; Strom
  Thurmond (1948) and James B. Weaver (1892) drop out of the top 10 by raw vote
  count. No 2026 results: they enter as each state certifies.
- **1.0.1:** Version bump on Zenodo only (1.0.0's record was tombstoned and
  reissued); file contents unchanged from 1.0.0.
- **1.0.0 (2026-06-19):** Initial release.

## License

CC BY 4.0 (see `LICENSE.txt`). The underlying figures are public facts; PolitiFinder
claims rights only in the selection and arrangement of these records.
