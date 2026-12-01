# UK Retail Market & Pricing Analytics

**Portfolio project \| SQL · Python · PostgreSQL · Google Sheets · Power
BI (next delivery stage)**

## Project overview

This project analyses UK supermarket pricing data to explore
category-level price positioning, unit-price variation and data quality
across Aldi, ASDA, Morrisons, Sainsbury's and Tesco.

The work follows an analytics delivery lifecycle: business framing,
source-data profiling, reproducible Python analysis, relational data
modelling, SQL-based analysis, spreadsheet reporting and commercial
recommendations. The current spreadsheet dashboard provides an interim
reporting layer. Power BI dashboard development and deployment are the
next planned stage.

**Business question:** How can retail teams use consistent pricing
measures and reliable data to understand category-level price
positioning, identify potential pricing opportunities and improve
reporting confidence?

## Business context and objectives

Retail pricing data can be difficult to compare when products have
different pack sizes, measurement units, observation dates or
data-quality issues. This project was designed to:

-   Profile a multi-retailer dataset and assess its coverage and
    quality.
-   Build a structured analytical data model in PostgreSQL.
-   Create repeatable SQL analysis for retailer, category and unit-level
    comparisons.
-   Identify data-quality exceptions that should be reviewed before
    commercial use.
-   Translate findings into practical recommendations and a reporting
    structure.
-   Establish a foundation for a Power BI reporting product.

## Dataset

