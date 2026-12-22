# Internship Scam Analysis

A student-focused data analysis project examining reported internship, recruitment, and related fraud patterns. The project combines a curated case dataset, Excel analysis workbook, Python/Jupyter analysis, and an interactive HTML dashboard.

> **Scope and interpretation:** This is a descriptive case-study project, not a representative survey and not a trained machine-learning fraud detector. The dataset contains 24 selected records, including documented victim cases, police cases, institutional advisories, case studies, and one illustrative example. Results describe only the records collected for this project.

## Project objectives

- Examine the types of internship and recruitment-related fraud represented in the collected records.
- Identify commonly documented warning signs, such as upfront fee requests, impersonation, and informal contact channels.
- Compare scam families, contact channels, locations, and reported amounts where information is available.
- Translate the findings into practical verification and safety recommendations for students.

## Repository contents

| File | Purpose |
|---|---|
| [Internship_scam_analysis.ipynb](./Internship_scam_analysis.ipynb) | Python notebook for data checks, descriptive analysis, visualisations, and findings. |
| [internship_scam_dataset_raw.xlsx](./internship_scam_dataset_raw.xlsx) | Source workbook containing the collected case records and supporting reference sheets. |
| [cases_clean.csv](./cases_clean.csv) | Cleaned case-level dataset used for analysis. |
| [internship_scam_analysis.xlsx](./internship_scam_analysis.xlsx) | Analysis workbook with summary tables, cleaned cases, red-flag profiles, channel analysis, references, and a data dictionary. |
| [internship_scam_dashboard.html](./internship_scam_dashboard.html) | Interactive browser dashboard summarising selected findings. |
| [requirements.txt](./requirements.txt) | Python packages required to run the notebook. |
| [.gitignore](./.gitignore) | Excludes generated outputs and temporary files from version control. |

## Tools and technologies

- Python
- Jupyter Notebook
- pandas and NumPy
- Matplotlib
- Excel
- HTML and Plotly (dashboard)

## How to run the analysis

1. Download or clone this repository.
2. Install Python 3.10 or later.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `Internship_scam_analysis.ipynb` in Jupyter Notebook or JupyterLab.
5. Keep the notebook and `internship_scam_analysis.xlsx` in the same folder.
6. Run all cells from top to bottom.

The notebook creates `charts/`, `dashboard/`, and `exports/` folders for generated outputs.

## Dashboard

Open [internship_scam_dashboard.html](./internship_scam_dashboard.html) in a modern web browser. The dashboard loads Plotly from a public CDN, so an internet connection is required for its interactive charts.

## Key analysis areas

- Case counts by scam family and country
- Recorded contact channels
- Frequency of documented red flags
- Red-flag profiles by scam family
- Reported money amounts, retained in their original currencies
- Timeline of dated cases and institutional advisories
- Descriptive coverage of a simple top-three red-flag screen

## Important limitations

- The dataset is small and selected; it must not be used to estimate the prevalence of scams in the wider population.
- The records are not all the same evidence type. Advisories, case studies, police cases, and victim reports are distinguished in the source data.
- Some records concern broader recruitment or cyber-fraud risks rather than a conventional internship scam. Check each record's `scam_type`, `evidence_type`, and notes before drawing conclusions.
- Missing values are not assumed to be zero. A zero red-flag value means the source did not document that indicator; it does not prove the indicator was absent.
- Reported amounts remain in their original currencies and should not be directly compared across currencies.
- The top-three red-flag screen's reported coverage is descriptive only. It is **not** accuracy, precision, recall, or validated real-world detection performance. There is no verified non-scam comparison group or independent test set.
- This project does not provide legal advice or verify the current status of any named organisation. Verify offers independently through official channels.

## Student safety checklist

- Do not pay a recruiter to receive an internship, offer letter, interview, or certificate.
- Verify the organisation using contact details found independently on its official website.
- Confirm the role, responsibilities, supervisor, and selection process through an official channel.
- Do not share passwords, one-time passcodes, banking details, or sensitive identity documents with unverified contacts.
- Keep relevant messages and payment records and report suspected cyber fraud through official government channels.

---

**Project:** Internship Scam Analysis  
**Repository focus:** This repository contains only the Internship Scam Analysis project. A separate EdTech Market Analysis project will be maintained in a different repository.
