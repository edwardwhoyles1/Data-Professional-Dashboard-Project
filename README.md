## Data Professional Dashboard Project

## Project Overview

People entering the data field keep asking the same questions: *What do data roles pay? Which language should I learn? Is it hard to get in? Are people actually happy?*

This project cleans a messy, free-text survey export and builds a one-page dashboard that answers those questions at a glance. Every visual is cross-filterable, so a viewer can click a job title or country and see the whole page update.

**Goal:** Practice the full BI workflow, from raw Excel data to cleaned model to a dashboard a non-technical stakeholder can read in under a minute.

---

## Key Findings

| Question | What the data shows |
|---|---|
| **Who responded?** | 630 data professionals, average age **≈ 29.87**. The U.S. is the largest identified country, followed by India, the U.K., and Canada. |
| **Which roles pay the most?** | **Data Scientists** lead by a wide margin (≈ $88K average), followed by Data Architects (≈ $64K) and Data Engineers (≈ $61K). Data Analysts average ≈ $55K. |
| **Which language wins?** | **Python** is the most preferred language, roughly **4× more** than the next option (R). |
| **How hard is it to break in?** | About **32%** found it difficult or very difficult, vs. about **26%** who found it easy or very easy. The largest group (**42.7%**) said neither easy nor difficult. |
| **Are people happy?** | Satisfaction with **salary is 4.27 / 10**, noticeably lower than satisfaction with **work/life balance at 5.74 / 10**. |

---

## Dashboard Components

| Visual | Type | Purpose |
|---|---|---|
| Count of Survey Takers | KPI card | Total respondents (DAX measure) |
| Average Age | KPI card | Respondent demographics |
| Country of Survey Takers | Treemap | Geographic distribution |
| Average Salary by Job Title | Bar chart | Compare pay across roles |
| Favorite Programming Languages | Stacked column | Language popularity, split by job title |
| Difficulty to Break into Data | Donut chart | Sentiment distribution |
| Happiness with Salary | Gauge (0–10) | Average satisfaction score |
| Happiness with Work/Life Balance | Gauge (0–10) | Average satisfaction score |

---

## Skills Demonstrated

- **Data cleaning and transformation (Power Query / M):** parsing free-text survey answers into analysis-ready columns
- **Data modeling:** relationships between tables and an auto-generated date hierarchy
- **DAX:** custom measures with `CALCULATE`, `FILTER`, `ALLSELECTED`, and `COUNTA`
- **Data visualization and design:** choosing the right chart for each question, a consistent color palette, clear titles, and a clean one-page layout
- **Data storytelling:** turning 600+ rows into a handful of insights a decision-maker can act on

---

## Data Preparation (Power Query)

The raw export had several problems that would have broken the analysis. Key steps:

1. **Removed irrelevant and sensitive columns** (browser, OS, city, referrer, and others) to keep the model lean.
2. **Standardized job titles, industries, and countries** by splitting off trailing text in parentheses (e.g. `"Data Analyst (…)"` → `"Data Analyst"`).
3. **Cleaned the favorite-language field** by splitting on `:` so that "Other: …" entries group into one category.
4. **Converted salary bands into a numeric value.** Salaries were text ranges like `"40-50k"`. I stripped the `k`, split each band into its lower and upper bound, and took the **midpoint** as the average salary. The open-ended top band (`"225k+"`) is treated as **$225K**, which is a documented assumption.
5. **Set correct data types** (dates, times, integers, text) across all columns.

---

## Data Model and DAX

**Table:** `Data Professional Survey`, one row per respondent, keyed on `Unique ID`.

```DAX
Count of Unique ID total =
CALCULATE(
    COUNTA('Data Professional Survey'[Unique ID]),
    ALLSELECTED('Data Professional Survey'[Unique ID])
)
```

Average age, average happiness scores, and average salary use Power BI's built-in aggregations on the cleaned columns.

---

## 🚀 How to Use This Project

1. Clone or download this repo.
2. Open **`data_professional_survey_dashboard.pbit`** in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. When prompted, point the template at your local copy of the survey Excel file (`Power BI - Final Project.xlsx`).
4. Click **Load**. The dashboard rebuilds with the full cleaning pipeline applied.

> The `.pbit` is a template, so it contains the report design, data model, and queries but **not the underlying data**.

---

## 📁 Repository Structure

```
├── README.md
├── data_professional_survey_dashboard.pbit   # Power BI template
└── images/
    └── dashboard-snapshot.png                # Dashboard preview
```

---

## Data Source

This project uses responses from a survey of data professionals conducted by **Alex the Analyst**, covering job title, salary range, favorite programming language, job satisfaction, and demographics. Dataset: [[link to their GitHub](https://github.com/their-username/their-repo)](https://github.com/AlexTheAnalyst/Power-BI/blob/main/Power%20BI%20-%20Final%20Project.xlsx)
