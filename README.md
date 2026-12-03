<div align="center">

# 🛡️ PROJECT AEGIS
### Global Terrorism Analytics & Decision Support System (2000–2017)

**Digital Egypt Pioneers Initiative (DEPI) — Round 5 (2026) | YAT Learning Centers**  
*Track: Data Analytics & Business Intelligence · Group Code: `YAT826B_GIZ5_DAT3_S3_DEPI5`*

[![Live Streamlit App](https://img.shields.io/badge/Live_Dashboard-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://global-terrorism.streamlit.app)
[![Python](https://img.shields.io/badge/Python-Pandas_%7C_NumPy_%7C_SciPy-3776AB?style=for-the-badge&logo=python&logoColor=white)](#technology-stack)
[![MySQL](https://img.shields.io/badge/MySQL-Kimball_Star_Schema-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](#end-to-end-architecture)
[![Power BI](https://img.shields.io/badge/Power_BI-DAX_%26_Semantic_Model-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](#technology-stack)
[![Tableau](https://img.shields.io/badge/Tableau-Executive_BI_Suite-E97627?style=for-the-badge&logo=tableau&logoColor=white)](#technology-stack)
[![Dataset](https://img.shields.io/badge/Source-START_UMD_GTD-008FA8?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/START-UMD/gtd/data)

</div>

---

## 📌 Project Overview

**Project AEGIS** transforms 18 years of raw historical incident logs from the **Global Terrorism Database (GTD)** into a validated data warehouse, statistical research pipeline, and synchronized multi-platform business intelligence suite. Rather than relying on fragmented spreadsheets or headline counts, AEGIS provides policymakers and security analysts with transparent, audited answers to four core questions: **When** attacks escalate, **Where** risk concentrates, **How** tactics drive lethality, and **Who** carries out operations.

| Attribute | Specification |
| :--- | :--- |
| **Program & Cohort** | Digital Egypt Pioneers Initiative (DEPI) — Fifth Cohort (2026) · YAT Learning Centers |
| **Official Track** | Data Analytics & Business Intelligence |
| **Instructor / Supervisor** | **Dr. Amal Mahmoud** |
| **Primary Data Source** | Global Terrorism Database (START, University of Maryland) via [Kaggle](https://www.kaggle.com/datasets/START-UMD/gtd/data) |
| **Analytical Scope** | `111,855` verified incidents · `2000–2017` · `167` countries · `12` world regions |
| **Live Web Platform** | [global-terrorism.streamlit.app](https://global-terrorism.streamlit.app) |

---

## 📊 Audited Baseline Metrics (Single Source of Truth)

Every headline metric is programmatically reconciled between `global_cleaned.csv`, the MySQL data warehouse (`0` orphan foreign keys), and the live dashboards:

| Metric | Verified Value | Governance & Audit Note |
| :--- | :---: | :--- |
| **Total Verified Incidents** | **111,855** | 100% retention across `2000–2017` (`0` rows deleted, `0` duplicate `eventid`s) |
| **Total Fatalities (`nkill`)** | **271,464** | Sum of reported values only (`4,167` missing values preserved as `NULL`, never imputed as zero) |
| **Verified Wounded (`nwound`)** | **388,026** | Excludes two fractional `8.5` source anomalies flagged in audit (`388,042` in Power BI whole-number cast) |
| **Audited Casualties** | **659,490** | Combined reported fatalities and verified injuries across 18 years |
| **Geographic Footprint** | **167 / 12** | Countries across 12 world regions (`99.3%` geocoded with valid WGS84 coordinates) |
| **Named Perpetrator Groups** | **1,487** | Active attributed organizations (`52.2%` of events remain unattributed) |
| **Operational Success Rate** | **87.3%** | `97,686` incidents achieved tangible tactical effect under GTD coding rules |

---

## 🎯 Project Objectives

* **Audit & Curate Raw Archival Data:** Scope the `181,691 × 135` GTD archive to the modern `2000–2017` era (`111,855 × 30` core fields) with conservative, non-destructive missing-value governance.
* **Engineer Analytical & Statistical Readiness:** Derive `24` temporal, casualty, cyclic, and geospatial features (`54` prepared columns) and validate core hypotheses using non-parametric, Holm-corrected statistical tests.
* **Establish Enterprise Data Modeling:** Build Kimball Star Schemas in both **MySQL** (`1` fact + `6` dimensions) and **Power BI** (`1` fact + `7` dimensions + shared DAX measure layer) enforcing `100%` KPI parity.
* **Deliver Decision-Ready Intelligence:** Deploy three synchronized interactive platforms (**Streamlit**, **Power BI**, and **Tableau**) backed by a ministerial presentation deck and technical documentation report.

---

## 🧭 Project Scope

* **Temporal Coverage:** Strictly scoped to modern global incidents from **January 1, 2000 to December 31, 2017** (`18` years), capturing contemporary geopolitical and tactical dynamics.
* **Data Integrity & Preservation:** Zero record deletion, zero outlier capping, explicit `-9` sentinel recoding to `NULL`, `day = 0` date-precision flagging (`251` records), and missingness indicator flags.
* **Dimensional & Statistical Analysis:** Multi-dimensional profiling across time, geography, attack methods, weapon classes, target sectors, perpetrator attribution, and severity tiers, validated via `Spearman`, `Monte Carlo χ²`, `Mann–Whitney U`, and `Kruskal–Wallis` tests.
* **Multi-Platform BI Delivery:** Unified KPI governance across a live **Streamlit** web application, a 4-page **Power BI** semantic report, and a 4-page **Tableau** executive visual suite.
* **Out of Scope (Future Roadmap):** Post-2017 GTD releases, population-normalized per-capita rates, secondary/tertiary tactic codes, and causal/time-series forecasting models.

> **Final Deliverable:** An end-to-end decision-support ecosystem comprising the audited analytical dataset (`global_cleaned.csv`, `111,855 × 54`), automated Python ETL & statistical notebooks, a MySQL Kimball Star Schema warehouse, a live Streamlit command center, 4-page Power BI & Tableau executive suites, a technical documentation report, and a ministerial graduation presentation.

---

<a id="end-to-end-architecture"></a>
## 🏗️ End-to-End Architecture

```mermaid
flowchart LR
    A["📂 Raw GTD Archive<br/>181,691 × 135 CSV<br/>(START · Univ. of Maryland)"] --> B["🐍 Python ETL & Stats<br/>Scope 2000–2017 · Clean<br/>+24 Features · 4 SciPy Tests"]
    B --> C["📄 Audited Dataset<br/>global_cleaned.csv<br/>111,855 × 54 · 0 Drops"]
    C --> D["🗄️ MySQL Warehouse<br/>Kimball Star Schema<br/>1 Fact + 6 Dims · 0 Orphans"]
    C --> E["📊 Power BI Semantic Model<br/>Power Query · 1 Fact + 7 Dims<br/>Shared DAX Measure Layer"]
    D --> F["🌐 Streamlit Live App<br/>7 Interactive Views<br/>Lethality Atlas"]
    D --> G["📈 Tableau Executive Suite<br/>4 Synchronized Dashboards<br/>Ultra-HD Visual Framing"]
    E --> H["📑 Executive Deliverables<br/>4-Page Power BI Report<br/>Briefing Deck & Tech Docs"]
```

---

<a id="technology-stack"></a>
## 🛠️ Technology Stack

| Layer | Technologies & Implementation |
| :--- | :--- |
| **Data Engineering & Statistics** | Python 3, Pandas, NumPy, SciPy (Holm-corrected non-parametric hypothesis testing), Jupyter Notebook |
| **Data Warehousing & SQL** | MySQL (UTF8MB4 staging, cleaning scripts, Kimball Star Schema, window functions, 0 orphan FK audit) |
| **Business Intelligence (Power BI)** | Microsoft Power BI Desktop, Power Query, DAX (shared KPI layer, 7-dimension star schema, 4 report pages) |
| **Visual Analytics (Tableau)** | Tableau Desktop (4-page executive suite, cross-dashboard navigation, custom filter/info drawers) |
| **Interactive Web Application** | Streamlit (deployed live at [global-terrorism.streamlit.app](https://global-terrorism.streamlit.app)) |
| **Governance & Collaboration** | Git, GitHub, Technical Documentation Report, Executive PowerPoint Presentation |

---

## 🔍 Key Verified Findings

| Analytical Dimension | Verified Finding | Strategic Implication |
| :--- | :--- | :--- |
| **Geographic Pareto** | 12 of 167 countries account for **80.5%** of all fatalities (70.0% of incidents occur in MENA & South Asia; Iraq alone holds 28.7% of deaths). | Concentrate monitoring and security resources on high-burden theatres rather than flat global dispersion. |
| **Suicide Lethality Multiplier** | Suicide attacks make up 5.8% of incidents (6,482) yet cause 23.9% of fatalities — **5.0× deadlier** (10.16 vs. 2.04 deaths/inc; Mann–Whitney r = 0.664, p < 0.001). | Weight severity and lethality multipliers alongside incident frequency in national risk scoring models. |
| **Escalation & Turning Points** | Incidents surged **+233%** (2011–2014) to peak at 16,903 (44,490 killed), followed by a **−35.5%** decline to 10,900 by 2017. | Monitor year-over-year acceleration and rolling averages as early-warning indicators of regional conflict waves. |
| **Attribution Blind Spot** | 52.2% of recorded incidents (58,399) have no attributed perpetrator group; Bombing/Explosion leads tactics (52.7%), Explosives lead weapons (56.2%). | Interpret group rankings cautiously and prioritize forensic attribution capabilities to close intelligence gaps. |

---

## 📅 Project Plan & Team Task Distribution (5 Weeks)

### Week 1 — Python Data Engineering, Statistical Validation & Web Dashboard
* **Youssef Ahmed** — Completed Python data ingestion (UTF-8/latin-1), 2000–2017 scoping (135 → 30 fields), and non-destructive preprocessing (−9 sentinels, day = 0, fractional count audit).
* **Moaz Ahmed** — Completed feature engineering (+24 temporal, casualty, cyclic, and geospatial features → 54 prepared columns).
* **Magda Tarek** — Completed exploratory data analysis (EDA) and Holm-corrected statistical hypothesis testing (Spearman, Monte Carlo χ², Mann–Whitney U, Kruskal–Wallis).
* **Mazen Walid** — Built and deployed the interactive Python/Streamlit analytics dashboard (AEGIS Command Center).
* **Rania Fawzy** — Documented field definitions, missing-value rules, and KPI logic to prepare the Power BI semantic layer.

### Week 2 — MySQL Data Warehouse & Power Query Preparation
* **Mazen Walid** — Designed and built the MySQL Kimball Star Schema (1 fact table, 6 dimensions, foreign keys, and 8 analytical indexes).
* **Youssef Ahmed** — Completed SQL staging, cleaning, and preprocessing scripts (TRIM, NULL recoding, and type standardization).
* **Moaz Ahmed** — Developed analytical SQL queries (Pareto analysis, window functions, regional shift cross-tabs) and verified 100% KPI parity with 0 orphan keys.
* **Rania Fawzy** — Built Power Query ingestion steps, data type casting, and surrogate keys (`LocationKey`, `Dim_Date`) in Power BI.
* **Magda Tarek** — Aligned cross-platform KPI specifications and analytical blueprints for the BI dashboards.

### Week 3 — Power BI Semantic Modeling & Executive Reporting
* **Rania Fawzy** — Built the Power BI Star Schema (`Fact_Incidents` + 7 dimensions), engineered the shared DAX measure layer, and designed all 4 Power BI report pages (Overview, Geo & Hotspots, Tactics & Weapons, Groups & Severity).
* **Mazen Walid** — Assisted in Power BI DAX KPI reconciliation, cross-filter validation, and executive layout alignment.
* **Youssef Ahmed** — Audited Power BI KPI totals against `global_cleaned.csv` and documented the fractional injury rounding variance.
* **Moaz Ahmed** — Validated SQL warehouse outputs against Power BI regional, tactical, and severity slicers.
* **Magda Tarek** — Designed the analytical structure and chart specifications for the Tableau executive suite.

### Week 4 — Tableau Executive Suite & Cross-Platform QA
* **Mazen Walid** — Architected the 4-page Tableau executive suite (Overview, Geospatial, Tactics, Perpetrators), interactive navigation/filter drawers, and Ultra-HD visual layout.
* **Magda Tarek** — Co-developed the Tableau dashboards, interactive tooltips, visual encodings, and page-level polish alongside Mazen.
* **Rania Fawzy** — Finalized Power BI slicer reset actions, dynamic headline cards, and end-to-end visual QA.
* **Youssef Ahmed** — Verified Python-to-BI data consistency and finalized reproducible pipeline assertions.
* **Moaz Ahmed** — Completed final SQL query optimization and cross-checked statistical/SQL insights across all views.

### Week 5 — Ministerial Presentation, Technical Documentation & Final Delivery
* **Mazen Walid** — Designed the ministerial PowerPoint presentation (interactive Morph roadmap, live dashboard launchpad, executive storytelling) and led final repository & infographic packaging.
* **Magda Tarek** — Co-developed presentation slides, refined executive narrative, and supported final deck QA.
* **Rania Fawzy** — Contributed Power BI visuals, semantic model diagrams, and KPI audit tables to the technical report and deck.
* **Youssef Ahmed** — Finalized Python pipeline documentation, data dictionary, and data-quality validation tables.
* **Moaz Ahmed** — Finalized SQL warehouse documentation, analytical findings summary, and strategic policy recommendations.

---

## 👥 Project Team & Supervision

| Member | Primary Ownership |
| :--- | :--- |
| **Mazen Walid** | Tableau Lead · PowerPoint Lead · Streamlit App · SQL Schema · Power BI Support |
| **Magda Tarek** | Tableau Co-Lead · Statistical Analysis & EDA · Presentation Co-Author |
| **Rania Fawzy** | Power BI Lead (Power Query · Star Schema · DAX · 4-Page Report) |
| **Youssef Ahmed** | Python Data Preprocessing · SQL Cleaning · Data Quality Validation |
| **Moaz Ahmed** | Python Feature Engineering · SQL Analytical Queries & Insights |

**Supervised by:** Dr. Amal Mahmoud — Digital Egypt Pioneers Initiative (DEPI), Round 5 (2026)

---

## 📁 Repository Structure

```plaintext
The-Graduation-project/
├── data/                 # Audited analytical dataset (global_cleaned.csv) & data dictionary
├── python/               # ETL cleaning pipeline, feature engineering & SciPy statistical notebooks
├── sql/                  # MySQL staging, cleaning, Kimball Star Schema & analytical SQL scripts
├── powerbi/              # Power BI (.pbix) semantic model, DAX measures & 4-page report
├── tableau/              # Tableau (.twbx) 4-page executive suite & Ultra-HD visual assets
├── streamlit/            # Live interactive web application source code
├── docs/                 # Technical Documentation Report & DEPI Round 5 Roadmap Infographic
└── presentation/         # Ministerial Graduation Presentation Deck (.pptx / .pdf)
```

---

## 📚 References

1. National Consortium for the Study of Terrorism and Responses to Terrorism (START). *Global Terrorism Database (GTD)*. University of Maryland. [start.umd.edu/gtd](https://start.umd.edu/gtd)
2. START. *Global Terrorism Database Codebook: Inclusion Criteria and Variable Definitions*. Codebook PDF
3. [Kaggle Open Dataset Mirror: START-UMD Global Terrorism Database](https://www.kaggle.com/datasets/START-UMD/gtd/data)
