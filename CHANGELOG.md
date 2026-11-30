# Changelog

Each release is a new version under the concept DOI
[10.5281/zenodo.24372293](https://doi.org/10.5281/zenodo.24372293). A fuller
note for each release is in [`releases/`](releases/). Releases before 1.4.3 are
described in the commit history.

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
