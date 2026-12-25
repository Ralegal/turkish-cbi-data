# Changelog

Each release is a new version under the concept DOI
[10.5281/zenodo.24372293](https://doi.org/10.5281/zenodo.24372293). A fuller
note for each release is in [`releases/`](releases/). Releases before 1.4.3 are
described in the commit history.

## 1.4.4 (25 December 2026)

Patch release. The observed processing times are revised; no other figure
changed and no file changed shape.

- `data/processing-times.json` gives the end-to-end range, from the completed
  investment to the citizenship decision, as 26 to 35 weeks, about 6 to 8
  months. It was 16 to 42 weeks, about 4 to 10 months.
- Investment to certificate of conformity is 4 to 6 weeks (was 2 to 8), with
  `queryAfter` at 9 (was 12). Filing to decision is 20 to 25 weeks (was 12 to
  30), with `queryAfter` at 36 (was 43). The residence permit stage stays at 2
  to 4 weeks, with `queryAfter` at 6.
- `asOf` and `decidedOn` in that file are 25 December 2026. The figures remain
  RA Legal's observations, not official ones.

Release note: [`releases/2026-12-25-1.4.4.md`](releases/2026-12-25-1.4.4.md).

## 1.4.3 (30 November 2026)

Patch release. No figure changed and no file changed shape.

- `data/sources.json` registers 26 more sources, the ones the statistics
  tracker and open data page on ralegal.com.tr already cited: Presidential
  Decisions 418 and 7938, Laws 7579 and 7584, the TKGM guide to the Regulation
  in three versions, four TKGM announcements and tariffs, the SPK 2026
  valuation fee tariff, Your Key Türkiye, the Interior Ministry statements of
  4 August and 21 September 2026, the Göç İdaresi announcement of 16 May 2022,
  and the statements and secondary reports that reached the public through a
  named outlet. The index now has 64 entries.
- `datasetSourceMap` names the new entries behind `data/statistics.json` and
  the TKGM 2026 tariff behind the land registry charge in
  `data/government-costs.csv`.
- The firm's name is written RA Legal in the maintainer, citeAs and publisher
  fields of every data file and in the citation metadata.

Release note: [`releases/2026-11-30-1.4.3.md`](releases/2026-11-30-1.4.3.md).
