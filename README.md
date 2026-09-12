# Multi-City Data Integration Pipeline (Chicago + NYC)

A bronze → silver → gold data pipeline that integrates Chicago business-license data
(CSV) and NYC building-permit data (JSON) into a clean analytical layer using **Python +
DuckDB**, with data-quality validation, principled date imputation, a geospatial analysis,
and business KPIs.

## Context and attribution

This is my solution to Homework 3 for **ECBS5294, Introduction to Data Science: Working
with Data** (Central European University). The assignment starter notebook and data pack
are the instructor's and are publicly available in the course repository:
https://github.com/earino/ECBS5294

I am publishing my solution as a portfolio piece. The sections below lay out explicitly what
was provided as scaffolding versus what I built on top of it.

## Contribution beyond the provided scaffolding

- **Caught a data-quality issue the assignment did not ask for.** I wrote an additional
  validation that surfaced 247 Chicago records with missing or logically inconsistent
  license dates (a null start or expiration date, a start date after the expiration date,
  or a date beyond a plausible horizon, including one `9999-01-01` sentinel).
- **Imputed rather than dropped, with traceability.** Instead of deleting the bad rows, I
  imputed `license_start_date` from `date_issued` and set `expiration_date` to start + 2
  years, justified by Chicago Municipal Code Section 4-4-021 (two-year license term). I
  added boolean audit-flag columns (`imputed_license_start_date`, `imputed_expiration_date`)
  so every change is traceable, and ran a follow-up pass for the rows where the imputed
  start date still post-dated expiration.
- **Geospatial analysis with the DuckDB spatial extension.** Used `ST_Point` and
  `ST_Distance_Spheroid` to compute each record's distance from the respective city center
  and compare the share of licenses/permits within 5 km and 10 km, going beyond the
  assignment's requirements.
- **Post-submission correction to the geospatial KPI.** Validated `ST_Distance_Spheroid`
  against a known landmark distance (Chicago City Hall to O'Hare, about 25 km) and found the
  points were being passed in (longitude, latitude) order where DuckDB's spheroid functions
  expect (latitude, longitude). Corrected the axis order and republished the figures
  (Chicago: 32% of licenses within 5 km of City Hall, 61% within 10 km; NYC: 17% and 44%).
  The direction of the finding was unchanged. A sanity-check assertion now guards the axis
  order.
- **Authored KPIs 2 through 7**, the data dictionary, and the stakeholder note.

## Provided as course scaffolding (not my work)

The setup cell, the bronze layer, the silver-table skeleton, validations 1 through 3, and
the KPI 1 example were provided in the starter notebook. They are retained so the pipeline
runs end to end.

## Stack

Python, pandas, DuckDB (with the spatial extension). No warehouse required; DuckDB runs
in-memory. Built and tested with Python 3.13.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook data_integration_pipeline.ipynb   # then Kernel → Restart & Run All
```

The DuckDB spatial extension is installed at runtime on first execution (needs internet).
Input data is bundled in `data/`.

## Data sources

- Chicago Business Licenses — City of Chicago Open Data (public).
- NYC DOB Permit Issuance — NYC Open Data (public).

Both files are bundled here for reproducibility and originate from the public course data
pack linked above.
