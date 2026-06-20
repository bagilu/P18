# P18 Research Record Archive

This repository contains a plain GitHub Pages archive of 120 AI-interaction records for the P18 study.

## Structure

```text
index.html                 Main index and summary tables
records/R001-R002.html     Paired record pages, two records per file
records/R003-R004.html
...
records/R119-R120.html
data/records.csv           Machine-readable data
data/records.json          Machine-readable data
data/data_quality_notes.json  Conversion notes, if applicable
```

## Design rationale

The site intentionally uses a simple table-based layout with Courier New. Each HTML file contains two records to reduce the number of files while keeping records separately linkable through anchors such as `records/R001-R002.html#R001`.

## Suggested archival workflow

Use GitHub for maintenance and GitHub Pages browsing. When the submission version is stable, create a GitHub Release and archive that release through Zenodo to obtain a DOI.
