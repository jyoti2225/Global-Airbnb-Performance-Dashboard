# Global Airbnb Performance Dashboard

## Table of Contents
- [Executive Summary](#executive-summary)
- [Project Architecture & Directory Structure](#project-architecture--directory-structure)
- [Prerequisites & System Requirements](#prerequisites--system-requirements)
- [How to Get Started & Run the Project](#how-to-get-started--run-the-project)
- [Project Rationale & Strategy](#project-rationale--strategy-why-why-not--trade-offs)
- [Best Practices & What to Avoid](#best-practices--what-to-avoid-dos-and-donts)
- [Key Performance Indicators (KPIs)](#key-performance-indicators-kpis)
- [End-to-End Project Lifecycle](#end-to-end-project-lifecycle)
- [Detailed Dashboard Breakdown](#detailed-dashboard-breakdown)
- [Data Schema & Key Metrics Reference](#data-schema--key-metrics-reference)
- [Future Enhancements](#future-enhancements)
- [Conclusion & Author](#conclusion--author)

---

## Executive Summary
This project delivers an end-to-end business intelligence solution analyzing global short-term rental market performance across 10 major destination cities using Microsoft Power BI. The analysis evaluates **279,712 listings**, **182,024 unique hosts**, **144 property categories**, and **5.37 million historical customer reviews** to surface market trends, pricing disparities, regulatory impacts, and customer review behavior.

---

## Project Architecture & Directory Structure

    Global-Airbnb-Performance-Dashboard/
    │
    ├── data/
    │   ├── Listings_data_dictionary.csv
    │   └── Reviews_data_dictionary.csv
    │
    ├── screenshots/
    │   ├── Screenshot 2026-08-27 153157.png
    │   ├── Screenshot 2026-08-27 153322.png
    │   └── Screenshot 2026-08-27 153359.png
    │
    ├── Global_Airbnb_Performance_Dashboard.pbix   <-- Main Interactive Power BI Model
    ├── Global_Airbnb_Performance_Dashboard.pdf    <-- Full Static Multi-Page Preview
    └── README.md                                  <-- Complete Documentation

---

## Prerequisites & System Requirements

Before running or exploring this repository, ensure you have the following installed on your local environment:

* **Operating System:** Windows 10/11 (64-bit) recommended for Power BI Desktop.
* **Software:** Microsoft Power BI Desktop (Latest Version).
* **PDF Reader / Web Browser:** Google Chrome, Microsoft Edge, or Adobe Acrobat Reader for `.pdf` report previews.
* **Text Editor / IDE:** VS Code or Notepad++ (optional, for inspecting CSV data dictionaries).

---

## How to Get Started & Run the Project

### Option A: View Interactive Report (Recommended)
1. **Clone or Download Repository:**

       git clone https://github.com/jyoti2225/Global-Airbnb-Performance-Dashboard.git
   
2. **Access Interactive Model & Dataset:**
   - Due to GitHub file size limits (>25MB), access the complete `.pbix` file and dataset here:
   - [Download Power BI Dashboard & Data (Google Drive)](https://drive.google.com/drive/folders/1_WhL-UDxIn0CPYaxsz6YT9vuxNiccOY-?usp=drive_link)

### Option B: Quick Static Review (Without Power BI)
1. Open the `Global_Airbnb_Performance_Dashboard.pdf` file directly inside your browser or GitHub web interface.
2. Review all high-resolution rendered report pages, key insights, and visual dashboards without requiring software installation.

---

## Project Rationale & Strategy (Why, Why Not & Trade-offs)

### Why Build This Project?
- **Business Problem:** Property investors and hospitality business managers struggle to compare short-term rental economics against traditional hotel models across globally dispersed markets.
- **Objective:** Build a centralized, multi-page interactive dashboard that translates raw operational data into actionable revenue, pricing, and expansion insights.

### What We Did (Core Execution Steps):
1. **End-to-End ETL Pipeline:** Ingested multi-table relational datasets, performed strict data type enforcement, cleaned currency symbols, and handled missing values in Power Query.
2. **Dimensional Data Modeling:** Built an optimized Star Schema separating Fact tables (Reviews, Listings) from Dimension tables (Hosts, Cities, Property Types).
3. **Advanced DAX & Analytics:** Calculated cumulative market percentages (Pareto analysis), YoY growth trajectories, and weighted price benchmarks.
4. **Interactive Visual Storytelling:** Structured a 3-page thematic workflow guiding stakeholders from High-Level Market Supply -> Pricing Benchmarks -> Seasonal Demand Distribution.

### What We Did NOT Do (Design & Technical Trade-offs):
- **Did NOT Upload Raw CSV Files (>100MB) to GitHub:** GitHub enforces strict file size limits (25MB soft limit / 100MB hard limit). The raw data is linked via open analytical archives while repository metadata holds data dictionaries.
- **Did NOT Rely on Default Auto-Generated Visuals:** Avoided cluttering pages with unnecessary 3D charts or excessive card metrics. Every visual was intentionally chosen to answer a specific business question.
- **Did NOT Use Flawed Column Average Aggregations:** Calculated pricing using DAX measures weighted by total listing counts rather than taking simple unweighted averages across raw rows.

---

## Best Practices & What to Avoid (Dos and Don'ts)

| Category | What to Do (Dos) | What to Avoid (Don'ts) |
| :--- | :--- | :--- |
| **Data Upload** | Keep repository light by using data dictionaries and linking large datasets externally. | ❌ Do NOT commit large raw CSV files (>25MB) into Git history. |
| **Data Modeling** | Use explicit 1-to-many (`1:*`) relationships in a clean Star Schema structure. | ❌ Do NOT create bidirectional filters or complex many-to-many relationship traps. |
| **DAX Measures** | Write clean, explicit DAX measures using `CALCULATE`, `SUMX`, and explicit filtering. | ❌ Do NOT rely on implicit default column aggregations provided by Power BI visual fields. |
| **Visual Layout** | Maintain consistent color palettes, structured alignments, and clean white space. | ❌ Do NOT overcrowd canvas pages with redundant card visuals or harsh colors. |

---

## Key Performance Indicators (KPIs)
* **Total Listings Managed:** 2,79,712
* **Total Unique Hosts:** 1,82,024
* **Markets Analyzed:** 10 major global metropolitan cities
* **Property Sub-types:** 144
* **Total Guest Reviews Analyzed:** 5.37 Million

---

## End-to-End Project Lifecycle

    [ Phase 1: Business Requirements ]
                  │
                  ▼
    [ Phase 2: Data Extraction & Power Query ETL ]
                  │
                  ▼
    [ Phase 3: Data Modeling (Star Schema & DAX) ]
                  │
                  ▼
    [ Phase 4: Visual Dashboard Engineering ]
                  │
                  ▼
    [ Phase 5: Documentation & Deployment ]

### Phase 1: Requirement Gathering
Defined key analytical questions around supply lifecycle, price elasticity between hotels and short-term rentals, and booking seasonality across global travel hubs.

### Phase 2: Data Ingestion & Transformation (Power Query)
- Handled mixed-type fields, stripped currency characters (`$`), and converted numerical metrics.
- Applied conditional splitting on composite location strings.
- Removed duplicated records and handled NULL entries across critical review date columns.

### Phase 3: Data Modeling & Measure Formulation
- Created explicit one-to-many (`1:*`) directional relationships between dimensional tables and fact tables.
- Built explicit DAX measures for core KPIs to ensure dynamic filtering responsiveness:
  - Cumulative Listing Share % (Pareto Formula)
  - Average Room Price per Property Type
  - Active Host Ratios

### Phase 4: Visual Report Engineering & Formatting
Designed a multi-page user journey with custom canvas layouts, metric cards, and synchronized drill-through slicers.

---

## Detailed Dashboard Breakdown

### Page 1: Listing Growth & Product Lifecycle Tracking
![Page 1 Preview](https://github.com/jyoti2225/Global-Airbnb-Performance-Dashboard/blob/5bccbc4d75994810092ddf0d902db3a5ba778c4b/Screenshot%202026-08-27%20153157.png)

- **Historical Trajectory (2008–2015):** Tracks initial adoption starting in 2008, moving into rapid market expansion, and hitting peak supply growth in 2015.
- **Regulatory Correction (2016–2017):** Captures the growth plateau caused by municipal short-term rental restrictions in major global markets. Despite supply growth deceleration, Airbnb achieved net profitability during H2 2016.
- **Reinvention & COVID-19 Impact (2018–2020):** Displays a brief market recovery in 2018 followed by a steep contraction in early 2020 due to global travel disruptions.
- **Property Type Dynamics:** Breaks down market adoption trends across four distinct inventory categories: Entire Place, Private Room, Shared Room, and Hotel Room.

---

### Page 2: Market Concentration & Hotel Price Benchmarking
![Page 2 Preview](https://github.com/jyoti2225/Global-Airbnb-Performance-Dashboard/blob/c6450a89c55cd9910187d76885b065ca12cae8d4/Screenshot%202026-08-27%20153322.png)

- **Geographic Pareto Analysis:** Demonstrates that Paris, New York City, and Sydney represent the primary market concentration, holding nearly 50% of total global listings and generating 48% of total guest reviews.
- **Hotel vs. Short-Term Rental Pricing Discrepancy:**
  - **Hotel Room Average:** $800 / night
  - **Entire Place Average:** $673 / night
  - **Shared Room Average:** $580 / night
  - **Private Room Average:** $462 / night
  - *Insight:* High hotel room rates ($800/night) serve as the primary catalyst for elevated Airbnb listing density in European cities like Paris.
- **Superhost Operations:** Analyzes Superhost adoption variations across destinations, ranging from lower concentrations in Paris (23.1%) to high adoption rates in Rome (58.3%).

---

### Page 3: Customer Order Frequency & Seasonal Travel Patterns
![Page 3 Preview](https://github.com/jyoti2225/Global-Airbnb-Performance-Dashboard/blob/c6450a89c55cd9910187d76885b065ca12cae8d4/Screenshot%202026-08-27%20153359.png)

- **Review Frequency Distribution:**
  - **86.5%** of guest profiles submit only 1 review.
  - **98.8%** of guest profiles submit 3 or fewer reviews.
  - Captures outlier patterns, such as a single user profile logging 283 historical reviews across multiple properties.
- **Seasonal Demand Flow (Ribbon Analysis):**
  - **European Summer Peak:** Paris and Rome dominate review volume from April through August due to summer tourism.
  - **North American Winter Peak:** New York City sees a strong influx in review share during Q4 holiday travel (November–December).

---

## Data Schema & Key Metrics Reference

| City | Listing Concentration Share | Key Seasonal Peak | Primary Property Growth Driver |
| :--- | :--- | :--- | :--- |
| **Paris** | Top Global Listing Share | April – August | High traditional hotel room pricing |
| **New York City** | Second Largest Share | November – December | Holiday tourism & commercial stay demand |
| **Sydney** | Third Largest Share | December – February | Southern hemisphere summer travel |
| **Rome** | Mid-Tier Concentration | April – August | European cultural travel demand |

---

## Future Enhancements
- **Automated Pipeline Integration:** Configure incremental refresh in Power BI Service using SQL database sources.
- **Predictive Revenue Modeling:** Integrate Python/R scripting inside Power BI to forecast seasonal listing prices and occupancy rates.
- **Sentiment Analysis:** Perform NLP on review text comments to evaluate customer satisfaction drivers across distinct property types.

---

## Conclusion & Author
This project demonstrates end-to-end expertise in business intelligence, data modeling, DAX engineering, and executive data storytelling.

* **Author:** Jyoti Dhalia
* **Primary Tool:** Microsoft Power BI Desktop
* **Repository Status:** Completed