Source: [Time Series UK Supermarket Data on
Kaggle](https://www.kaggle.com/datasets/declanmcalinden/time-series-uk-supermarket-data)

The source files cover five retailers:

-   `All_Data_ASDA.csv`
-   `All_Data_Aldi.csv`
-   `All_Data_Morrisons.csv`
-   `All_Data_Sains.csv`
-   `All_Data_Tesco.csv`

The full dataset contains **9,529,242 observations**, covering **9
January 2024 to 13 April 2024**. The source fields include retailer,
selling price, unit price, measurement unit, product name, date,
category and own-brand indicator.

The PostgreSQL implementation currently contains a reproducible
**50,000-row analytical sample**, with 10,000 rows per retailer.
Full-dataset profiling and summary analysis were performed separately in
Python. Do not interpret the 50,000-row database sample as the full
source dataset.

## Architecture and workflow

``` text
Kaggle CSV source files
        |
        v
Python profiling and exploratory analysis
        |
        +----> Full-dataset profiling outputs
        |
        +----> Category / unit pricing summaries
        |
        v
PostgreSQL (Neon)
  staging -> dimensions -> facts -> analytics views
        |
        v
SQL analysis and data-quality checks
        |
        v
Google Sheets reporting workbook
  source summary | data checks | pricing analysis
  pivot analysis | commercial dashboard | recommendations
        |
        v
Power BI dashboard and reporting release
(next planned stage)
```

### Technology

  -----------------------------------------------------------------------
  Area                    Tools                   Use
  ----------------------- ----------------------- -----------------------
  Data profiling and      Python, pandas          Dataset profiling,
  transformation                                  exploratory analysis
                                                  and reproducible
                                                  summary outputs

  Data storage and        Neon PostgreSQL, SQL    Relational model,
  querying                                        staging, dimensions,
                                                  fact data, views and
                                                  analytical queries

  Spreadsheet reporting   Google Sheets           Data checks, formulas,
                                                  pivot analysis, KPI
                                                  presentation and charts

  Business intelligence   Power BI Desktop        Planned next stage:
                                                  interactive reporting,
                                                  measures and dashboard
                                                  delivery

  Documentation and       Markdown, Git, GitHub   Project documentation,
  version control                                 reproducibility and
                                                  source control
  -----------------------------------------------------------------------

**Azure Databricks:** Not used in the current implementation. It is a
potential future extension for distributed processing and a cloud-based
data engineering workflow. This project should not be presented as
hands-on Databricks experience.

## Data model

The PostgreSQL database is organised into logical schemas:

-   `staging`: ingested source sample.
-   `dimensions`: retailer, category and product reference data.
-   `facts`: price observations.
-   `analytics`: reporting views and analytical outputs.

Core tables include:

-   `stg_price_observations`
-   `dim_retailer`
-   `dim_category`
-   `dim_product`
-   `fact_price_observations`

The current sample load contains:

  Dataset component             Rows
  ------------------------- --------
  Staging observations        50,000
  Fact price observations     50,000
  Product dimension           38,864
  Retailer dimension               5
  Category dimension              11

The model separates descriptive entities from price observations to
support consistent filtering and reporting.

## Analysis and reporting

### Python analysis

The Python workflow includes:

-   Full-dataset row counts, date coverage and retailer-level profiling.
-   Product-name and product/category/unit distinct-count analysis.
-   Pricing summaries by retailer, category and measurement unit.
-   Identification of missing, invalid, zero and negative price values.
-   Export of reusable CSV outputs for downstream reporting.

Key scripts include:

-   `01_retailer_eda.py`
-   `02_pricing_analysis.py`
-   `profile_product_keys.py`

### SQL analysis

SQL is used to query the structured sample, join fact and dimension
tables, build reporting views and compare retailer pricing. The analysis
includes category and measurement-unit segmentation, unit-price
comparisons, data-quality flags and near-date product benchmarking.

A near-date benchmark identified **73 distinct products** across two
retailers (146 retailer-side comparison records), using a seven-day date
tolerance. This is a near-date comparison, not a claim that all
retailers were observed simultaneously.

### Spreadsheet reporting

The Google Sheets workbook contains six reporting tabs:

1.  `01_Retailer_Data` -- category and unit-level pricing summary.
2.  `02_Data_Cleaning` -- key checks, duplicate checks, price-quality
    flags and summary status.
3.  `03_Pricing_Analysis` -- median price measures, category/unit
    ranking and variance from the lowest category-level median.
4.  `04_Pivot_Analysis` -- retailer, category, unit and data-quality
    summaries.
5.  `05_Commercial_Dashboard` -- KPI cards and charts.
6.  `06_Recommendations` -- findings, caveats and recommended actions.

The workbook is based on **180 retailer-category-unit summary groups**,
not all 9.5 million individual observations. The data-quality summary
flags 59 of these 180 groups for review. Where the `observations` field
is summed by status, it represents the number of underlying observations
belonging to those flagged summary groups, not the number of flagged
summary rows.

### Power BI delivery status

Power BI Desktop is the planned final reporting layer. The next stage is
to connect Power BI to the PostgreSQL analytical views, define validated
DAX measures, create interactive retailer/category/unit filters, test
KPI consistency and publish or package the report.

Until that stage is completed, describe the current charts as Google
Sheets reporting, not as a completed Power BI dashboard.

## Selected findings

-   The full source dataset contains 9,529,242 observations across five
    retailers and 11 product categories in the analysed summary.
-   The pricing summary contains 180 retailer-category-unit groups.
-   59 of the 180 summary groups were flagged for review by the defined
    data-quality checks.
-   In 20 category/unit groups where all five retailers were represented
    and each had at least 30 distinct product names, Aldi had the lowest
    sampled median in 17 groups and Morrisons in 3. This is an
    assortment-level signal, not a like-for-like product price
    conclusion.
-   The seven-day near-date benchmark covered 73 matched products.
    Results are indicative because observation dates were not
    necessarily identical.
-   Unusually high unit-price values were identified in the source data
    and treated as validation flags rather than automatically assumed to
    be genuine prices or confirmed errors.

See
[`documentation/commercial_findings.md`](documentation/commercial_findings.md)
for the detailed interpretation and caveats.

## Data quality and analytical limitations

The project applies checks for missing keys, duplicate
retailer-category-unit combinations and missing, invalid, zero or
negative selling/unit prices. A flagged record means that the relevant
group requires review; it does not automatically prove that the source
value is wrong.

Important limitations:

-   The database currently holds a 50,000-row sample, not the complete
    9.5-million-row source.
-   The 180-row pricing summary aggregates observations by retailer,
    category and measurement unit.
-   Category-level comparisons are affected by product assortment, pack
    sizes and product mix.
-   Near-date comparisons are not necessarily simultaneous.
-   Unit-price anomalies and inconsistent units can distort averages and
    rankings.
-   Findings should not be used as definitive pricing decisions without
    product-level validation.

## Business value and recommendations

1.  Use category and measurement-unit benchmarks to identify areas for
    further pricing investigation.
2.  Validate pack sizes, units and source values before making
    product-level comparisons.
3.  Prioritise the 59 flagged summary groups for data-quality review.
4.  Extend the benchmark using matched products and aligned observation
    dates.
5.  Build a Power BI reporting layer with agreed KPI definitions,
    reusable measures and clear drill-down paths.

## Reproducibility and repository structure

A recommended repository layout is:

``` text
uk-retail-market-analytics/
├── README.md
├── .gitignore
├── 01_retailer_eda.py
├── 02_pricing_analysis.py
├── profile_product_keys.py
├── data/
│   ├── raw/                  # excluded from Git
│   └── processed/
├── documentation/
│   ├── commercial_findings.md
│   └── project_report.md
└── outputs/
    ├── python_eda/
    └── pricing_analysis/
```

The raw source CSVs and environment files should not be committed. Keep
credentials in environment variables or a local `.env` file and exclude
`.env` from Git.

## Skills evidenced by this project

-   **SQL:** relational data modelling, joins, aggregations, analytical
    views and pricing analysis.
-   **Python:** large-file profiling, exploratory analysis, data-quality
    checks and reproducible outputs.
-   **Data quality:** validation rules, exception flags, review
    prioritisation and documented limitations.
-   **Reporting and visualisation:** KPI definitions, pivot analysis,
    charts and dashboard layout in Google Sheets; Power BI is the
    planned next stage.
-   **Requirements translation:** converting a commercial pricing
    question into data requirements, metrics, checks and reporting
    outputs.
-   **Communication:** explaining findings, caveats and recommended
    actions for business stakeholders.
-   **Delivery organisation:** separating work into profiling,
    modelling, analysis, reporting and documentation stages.

## Agile-style delivery approach

The work can be described as a staged, iterative portfolio delivery:

1.  Define the business question and reporting requirements.
2.  Profile source data and agree key fields and measures.
3.  Build and validate the relational data model.
4.  Develop SQL and Python analysis in manageable increments.
5.  Review outputs, exceptions and assumptions.
6.  Build the reporting layer and document stakeholder-facing insights.
7.  Validate the final report against source and analytical outputs.

This demonstrates a structured delivery approach. Do not claim formal
Scrum ceremonies or team-based Agile delivery unless you personally
carried them out.

## Author

Portfolio project developed to demonstrate practical data analysis,
business reporting and commercial insight skills.
