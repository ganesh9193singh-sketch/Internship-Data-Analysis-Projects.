# Internship Scam Analysis

A student-focused data analysis project examining reported internship, recruitment, and related fraud patterns. It includes a curated dataset, Excel analysis workbook, Python/Jupyter analysis, and an interactive HTML dashboard.

> **Scope:** This is a descriptive case-study project, not a representative survey or a trained machine-learning fraud detector. The dataset contains 24 selected records from different evidence types, including documented victim cases, police cases, institutional advisories, case studies, and one illustrative example. Findings describe only the records collected for this project.

## Open the interactive dashboard

**[Open the dashboard preview in your browser](https://htmlpreview.github.io/?https://raw.githubusercontent.com/ganesh9193singh-sketch/Internship-Data-Analysis-Projects./main/dashboard/index.html)**

The preview opens the HTML page rather than displaying its source. The charts use Plotly from a public CDN, so an internet connection is required.

**GitHub Pages:** The repository's Pages site still needs to be enabled once by the repository owner. Open **Settings → Pages → Build and deployment → Source**, select **GitHub Actions**, and save. Then open the Actions tab and rerun **Deploy interactive dashboard to GitHub Pages**. The permanent site will be available at:

<https://ganesh9193singh-sketch.github.io/Internship-Data-Analysis-Projects./>

## Project folder structure

```
Internship-Data-Analysis-Projects/
│
├── dashboard/
│   └── index.html
│
├── data/
│   ├── raw/
│   │   └── internship_scam_dataset_raw.xlsx
│   └── processed/
│       └── cases_clean.csv
│
├── notebooks/
│   └── Internship_scam_analysis.ipynb
│
├── reports/
│   ├── internship_scam_analysis.xlsx
│   └── generated/              # Created when the notebook runs
│       ├── charts/
│       ├── dashboard_preview/
│       └── exports/
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Project objectives

- Examine internship and recruitment-related fraud patterns in the collected records.
- Identify documented warning signs such as upfront fee requests, impersonation, and informal contact channels.
- Compare scam families, contact channels, locations, and reported amounts where information is available.
- Present practical verification and safety recommendations for students.

## Files and folders

| Folder / file | Purpose |
|---|---|
| [Dashboard](./dashboard/index.html) | Interactive visual summary of selected findings. |
| [Notebook](./notebooks/Internship_scam_analysis.ipynb) | Python analysis, data checks, visualisations, and findings. |
| [Raw data](./data/raw/internship_scam_dataset_raw.xlsx) | Original collected case records and supporting reference sheets. |
| [Processed data](./data/processed/cases_clean.csv) | Cleaned case-level dataset used in the analysis. |
| [Excel report](./reports/internship_scam_analysis.xlsx) | Summary tables, cleaned cases, red-flag profiles, channel analysis, references, and data dictionary. |
| [Requirements](./requirements.txt) | Python packages needed to run the notebook. |

## Tools and technologies

- Python, Jupyter Notebook
- pandas, NumPy, Matplotlib
- Microsoft Excel
- HTML and Plotly

## Run the notebook

1. Download or clone this repository.
2. Install Python 3.10 or later.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `notebooks/Internship_scam_analysis.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the notebook cells from top to bottom.

The notebook reads the analysis workbook from `reports/internship_scam_analysis.xlsx`. The raw source workbook and cleaned CSV are also provided separately in `data/raw/` and `data/processed/`. Generated charts and exports are saved under `reports/generated/` and are excluded from version control.

## Key analysis areas

- Case counts by scam family and country
- Recorded contact channels
- Frequency of documented red flags
- Red-flag profiles by scam family
- Reported money amounts, retained in their original currencies
- Timeline of dated cases and institutional advisories
- Descriptive coverage of a simple top-three red-flag screen

## Important limitations

- The dataset is small and selected; it cannot estimate scam prevalence in the wider population.
- Records represent different evidence types. Advisories, case studies, police cases, and victim reports should not be treated as equivalent.
- Some records concern broader recruitment or cyber-fraud risks rather than a conventional internship scam.
- Missing values are not assumed to be zero. A zero red-flag value means the source did not document that indicator; it does not prove the indicator was absent.
- Reported amounts remain in their original currencies and should not be directly compared across currencies.
- The top-three red-flag screen is descriptive only. It is not accuracy, precision, recall, or validated real-world detection performance.
- This project does not provide legal advice or verify the current status of any named organisation. Verify offers independently through official channels.

## Student safety checklist

- Do not pay a recruiter to receive an internship, offer letter, interview, or certificate.
- Verify an organisation using contact details found independently on its official website.
- Confirm the role, responsibilities, supervisor, and selection process through an official channel.
- Do not share passwords, one-time passcodes, banking details, or sensitive identity documents with unverified contacts.
- Keep relevant messages and payment records and report suspected cyber fraud through official government channels.

---

**Repository focus:** This repository contains only the Internship Scam Analysis project. The EdTech Market Analysis project will be maintained separately.
