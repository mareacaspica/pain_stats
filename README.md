# The diseases that don’t kill us but quietly steal our lives

A static GitHub Pages dashboard built from the supplied IHME GBD 2023 CSV.

## What this export contains

- Measure: YLDs (Years Lived with Disability)
- Location: Global
- Cause: All causes
- Years: 1990–2023
- Sex: Male, Female, Both
- Age: All ages, Age-standardized
- Metric: Number and Rate

Because the file contains only **all causes**, this version shows the big non-fatal burden trend, not individual diseases.

## Run locally

Unzip the folder and run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

You can also try opening `index.html` directly, but a local server is safer because the dashboard loads `data/data.json`.

## Deploy on GitHub Pages

1. Create a new GitHub repository.
2. Upload all files in this folder to the repository root.
3. Go to Settings → Pages.
4. Choose `Deploy from a branch`.
5. Select `main` and `/root`.
6. Save.

## Recommended next dataset

To make the story disease-specific, export selected Level 3 causes with:

- Location: Global
- Sex: Both
- Age: Age-standardized
- Metric: Rate
- Years: 1990 and 2023, then later all years for a short list
- Measures: YLDs, Deaths, DALYs, Prevalence

Good causes: low back pain, migraine, depressive disorders, anxiety disorders, osteoarthritis, diabetes mellitus, chronic kidney disease, COPD, hearing loss, vision loss, dementia.
