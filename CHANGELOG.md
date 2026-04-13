# CHANGELOG

All notable changes to TephraRoute are documented here.

---

## [2.4.1] - 2026-03-29

- Fixed a race condition in the SIGMET correlation engine that was causing duplicate alerts when two advisory windows overlapped by less than 15 minutes (#1337)
- Patched the aerosol optical depth ingestion pipeline — turns out the MODIS Terra feed changed their timestamp format sometime in February and nobody told anyone
- Minor fixes

---

## [2.4.0] - 2026-02-11

- Added county-level ash accumulation forecasting out to 72 hours, using the updated HYSPLIT ensemble weights we've been testing since Q4 (#892)
- Adjusters can now export pre-staging zone recommendations directly to a PDF with field team capacity fields baked in — requested by basically everyone in the Oregon pilot
- Reworked the wind model ingestion scheduler to pull GFS 0.25° updates on a tighter cycle; plume trajectory refresh is noticeably snappier as a result
- Performance improvements

---

## [2.3.2] - 2025-11-04

- Emergency patch for the Sentinel-5P aerosol feed parser — the UV aerosol index scaling changed in the October ESA data release and was throwing off plume boundary estimates by a significant margin (#441)
- Tightened the fallback logic so the UI doesn't silently display stale ash extent polygons when the primary satellite feed drops; there's now a visible staleness warning with a timestamp

---

## [2.3.0] - 2025-08-19

- Launched the SIGMET auto-correlation feature: TephraRoute now maps active volcanic ash advisories from the Washington VAAC feed against current plume trajectory outputs and flags conflicts in the flight planner view
- Overhauled the county boundary rendering layer — the old approach was doing too many redraws on zoom and it was embarrassing on anything slower than a M1 MacBook
- Added basic user preferences (default zoom region, unit system, alert thresholds) because I was tired of getting emails about it