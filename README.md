# Indian Bike Sales Analysis

![Project](https://img.shields.io/badge/Project-Indian%20Bike%20Sales%20Analysis-8A2BE2)
![Level](https://img.shields.io/badge/Level-Beginner-blue)
![Tools](https://img.shields.io/badge/Tools-Excel%20%7C%20Power%20BI-green)
![Status](https://img.shields.io/badge/Status-Portfolio%20Project-orange)

A beginner-level data analytics portfolio project focused on exploring **Indian bike sales patterns** using Microsoft Excel and Power BI. The repository contains raw and cleaned Excel workbooks, an analysis workbook, Power BI dashboard screenshots, and a presentation in PPTX and PDF formats.

> **Data transparency note:** The dataset source and exact date range have not yet been confirmed. The approximate record range (1,000–10,000) is based on the project information provided. Numerical sales totals and findings are intentionally not stated because the workbook contents and calculations have not been independently validated.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Project at a Glance](#project-at-a-glance)
- [Tools and Technologies](#tools-and-technologies)
- [Repository Structure](#repository-structure)
- [Project Workflow](#project-workflow)
- [Data Preparation and Cleaning](#data-preparation-and-cleaning)
- [Analysis Areas](#analysis-areas)
- [Dashboard Preview](#dashboard-preview)
- [Project Deliverables](#project-deliverables)
- [Business Questions](#business-questions)
- [Insights and Recommendations](#insights-and-recommendations)
- [How to Explore the Project](#how-to-explore-the-project)
- [Limitations and Data Notes](#limitations-and-data-notes)
- [Future Improvements](#future-improvements)
- [Skills Demonstrated](#skills-demonstrated)
- [Contact](#contact)

## Project Overview

The Indian two-wheeler market includes a wide range of motorcycle models, fuel types, price points, and customer preferences. This project uses a bike sales dataset to organize and explore bike-related information and present the analysis in an accessible dashboard.

The project follows a practical analytics workflow:

1. Start with the original/raw Excel dataset.
2. Prepare and clean the data.
3. Use Excel for spreadsheet-based analysis and data handling.
4. Use Power BI to build visual analysis.
5. Present the project outputs through dashboard screenshots and a final presentation.

The intended audience is **data analyst recruiters, interviewers, and portfolio reviewers** interested in the project workflow, tools, and analysis topics.

## Objectives

- Explore bike sales data related to the Indian market.
- Prepare a cleaner and more consistent dataset for analysis.
- Examine bike sales patterns across states.
- Identify popular bike models.
- Explore the distribution of fuel types.
- Analyze bike resale-price patterns.
- Communicate the analysis through a Power BI dashboard and presentation.
- Demonstrate a beginner-friendly, end-to-end data analytics workflow using Excel and Power BI.

## Project at a Glance

| Item | Details |
|---|---|
| Project | Indian Bike Sales Analysis |
| Category | Data analytics / business intelligence |
| Market focus | India |
| Project level | Beginner |
| Main tools | Microsoft Excel and Power BI |
| Approximate dataset size | 1,000–10,000 records (user-provided estimate) |
| Dataset source | Not confirmed |
| Dataset date range | Not confirmed |
| Dashboard tool | Power BI |
| Deliverables | XLSX, dashboard screenshots, PPTX and PDF |
| Intended audience | Data analyst recruiters and portfolio reviewers |

## Tools and Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Reviewing source records, preparing data, and performing spreadsheet-based analysis. |
| **Power BI** | Creating the dashboard and presenting patterns through visualizations. |
| **Power Query** | A suitable tool for repeatable data preparation in Excel or Power BI, where used in the project. |

## Repository Structure

```text
INDIAN-BIKE-SALES-ANALYSIS-PRESENTATION/
│
├── README.md
│
├── raw data/
│   └── project execl raw data.xlsx
│
├── clean data/
│   └── project 12.xlsx
│
├── ananlysis/
│   └── bike_sales_india.xlsx
│
└── result/
    ├── India_Bike_Sales_Analysis_Presentation [Autosaved].pptx
    ├── India_Bike_Sales_Analysis_Presentation.pdf
    ├── bike sales by state.png
    ├── data Screenshot.png
    ├── data screenshots.png
    ├── fuel type analysis.png
    ├── indian bike sales deskboard.png
    ├── resales price ananlysis.png
    └── top 10 popular models.png
```

### Quick file links

| File | Description |
|---|---|
| [Raw dataset](raw%20data/project%20execl%20raw%20data.xlsx) | Original Excel data supplied with the project. |
| [Cleaned dataset](clean%20data/project%2012.xlsx) | Excel workbook containing the cleaned/prepared data. |
| [Analysis workbook](ananlysis/bike_sales_india.xlsx) | Workbook used for the bike sales analysis. |
| [PowerPoint presentation](result/India_Bike_Sales_Analysis_Presentation%20%5BAutosaved%5D.pptx) | Editable presentation file. |
| [PDF presentation](result/India_Bike_Sales_Analysis_Presentation.pdf) | PDF version of the presentation. |

> The folder name `ananlysis` and the file names are retained exactly as they currently appear in the repository so that the links match the existing paths.

## Project Workflow

The diagram below represents the overall process, from the raw workbook through preparation, analysis, visualization, and presentation.

```mermaid
flowchart TD
    A["Raw Excel Dataset"] --> B["Review and Understand Data"]
    B --> C["Data Cleaning and Preparation"]
    C --> D["Cleaned Excel Dataset"]
    D --> E["Excel Analysis"]
    D --> F["Load Data into Power BI"]
    E --> G["Review and Validate Analysis"]
    F --> H["Create Dashboard Visuals"]
    G --> H
    H --> I["Interpret Results"]
    I --> J["PowerPoint Presentation"]
    I --> K["PDF Report"]
```

### Analytics process

```mermaid
flowchart LR
    A["Data Input"] --> B["Data Quality Checks"]
    B --> C["Data Transformation"]
    C --> D["Exploratory Analysis"]
    D --> E["Visual Analysis"]
    E --> F["Business Interpretation"]
    F --> G["Recommendations"]
```

## Data Preparation and Cleaning

The project information indicates that the data preparation work included these types of cleaning:

- **Duplicate handling:** checking for and removing duplicate records where appropriate.
- **Missing-value handling:** reviewing blank or missing values and deciding how they should be treated.
- **Format correction:** standardizing inconsistent formats in available fields.
- **Data type correction:** ensuring fields use suitable data types for analysis.
- **Column review:** removing unnecessary columns where they do not contribute to the analysis.

These are the reported categories of cleaning work. The exact rules, number of records removed, missing-value treatment, and before/after row counts should be documented from the workbook or Power Query steps before being presented as measured results.

## Analysis Areas

The project includes the following analysis topics, based on the project information and existing result-file names.

### 1. State-wise bike sales

Explore how bike sales are distributed across Indian states. A state-level view can help identify geographic differences and areas for further investigation.

Related output: [Bike sales by state](result/bike%20sales%20by%20state.png)

### 2. Top 10 popular bike models

Compare bike models to identify those that rank highest under the popularity measure used in the analysis.

Related output: [Top 10 popular models](result/top%2010%20popular%20models.png)

> Confirm whether popularity is measured by number of sales, registrations, records, or another field before interpreting the ranking.

### 3. Fuel type analysis

Review the distribution of bikes by fuel type. This can describe the composition of the dataset and compare the representation of different fuel categories.

Related output: [Fuel type analysis](result/fuel%20type%20analysis.png)

### 4. Resale price analysis

Explore resale-price patterns and compare values across bike categories or models, if those fields are present in the dataset.

Related output: [Resale price analysis](result/resales%20price%20ananlysis.png)

### 5. Overall dashboard

Bring the main visualizations together to provide a high-level view of the analysis.

Related output: [Indian bike sales dashboard](result/indian%20bike%20sales%20deskboard.png)

## Dashboard Preview

Select a link to open the corresponding image in GitHub.

| Preview | Description |
|---|---|
| [![Dashboard](result/indian%20bike%20sales%20deskboard.png)](result/indian%20bike%20sales%20deskboard.png) | Main Indian bike sales dashboard |
| [![State analysis](result/bike%20sales%20by%20state.png)](result/bike%20sales%20by%20state.png) | State-wise bike sales |
| [![Model analysis](result/top%2010%20popular%20models.png)](result/top%2010%20popular%20models.png) | Top 10 popular models |
| [![Fuel analysis](result/fuel%20type%20analysis.png)](result/fuel%20type%20analysis.png) | Fuel type distribution |
| [![Resale analysis](result/resales%20price%20ananlysis.png)](result/resales%20price%20ananlysis.png) | Resale price analysis |
| [Data screenshot 1](result/data%20Screenshot.png) | Additional data / analysis screenshot |
| [Data screenshot 2](result/data%20screenshots.png) | Additional data / analysis screenshot |

## Project Deliverables

- **Raw data:** [project execl raw data.xlsx](raw%20data/project%20execl%20raw%20data.xlsx)
- **Cleaned data:** [project 12.xlsx](clean%20data/project%2012.xlsx)
- **Analysis workbook:** [bike_sales_india.xlsx](ananlysis/bike_sales_india.xlsx)
- **PowerPoint:** [India Bike Sales Analysis Presentation](result/India_Bike_Sales_Analysis_Presentation%20%5BAutosaved%5D.pptx)
- **PDF:** [India Bike Sales Analysis Presentation PDF](result/India_Bike_Sales_Analysis_Presentation.pdf)
- **Dashboard and chart images:** [Open the result folder](result/)

## Business Questions

These questions provide a business-oriented framework for exploring the available data. They should be answered using the relevant fields and measures in the workbook or Power BI model.

| Analysis area | Business question |
|---|---|
| State-wise sales | Which states have the highest and lowest bike sales in the dataset? |
| State-wise sales | How does the distribution of bike sales vary across states? |
| Popular models | Which 10 bike models rank highest using the selected popularity metric? |
| Popular models | Are a small number of models responsible for a large share of recorded sales? |
| Fuel type | Which fuel types have the largest representation in the dataset? |
| Fuel type | How does the fuel-type mix vary across the available bike categories? |
| Resale price | What is the average or median resale price, where resale-price data is available? |
| Resale price | Which models or categories have relatively higher or lower resale prices? |
| Overall analysis | What patterns or outliers should be investigated further? |

## Insights and Recommendations

### How to interpret the results

Use the Power BI visuals and analysis workbook to identify:

- States that lead or lag on the selected sales measure.
- Models that rank highest by the defined popularity measure.
- The most common fuel types in the dataset.
- Differences in resale prices across models or other available categories.
- Data-quality issues or unusual values that may affect interpretation.

### Recommendations

The following are recommendations to consider during analysis. They are not claims that a specific market outcome has already been proven by the dataset.

1. **Prioritize strong regional markets:** investigate high-performing states and compare their model and fuel-type mix.
2. **Review lower-performing regions:** check whether low values reflect genuine demand patterns, incomplete records, or data-quality limitations.
3. **Understand model preferences:** use the top-model analysis to guide deeper research into product preferences and category performance.
4. **Use fuel-type patterns carefully:** compare the observed fuel mix with additional market information before making inventory or product decisions.
5. **Study resale-price variation:** investigate how model, age, condition, and other available attributes relate to resale value, if those fields exist.
6. **Improve data governance:** document data sources, refresh dates, field definitions, and cleaning rules so future analysis is easier to validate.

## How to Explore the Project

### Option 1: Review the Excel files

1. Open the [raw dataset](raw%20data/project%20execl%20raw%20data.xlsx) to inspect the original records.
2. Open the [cleaned dataset](clean%20data/project%2012.xlsx) to review the prepared data.
3. Open the [analysis workbook](ananlysis/bike_sales_india.xlsx) to explore the spreadsheet analysis.

### Option 2: Review the dashboard and presentation

1. Open the dashboard screenshots in the [result folder](result/).
2. Review the [PDF presentation](result/India_Bike_Sales_Analysis_Presentation.pdf) for a read-only version.
3. Open the [PowerPoint presentation](result/India_Bike_Sales_Analysis_Presentation%20%5BAutosaved%5D.pptx) to review the slides.

### Option 3: Clone the repository

```bash
git clone https://github.com/jattanu3-source/INDIAN-BIKE-SALES-ANALYSIS-PRESENTATION.git
cd INDIAN-BIKE-SALES-ANALYSIS-PRESENTATION
```

Then open the Excel, PDF, or PowerPoint files using compatible desktop applications. To interact with the dashboard itself, open the Power BI report file if a `.pbix` file is added to the repository. The current repository inventory contains dashboard screenshots, but does not list a PBIX file.

## Limitations and Data Notes

- The original dataset source has not been confirmed.
- The exact date range covered by the data is not yet documented.
- The approximate record count is a user-provided range, not a verified workbook count.
- Exact field names, KPI definitions, formulas, and dashboard filter behavior should be checked in the source workbooks/report.
- Numerical findings should be added only after validating the underlying data and calculations.
- Dashboard screenshots are visual outputs; they do not replace the editable Power BI report file.

These notes keep the project documentation transparent and reproducible.

## Future Improvements

- Add the original dataset source and a source citation or download link.
- Document the exact reporting period, record count, and data dictionary.
- Add a dedicated Power BI `.pbix` file, if sharing is permitted.
- Document the data model, table relationships, and Power Query transformations.
- Add clearly defined KPIs, including their business meaning and calculation logic.
- Include validated numerical insights and supporting evidence from the dashboard.
- Add filters or drill-through analysis for state, model, and fuel type where the dataset supports them.
- Add a repeatable refresh process and data-quality checks.
- Improve accessibility with descriptive chart titles, units, and explanatory notes.
- Record project versions and update the README whenever the dataset or dashboard changes.

## Skills Demonstrated

- Spreadsheet data handling with Microsoft Excel.
- Data cleaning and preparation.
- Exploratory data analysis.
- Business-focused question framing.
- Power BI dashboard development.
- Data visualization and presentation.
- Organizing an analytics project for GitHub portfolio review.
- Communicating findings and recommendations.

## Contact

For more projects and portfolio work, visit the GitHub profile:

**[GitHub – jattanu3-source](https://github.com/jattanu3-source)**

---

⭐ If you find this project useful as a learning reference, feel free to explore the files and share feedback.
