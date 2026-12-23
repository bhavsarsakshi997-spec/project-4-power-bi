<div align="center">

<img src="images/banner.svg" width="100%" alt="HR Analytics Dashboard banner">

# Accenture India — HR Analytics & Workforce Intelligence

### Workforce Overview | Attrition & Retention | Compensation & Salary | Performance & Promotion | Executive HR Summary

**A multi-page Microsoft Power BI portfolio project that transforms HR data into interactive workforce reporting and business insights.**

![Power BI](https://img.shields.io/badge/Platform-Microsoft%20Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Domain](https://img.shields.io/badge/Domain-HR%20Analytics-5B16A6?style=for-the-badge)
![Project](https://img.shields.io/badge/Type-Business%20Intelligence-7627C7?style=for-the-badge)
![Pages](https://img.shields.io/badge/Report-5%20Dashboard%20Pages-26004D?style=for-the-badge)

</div>

---

<table align="center"><tr>
<td align="center" width="20%"><h2>🟣</h2><a href="#1-executive-hr-summary-dashboard"><b>Executive HR Summary</b></a><br><sub>Leadership view</sub></td>
<td align="center" width="20%"><h2>🔵</h2><a href="#2-performance--promotion-analytics-dashboard"><b>Performance &amp; Promotion</b></a><br><sub>Talent view</sub></td>
<td align="center" width="20%"><h2>🟢</h2><a href="#3-compensation--salary-analytics-dashboard"><b>Compensation &amp; Salary</b></a><br><sub>Pay view</sub></td>
<td align="center" width="20%"><h2>🔴</h2><a href="#4-attrition--retention-analysis-dashboard"><b>Attrition &amp; Retention</b></a><br><sub>Retention view</sub></td>
<td align="center" width="20%"><h2>🟠</h2><a href="#5-workforce-overview-dashboard"><b>Workforce Overview</b></a><br><sub>People view</sub></td>
</tr></table>

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Business Context](#-business-context)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Scope and Analytical Areas](#-scope-and-analytical-areas)
- [Technology Stack](#-technology-stack)
- [End-to-End Workflow](#-end-to-end-workflow)
- [Dashboard 1 — Executive HR Summary](#1-executive-hr-summary-dashboard)
- [Dashboard 2 — Performance & Promotion](#2-performance--promotion-analytics-dashboard)
- [Dashboard 3 — Compensation & Salary](#3-compensation--salary-analytics-dashboard)
- [Dashboard 4 — Attrition & Retention](#4-attrition--retention-analysis-dashboard)
- [Dashboard 5 — Workforce Overview](#5-workforce-overview-dashboard)
- [Filters and Interactivity](#-filters-and-interactivity)
- [KPI Dictionary and Metric Interpretation](#-kpi-dictionary-and-metric-interpretation)
- [Data Preparation and Quality](#-data-preparation-and-quality)
- [Data Model](#-data-model)
- [Dataset and CSV Preview](#-dataset-and-csv-preview)
- [Visual Design and Color System](#-visual-design-and-color-system)
- [Business Questions and Insights](#-business-questions-and-insights)
- [Business Value and Use Cases](#-business-value-and-use-cases)
- [Validation, Limitations and Responsible Use](#-validation-limitations-and-responsible-use)
- [How to Open the Project](#-how-to-open-the-project)
- [Repository Structure](#-repository-structure)
- [Future Enhancements](#-future-enhancements)
- [Conclusion](#-conclusion)
- [Author](#-author)

---

## 📌 Project Overview

The **Accenture India HR Analytics Dashboard** is a Human Resources (HR) reporting and business intelligence project developed in Microsoft Power BI. It presents workforce information through five connected analytical pages, each designed to answer a different category of HR and management questions.

Instead of relying on separate spreadsheets or manually prepared reports, the dashboard organizes important workforce measures in a visual and interactive format. KPI cards provide quick summaries, charts reveal patterns and comparisons, tables support detailed review, and slicers allow users to focus on selected departments, locations, job levels, business units, or demographic categories.

The project covers the employee lifecycle and several major HR themes:

- Workforce size, active headcount, organizational distribution, and hiring activity
- Employee attrition, retention, exit patterns, and tenure
- Payroll, salary distribution, compensation comparisons, and pay patterns
- Performance ratings, promotion activity, high performers, and training completion
- Executive-level summaries that bring selected HR measures together

The dashboard screenshots display a data-as-of date of **30 April 2025** and illustrative report figures. The final interpretation of every metric should be checked against the actual CSV source, Power BI calculations, and reporting definitions before the figures are used for formal business decisions.

## 🏢 Business Context

Human Resources teams manage a broad range of workforce information. This can include employee counts, department assignments, job levels, salary, performance ratings, training participation, promotions, employee exits, and location-level distribution.

When these measures are examined separately, it can be difficult to understand how the workforce is changing or where further analysis may be useful. A well-structured analytics report can help HR professionals and business leaders:

- See the current workforce picture in one place
- Compare results across departments and organizational units
- Track selected measures over time
- Identify groups or trends that may deserve additional investigation
- Support workforce planning, compensation reviews, learning initiatives, and talent development
- Communicate findings in a concise and consistent visual format

This dashboard is intended to support analysis and discussion. It does not, by itself, prove why a trend occurred or replace HR policy, employee context, or professional judgement.

## ❗ Problem Statement

HR data may be spread across multiple fields, tables, or reports, making it harder to quickly answer questions such as:

- How many employees are represented in the report, and how are they distributed?
- Which departments contribute the largest share of the workforce?
- How does attrition differ by department, age group, gender category, or location?
- What are the salary patterns across departments and job levels?
- How are performance ratings and promotions distributed?
- What proportion of training is completed or still pending?
- Which metrics should leadership review more closely?

The project addresses these reporting needs by arranging HR metrics into dedicated dashboard pages with a consistent design, filters, and supporting visualizations.

## 🎯 Project Objectives

1. **Create a unified HR view:** Present selected workforce metrics in a single Power BI report.
2. **Improve workforce visibility:** Make headcount and employee distribution easier to review.
3. **Explore attrition and retention:** Compare exit patterns across the dimensions available in the report.
4. **Understand compensation:** Review salary ranges, average and median salary, payroll, and group-level differences.
5. **Review talent and development:** Visualize performance, promotions, high performers, and training completion.
6. **Enable self-service analysis:** Provide slicers and visual interactions so users can investigate specific segments.
7. **Support management communication:** Use clear KPI cards, charts, scorecards, and summary insights.
8. **Maintain visual consistency:** Apply a cohesive corporate-inspired color palette, layout, and navigation style.
9. **Encourage evidence-based questions:** Use trends and comparisons to identify areas for deeper review rather than assuming causes.

## 🧭 Scope and Analytical Areas

| Analytical Area | Main Focus | Example Questions |
|---|---|---|
| Workforce | Headcount, active employees, department and location mix | Where is the workforce concentrated? |
| Attrition | Employee exits, attrition rate, age and department patterns | Which groups show comparatively higher exit activity? |
| Retention | Retained workforce and tenure indicators | What does the report show about workforce continuity? |
| Compensation | Payroll, salary bands, average, median, and highest salary | How does salary vary by role, department, or grade? |
| Performance | Rating distribution and average performance | What is the distribution of performance ratings? |
| Promotion | Promotion count, rate, and trend | How does promotion activity vary across groups or months? |
| Learning | Training completion and pending training | What is the reported training completion level? |
| Executive Reporting | Combined HR metrics and department scorecards | Which indicators should leadership explore further? |

## 🧰 Technology Stack

| Technology / Feature | Role in the Project | Notes |
|---|---|---|
| Microsoft Power BI | Report development and interactive visualization | Main BI platform shown in the project |
| CSV Dataset | HR data input | Add the exact filename and source information below |
| Power Query | Data import, cleaning, shaping, and transformation | Document the specific transformations actually performed |
| Data Model | Organizes tables and relationships for analysis | Add a screenshot and explain the real model structure |
| DAX | Measures, calculated metrics, and KPI logic | Include only the formulas used in the PBIX file |
| KPI Cards | High-level numeric indicators | Used to provide quick report summaries |
| Bar / Column Charts | Compare categories and counts | Used for department, rating, salary, and promotion comparisons |
| Line Charts | Show trends over time | Used for hiring, promotion, and attrition trends |
| Donut Charts | Display composition or proportions | Used for selected workforce and training breakdowns |
| Scatter Plot | Explore relationships between two numeric measures | Used for attrition vs. salary and salary vs. experience |
| Treemap | Compare grouped values using area | Used in department workforce cost or employee segment analysis |
| Tables / Scorecards | Provide detailed comparisons | Used for department and talent scorecards |
| Map Visuals | Present location-based metrics | Interpret carefully and verify location data and map configuration |
| Slicers / Filters | Narrow report results by selected dimensions | Exact behavior should be verified in the Power BI report |

> [!IMPORTANT]
> **Accuracy note:** Power Query, DAX, relationships, drill-through, synced slicers, or other features should only be described as implemented if they are present in the actual PBIX project. This README documents the visible dashboard design and provides a framework for adding verified implementation details.

## 🔄 End-to-End Workflow

A typical Power BI analytics workflow for this project can be documented in the following stages. Adjust the steps to match the work actually completed.

### 1. Source Data Collection

- Identify the HR CSV file or other source used for the report.
- Confirm the dataset's origin, reporting period, and whether it is real, anonymized, synthetic, or practice data.
- Understand what one row represents—for example, one employee record, one event, or one monthly snapshot.
- Identify the employee identifier and the fields used by each dashboard page.

### 2. Data Import

- Import the CSV into Power BI Desktop.
- Review the field names and data types.
- Confirm that dates, numeric values, text categories, and identifiers are interpreted correctly.
- Check that the file path will remain valid when the report is moved to another computer.

### 3. Data Cleaning and Transformation

- Review missing and blank values.
- Inspect duplicate records and decide how they should be handled based on the data grain.
- Standardize department, location, grade, job role, and gender labels where necessary.
- Check numeric salary and performance fields for incorrect formats or unexpected values.
- Prepare date and reporting-period fields needed for trends.
- Keep a record of changes so the transformation process can be explained and repeated.

### 4. Metric Definition

- Define the population included in each metric.
- Specify the reporting period and whether a KPI is a count, average, ratio, or percentage.
- Decide how active employees, exits, promotions, high performers, and training completion are classified.
- Ensure the numerator and denominator of each rate are appropriate and consistent.

### 5. Data Modeling and Calculation

- Establish relationships if the report uses multiple tables.
- Create measures or calculated columns as needed.
- Verify that filters affect the intended measures and visuals.
- Check totals at the overall and department levels.

### 6. Dashboard Design

- Arrange KPI cards near the top for quick scanning.
- Place related charts together in logical groups.
- Use tables for detailed breakdowns and summary panels for interpretation.
- Keep the page navigation, headings, typography, and color palette consistent.

### 7. Testing and Review

- Test each slicer and the Clear Filters control.
- Compare selected chart values with source data or a trusted calculation.
- Check page navigation and cross-filter interactions.
- Review text size, chart labels, accessibility, and screen fit.
- Confirm that sensitive employee information is not exposed in screenshots or published files.

## 📊 Dashboard Pages & Full Explanation

## 1. Executive HR Summary Dashboard

<img width="1265" height="715" alt="Screenshot 2026-12-23 091606" src="https://github.com/user-attachments/assets/fe8acc25-4c73-4136-8b68-b5fd18dfc828" />


![Executive HR Summary Dashboard](images/01-executive-summary.webp)

### 🎯 Purpose

The Executive HR Summary is designed as a leadership-facing overview. It combines selected workforce, attrition, compensation, promotion, and talent indicators into one page. A manager can scan the main KPI cards, review organizational comparisons, and then move to a detailed page when a metric needs more investigation.

<details>
<summary><b>📌 KPI Cards</b> (click to open)</summary>


| KPI | Meaning | How to Interpret It |
|---|---|---|
| Total Employees | Total workforce count represented by the report | Gives a high-level view of workforce size; verify whether it includes active and inactive records |
| Attrition Rate | Reported share of workforce exits | A higher rate may warrant deeper analysis by department, tenure, role, or period |
| Average Salary (LPA) | Average salary in lakh per annum for the selected population | Compare with median and group-level values to understand salary distribution |
| Promotion Rate | Reported proportion of employees promoted | Review alongside eligibility, job level, time period, and employee population |
| High Performers | Count of employees meeting the report's high-performer definition | Check the rating threshold and time window used for classification |


</details>

<details>
<summary><b>📊 Visuals and Their Business Purpose</b> (click to open)</summary>


**Employee Lifecycle Funnel**

The funnel presents stages such as Applicants, Interviews, Offers, Joined, and Retained/Active employees. It gives a visual overview of movement through the hiring pipeline. The conversion percentages between stages can help identify where the pipeline narrows. Funnel values must be checked to confirm that the stages use a consistent cohort and time period; otherwise, conversion rates may not be directly comparable.

**Workforce Cost by Department**

The treemap compares workforce cost across department groups. Larger blocks represent larger values in the visual's chosen measure. It helps identify which departments account for a greater share of total cost, but a large block does not automatically indicate inefficiency—it may simply reflect a larger team or different job mix.

**Attrition Rate vs. Average Salary**

The scatter plot places departments against two measures: attrition rate and average salary. It can help users explore whether departments with different salary levels also show different exit patterns. The chart is exploratory; correlation does not establish that salary causes attrition. Department size, role mix, tenure, workload, location, and other factors may influence the pattern.

**Employee Distribution by Location**

The map presents workforce distribution across selected locations. It supports regional planning and helps show where employees are concentrated. Confirm that map values represent headcount or the stated metric, and that location names are correctly geocoded.

**Department Health Scorecard**

The scorecard combines measures such as attrition, average salary, average performance rating, promotion rate, training completion, and a health score. It makes department-level comparison easier. The meaning and calculation of any composite health score should be documented; a score should not be treated as an objective judgement about a department without a transparent methodology.

**Executive Insights Strip**

The insight strip summarizes selected report observations, such as workforce growth, attrition movement, salary change, promotion activity, high-performer count, and training completion. Each statement should be dynamically tied to the report or validated against the current dataset before being presented as a fact.


</details>

<details>
<summary><b>💼 Executive Use Case</b> (click to open)</summary>


Leadership can use this page to identify which HR indicators are changing, compare departments at a high level, and decide where a deeper review is needed. The detailed dashboard pages provide the supporting analysis.


</details>

## 2. Performance & Promotion Analytics Dashboard

![Uploading Screenshot 2026-12-23 091827.png…]()



### 🎯 Purpose

This page focuses on employee performance, promotion activity, high performers, and training participation. It is intended to help HR and management review talent patterns and development activity across departments, locations, grades, and business units.

<details>
<summary><b>🔎 Filters Shown</b> (click to open)</summary>


- Department
- Location
- Grade
- Business Unit
- Clear Filters control

The visible filters allow the report user to focus the analysis on a selected organizational segment. Confirm whether the filters apply only to this page or are synchronized across the report.


</details>

<details>
<summary><b>📌 KPI Cards</b> (click to open)</summary>


| KPI | Meaning | Analytical Value |
|---|---|---|
| Average Performance Rating | Mean performance rating in the selected population | Summarizes the overall rating level; distribution and rating policy are also important |
| Promotion Rate | Percentage of employees promoted under the report definition | Supports comparison of promotion activity across groups |
| High Performers | Number of employees classified in the high-performer group | Shows the size of the reported top-performance segment |
| Training Completion % | Percentage of training completion | Indicates reported learning completion, not necessarily learning effectiveness |


</details>

<details>
<summary><b>📊 Visuals and Their Business Purpose</b> (click to open)</summary>


**Performance Rating Distribution**

The column chart displays employee counts across performance rating levels. It helps reveal whether ratings are concentrated in particular categories or spread across the scale. Rating distributions should be reviewed with the organization's performance framework and review process in mind.

**Promotions by Department**

The horizontal bar chart compares promotion counts across departments. It makes it easy to see where the report records more or fewer promotions. Counts should ideally be viewed alongside department headcount and promotion eligibility, since larger teams may naturally produce more promotions.

**Training Completion Analysis**

The donut chart divides training activity into completed and pending categories. It provides a quick view of completion progress. Completion alone does not measure course quality, knowledge retention, or job impact; those require additional information.

**Performance by Location (High Performers)**

The map presents high-performer counts or the performance measure shown for each location. It can support location-level talent distribution analysis. Validate location-level sample sizes before comparing regions.

**Promotion Trend**

The line chart displays promotion activity over time. It helps users observe monthly or quarterly changes, peaks, and quieter periods. The reporting period and whether the trend shows counts or rates should be stated clearly.

**Talent Scorecard — Department to Team Drill-Down**

The table groups data by department and team and includes measures such as employee count, average rating, promotions, promotion rate, training completion, high-performer count, and high-performer percentage. It is useful for detailed comparison and can support follow-up questions about teams or departments. Interpret the values with appropriate context and avoid making individual employment decisions based solely on aggregate dashboard metrics.

**Key Insights Panel**

The panel summarizes observations about rating changes, promotion rates, training completion, location-level high-performer counts, and high-performer growth. Validate the insight text and time comparisons against the actual report measures.


</details>

<details>
<summary><b>💼 Performance & Promotion Use Case</b> (click to open)</summary>


HR teams can use the page to review rating patterns, examine promotion activity, monitor learning participation, and identify where additional context or process review may be useful. It can inform talent development conversations but should not replace fair, transparent, and human-reviewed performance processes.


</details>

## 3. Compensation & Salary Analytics Dashboard

<img width="1265" height="720" alt="Screenshot 2026-12-23 091801" src="https://github.com/user-attachments/assets/6dc83447-5ea4-453c-afca-933796bbb862" />


### 🎯 Purpose

This page explores compensation patterns across salary bands, departments, job levels, locations, experience, and gender categories. It presents both high-level payroll indicators and more detailed salary distribution visuals.

<details>
<summary><b>🔎 Filters Shown</b> (click to open)</summary>


- Department
- Job Level
- Grade
- Location
- Clear Filters control


</details>

<details>
<summary><b>📌 KPI Cards</b> (click to open)</summary>


| KPI | Meaning | Analytical Value |
|---|---|---|
| Total Payroll | Total payroll amount represented in the report | Helps review workforce compensation cost; confirm the time basis and included pay components |
| Average Salary (LPA) | Mean salary for the selected employee population | Useful for broad comparison, but can be affected by very high or low values |
| Highest Salary (LPA) | Highest salary value in the selected data | Provides a top-end reference; not a measure of typical compensation |
| Median Salary (LPA) | Middle salary value when records are ordered | Often gives a more robust view of typical salary than the mean |
| Employees Covered | Number of employees included in the compensation analysis | Helps users understand the population behind the salary statistics |


</details>

<details>
<summary><b>📊 Visuals and Their Business Purpose</b> (click to open)</summary>


**Salary Distribution (LPA)**

The salary-band chart groups employees into ranges and displays how many employees fall within each band. It helps reveal the concentration of salaries and the overall shape of compensation distribution. Bands should be defined consistently, and the axis should clearly indicate the unit.

**Average Salary by Department**

The horizontal bar chart compares average salary across departments. It can support budget reviews and compensation comparisons. Department-level averages may differ due to role mix, seniority, location, experience, and sample size; they should not be interpreted as evidence of unfairness or efficiency without further analysis.

**Average Salary by Job Level**

The chart compares salary averages across levels such as Analyst, Senior Analyst, Consultant, Manager, Senior Manager, Director, and Partner. It helps explore how compensation varies with organizational seniority. Ensure job level labels are ordered logically and are consistent with the actual grade structure.

**Salary vs. Experience**

The scatter plot places years of experience against salary and may use color to indicate performance categories. It can help explore the relationship between experience and pay, and highlight broad patterns or outliers for further investigation. Experience alone does not explain salary; job role, level, location, skills, and other factors can matter.

**Salary by Location**

The map displays average salary by location. It can support regional compensation review and location-level comparison. Validate location counts and consider local market and cost context before drawing conclusions.

**Salary by Gender**

The donut or comparison visual shows the salary averages for the gender categories represented in the source. It can help prompt further pay-equity analysis, but a simple average difference is not a complete pay-gap assessment. A responsible analysis would also consider job level, role, tenure, experience, location, hours, and sample size, while protecting privacy.

**Compensation Summary by Department and Job Level**

The table presents a more detailed view of compensation by department and job level, including employee count, total payroll, average salary, median salary, minimum salary, and maximum salary. This is useful for checking summary figures and comparing groups at a finer level.

**Key Insights Panel**

The panel highlights selected salary patterns, department averages, location comparisons, and reported pay differences. Insight statements should be refreshed and verified against the chosen filters and dataset.


</details>

<details>
<summary><b>💼 Compensation Use Case</b> (click to open)</summary>


The page can support payroll overview, salary structure review, workforce cost analysis, and further investigation of compensation differences. It is an analytical aid, not a standalone compensation policy or pay-equity conclusion.


</details>

## 4. Attrition & Retention Analysis Dashboard

<img width="1267" height="710" alt="Screenshot 2026-12-23 091704" src="https://github.com/user-attachments/assets/9f50ad6e-d330-449a-8c61-fd51087c7de6" />


### 🎯 Purpose

This page explores employee exits and workforce retention. It allows users to compare attrition patterns by department, age group, gender category, location, and time, helping identify areas that may need deeper review.

<details>
<summary><b>🔎 Filters Shown</b> (click to open)</summary>


- Year
- Department
- Location
- Job Role
- Gender
- Clear Filters control


</details>

<details>
<summary><b>📌 KPI Cards</b> (click to open)</summary>


| KPI | Meaning | Analytical Value |
|---|---|---|
| Total Attritions | Count of employee exits in the selected reporting context | Indicates the number of recorded exits; interpret alongside workforce size |
| Attrition Rate | Exit percentage calculated by the report | Enables comparison when the denominator and period are consistent |
| Retention Rate | Retained percentage under the report's definition | Provides a complementary view of workforce continuity |
| Average Exit Tenure | Average time in service for employees who left | Helps examine whether exits are concentrated at particular tenure stages |


</details>

<details>
<summary><b>📊 Visuals and Their Business Purpose</b> (click to open)</summary>


**Attrition by Department**

The bar chart compares exit counts by department. It helps identify where the largest number of exits is recorded. Counts alone do not show risk: department headcount should also be considered, and rates may be more informative for comparing differently sized departments.

**Attrition by Age Group**

The chart groups exits into age bands. It can show how exit counts are distributed across the displayed age categories. Age-based differences require careful interpretation and should not be used to stereotype employees or make employment decisions.

**Attrition Trend**

The line chart shows recorded attrition counts over months or quarters. It helps review changes over time, including increases, decreases, or recurring patterns. Check whether the visual uses counts, rates, or a rolling period, and whether the reporting period is complete.

**Attrition by Gender**

The donut chart presents the exit distribution across gender categories in the dataset. It is a descriptive breakdown, not a direct comparison of attrition risk unless it uses appropriate group-specific denominators.

**Attrition by Location (Map)**

The map displays attrition-related values across locations. It can support regional comparison and follow-up analysis. A location with more exits may also have a larger workforce, so headcount and rates should be considered together.

**High-Risk Employee Segment Analysis**

The treemap divides selected employee segments into blocks, with size or color representing the displayed attrition-related measure. It can help identify segments that merit investigation. The dashboard's segment labels and metric definition should be verified; the visualization should not be treated as an individual employee risk prediction unless a validated model and appropriate governance exist.

**Attrition Detail by Department**

The table compares department-level attrition measures and may include attrition count, attrition rate, average exit tenure, and changes versus a previous period. It provides a more precise reference for department comparisons and supports checking the charts.

**Key Insights Panel**

The panel summarizes selected patterns such as changes in attrition rate, department-level exit counts, age-group distribution, location observations, and tenure changes. Confirm the calculations and time comparisons before presenting these as final findings.


</details>

<details>
<summary><b>💼 Attrition & Retention Use Case</b> (click to open)</summary>


HR teams can use this page to identify where exits are concentrated and decide which additional questions to investigate—for example, onboarding, role expectations, manager support, career progression, compensation, workload, or employee experience. These are possible investigation areas, not causes established by the charts.


</details>

## 5. Workforce Overview Dashboard

<img width="1282" height="712" alt="Screenshot 2026-12-23 091641" src="https://github.com/user-attachments/assets/e032d6ce-2de7-4c6a-bacc-efa11fbd79ba" />


The Workforce Overview is the primary page for understanding workforce size, active headcount, organizational distribution, location mix, and hiring activity. It provides a starting point for exploring the employee population represented in the report.

<details>
<summary><b>🔎 Filters Shown</b> (click to open)</summary>


- Year
- Quarter
- Department
- Business Unit
- Location
- Job Level
- Gender
- Clear Filters control


</details>

<details>
<summary><b>📌 KPI Cards</b> (click to open)</summary>


| KPI | Meaning | Analytical Value |
|---|---|---|
| Total Employees | Overall employee count in the report | Provides a top-level workforce size measure |
| Active Employees | Employee count classified as active | Helps distinguish active workforce from other employee statuses |
| Attrition Rate | Reported workforce exit rate | Adds a workforce stability indicator to the overview |
| Average Tenure | Average length of employee service | Provides context about workforce experience and continuity |
| Gender Ratio | Ratio between the displayed gender categories | Summarizes workforce composition; check the included categories and definitions |


</details>

<details>
<summary><b>📊 Visuals and Their Business Purpose</b> (click to open)</summary>


**Employee Distribution by Department**

The column chart compares headcount across departments. It helps users see which departments contain more employees and how the organizational workforce is distributed. Counts can be complemented with percentage of total workforce for easier comparison.

**Employee Distribution by Location**

The map presents employee counts and may also show attrition or workforce-share information by location. It supports regional planning and helps identify workforce concentration. Check map labels, value units, and geocoding accuracy.

**Workforce Composition**

The donut chart displays the composition of the workforce across the gender categories shown. It gives a quick proportional overview. The categories and percentages should reconcile to the employee population selected by the report filters.

**Hiring Trend**

The line chart shows hiring activity over time. It can help review month-to-month or quarter-to-quarter movement and identify periods with higher or lower hiring. Clarify whether the chart measures new hires, joined employees, or another recruitment event.

**Workforce Summary by Business Unit and Department**

The matrix or table provides detailed headcount and workforce measures by business unit and department. It may include employee count, percentage of total, attrition rate, average salary, and average experience. It supports detailed comparisons and helps users validate the higher-level charts.

**Key Insights Panel**

The panel highlights selected observations such as workforce growth, department concentration, location distribution, and average tenure. These statements should respond to report filters or be validated as fixed snapshot commentary.


</details>

<details>
<summary><b>💼 Workforce Overview Use Case</b> (click to open)</summary>


The page can support headcount review, workforce planning, organizational distribution analysis, and hiring discussions. It is the natural entry point for users who want to understand the employee population before exploring a more specialized HR topic.


</details>

## 🔎 Filters and Interactivity

Slicers shown across the dashboard pages include reporting year, quarter, department, business unit, location, job level, grade, job role, and gender. The exact slicers vary by page.

### How Filters Help

- **Department:** Focus on one department or compare organizational groups.
- **Location:** Explore geographic workforce, salary, performance, or attrition patterns.
- **Year / Quarter:** Review changes over time or isolate a reporting period.
- **Business Unit:** Compare broader organizational divisions.
- **Job Level / Grade:** Explore seniority and compensation or talent patterns.
- **Job Role:** Review role-specific trends where that field is available.
- **Gender:** Examine descriptive workforce or HR metric breakdowns while observing privacy and fair-use safeguards.
- **Clear Filters:** Return the report to its default filter state, if implemented as shown.

### Suggested User Interaction Flow

1. Start with the default dashboard view and read the KPI cards.
2. Select a department, location, or period using the slicers.
3. Observe how the charts and tables respond.
4. Compare a segment with the overall result or another segment.
5. Use detailed tables to verify values and identify follow-up questions.
6. Clear filters before starting a new comparison.

> [!WARNING]
> Do not claim that slicers are synchronized, that drill-through exists, or that all visuals cross-filter each other unless these behaviors have been tested in the actual Power BI report.

## 📚 KPI Dictionary and Metric Interpretation

This section explains common metric names visible in the dashboard. The exact calculation should be taken from the actual Power BI measure or source-data definition.

| Metric | Plain-English Explanation | Common Calculation Concept | Important Check |
|---|---|---|---|
| Total Employees / Headcount | Number of employee records or distinct employees included | Count or distinct count of employee key | Confirm record grain and status inclusion |
| Active Employees | Employees marked active in the selected context | Count of active employee records or distinct active IDs | Confirm active status definition |
| Attrition Count | Number of recorded exits | Count of exit records or distinct exited employees | Confirm event period and duplicates |
| Attrition Rate | Share of workforce leaving | Exits divided by a defined average or starting workforce | Use a consistent denominator and period |
| Retention Rate | Share of employees retained | Retained population divided by defined starting population | Confirm cohort and time window |
| Average Tenure | Mean service duration for the selected population | Average of tenure values | Confirm units and whether active or exited staff are included |
| Average Exit Tenure | Mean service duration among employees who exited | Average tenure for exited employees | Check exit population and units |
| Average Salary | Mean salary value | Sum of salary divided by included employee count | Confirm annual/monthly basis and currency |
| Median Salary | Middle salary in ordered salary values | Median of salary column | Confirm treatment of missing salary values |
| Highest Salary | Maximum salary in the selected population | Maximum of salary column | Confirm units and employee population |
| Total Payroll | Sum of included payroll or salary amounts | Sum of payroll field or defined compensation measure | Confirm time basis and included pay components |
| Promotion Count | Number of employees or events recorded as promoted | Count of promotion records or distinct promoted employees | Avoid double counting multiple events |
| Promotion Rate | Share of employees promoted | Promoted employees divided by defined eligible or total population | Document eligibility and time window |
| Average Performance Rating | Mean rating for the selected employee population | Average of numeric rating field | Understand rating scale and review cycle |
| High Performers | Count of employees meeting a threshold or category | Count based on documented rating rule | State threshold and time period |
| Training Completion | Reported completion share | Completed training divided by defined training population | Clarify employee-based vs. course-based denominator |
| Gender Ratio | Relative size of the displayed gender groups | Group counts or percentages | Include source categories and avoid assuming omitted groups are zero |

### Example Formula Concepts

The following are **illustrative formula concepts only**, not verified DAX from this project. Replace them with the measures used in the PBIX file.

- Attrition Rate = Exits during the period ÷ defined workforce base × 100
- Retention Rate = Retained employees in the defined cohort ÷ starting cohort × 100
- Promotion Rate = Promoted employees ÷ defined eligible employee population × 100
- Training Completion % = Completed training population ÷ defined training population × 100
- Average Salary = Total included salary ÷ number of employees with valid salary values

Different organizations may use different definitions. The metric's numerator, denominator, period, employee population, and treatment of missing values should be stated before comparing results.

## 🧹 Data Preparation and Quality

A reliable dashboard depends on clean, well-defined source data. Use this section to document the exact cleaning steps performed in Power Query or another tool.

### Recommended Data Quality Checks

| Check | Why It Matters | What to Document |
|---|---|---|
| Column names | Clear names make the report easier to maintain | Original and standardized field names |
| Data types | Incorrect types can break calculations and visuals | Date, text, whole number, decimal, currency, etc. |
| Missing values | Blanks may affect averages, counts, and rates | Fields with blanks and how they were handled |
| Duplicate rows | Duplicates may inflate employee counts or payroll | Duplicate logic and removal/retention decision |
| Employee identifiers | A unique key supports reliable employee counting | Key field and uniqueness check |
| Category consistency | Different spellings can split a department or location | Standardization mapping |
| Date validity | Dates drive trend analysis and period filters | Valid range and date field definitions |
| Salary validation | Salary values need consistent units and currency | Salary unit, currency, outlier review |
| Metric reconciliation | KPI totals should match source-level calculations | Checks performed and any known differences |
| Privacy | Employee data can be sensitive | Masking, aggregation, and access precautions |

### Data Cleaning Notes to Complete

- **Source file:** `Add exact CSV filename`
- **Rows before cleaning:** `Add verified row count`
- **Rows after cleaning:** `Add verified row count`
- **Columns used:** `Add actual fields`
- **Missing-value handling:** `Describe actual approach`
- **Duplicate handling:** `Describe actual approach`
- **Category standardization:** `Describe actual mappings`
- **Calculated fields / measures:** `List actual measures`
- **Validation performed:** `Describe checks against the source`

Do not state that a cleaning operation was performed unless it was actually completed. If no rows were removed or no missing values were found, document that result instead.

## 🧩 Data Model

The dashboard's actual data model should be explained from the Power BI Model view. A model image has not yet been provided in the project materials, so the placeholder below is ready for your screenshot.

### Model Image

**Add the Power BI Model view screenshot to:** `images/data-model.png`

<img width="895" height="718" alt="Screenshot 2026-12-23 092219" src="https://github.com/user-attachments/assets/da3b0354-0a86-491f-a32d-4662af79e2f9" />


### Model Documentation to Complete

| Model Detail | Verified Project Information |
|---|---|
| Number of tables | `Add actual table count` |
| Main / fact table | `Add actual table name` |
| Dimension tables | `Add actual dimension names, if any` |
| Employee key | `Add employee ID or key field` |
| Relationship keys | `Add actual key fields` |
| Relationship cardinality | `Add one-to-many / many-to-one / other` |
| Filter direction | `Add actual relationship direction` |
| Date table | `Confirm whether a date table exists` |
| Measures | `List important actual DAX measures` |

### How a Data Model Supports Analysis

When a report contains multiple tables, relationships allow measures and visuals to combine relevant information while respecting filter context. A well-designed model can reduce ambiguity, improve calculation consistency, and make report maintenance easier. If the report uses one flat CSV table, describe that structure honestly; do not present a star schema or relationships that are not present.

## 📁 Dataset and CSV Preview

The report is based on HR-related source data used to analyze workforce, attrition, compensation, performance, promotion, and training measures. The actual dataset schema, source, and record count should be documented from the original file.

### CSV Screenshot

**Add a screenshot of the CSV preview to:** `images/csv-preview.png`

![CSV Dataset Preview — add screenshot](images/csv-preview.png)

### Dataset Profile

| Dataset Attribute | Detail to Add |
|---|---|
| File name | `your-HR-data.csv` |
| Source | `Add dataset source or explain if synthetic / practice data` |
| Rows | `Add actual number of rows` |
| Columns | `Add actual number of columns` |
| Reporting period | `Add actual dates or period` |
| Data grain | `One row per employee / event / snapshot — confirm actual` |
| Unique identifier | `Add actual key field if available` |
| Main categories | `Department, location, grade, role, etc. — confirm actual columns` |
| Measures supported | `List fields used for the report` |
| Data privacy | `Explain whether data is public, synthetic, anonymized, or approved for sharing` |

### Example Field Dictionary Template

| Field | Description | Data Type | Used In |
|---|---|---|---|
| Employee ID | Unique employee reference, if available | Text / integer | Headcount and employee-level grouping |
| Department | Employee's department | Text | Workforce, attrition, compensation, talent |
| Location | Employee's work location | Text | Location maps and comparisons |
| Job Role | Role or position category | Text | Attrition and role analysis |
| Grade / Job Level | Organizational level | Text / category | Compensation and performance |
| Salary | Salary value and its defined unit | Decimal / currency | Compensation analysis |
| Tenure / Experience | Service duration or experience value | Decimal / integer | Workforce and salary analysis |
| Performance Rating | Rating assigned in the review framework | Numeric / category | Performance analytics |
| Promotion Status / Date | Promotion indicator or event date | Category / date | Promotion measures and trends |
| Training Status | Completion or pending indicator | Category | Training completion analysis |
| Exit / Attrition Status | Employee exit indicator or event | Category / date | Attrition and retention |

> [!NOTE]
> This is a **documentation template**, not a confirmed list of CSV columns. Keep only fields that exist in your dataset and update the descriptions to match their real definitions.

## 🎨 Visual Design and Color System

The report uses a corporate-inspired **dark purple, purple, white, and light lavender** theme. The strong sidebar creates a clear navigation area, while the light report canvas keeps data visuals readable. Purple is used as the main brand accent, with green, amber, and red reserved for status or comparison indicators.

### Suggested Color Palette

| Design Role | Color | Hex |
|---|---|---|
| Deep Purple / Sidebar | Dark purple | ![](https://img.shields.io/badge/-%20%20%20%20-26004D?style=flat-square) `#26004D` |
| Primary Purple | Main brand accent | ![](https://img.shields.io/badge/-%20%20%20%20-5B16A6?style=flat-square) `#5B16A6` |
| Accent Purple | Chart highlights | ![](https://img.shields.io/badge/-%20%20%20%20-7627C7?style=flat-square) `#7627C7` |
| Lavender | Secondary chart accent | ![](https://img.shields.io/badge/-%20%20%20%20-B58AE0?style=flat-square) `#B58AE0` |
| Light Lavender | Soft card or background tint | ![](https://img.shields.io/badge/-%20%20%20%20-F3EAFB?style=flat-square) `#F3EAFB` |
| White | Main canvas / visual background | ![](https://img.shields.io/badge/-%20%20%20%20-FFFFFF?style=flat-square) `#FFFFFF` |
| Dark Text | Titles and important labels | ![](https://img.shields.io/badge/-%20%20%20%20-25212B?style=flat-square) `#25212B` |
| Gray Text | Supporting labels | ![](https://img.shields.io/badge/-%20%20%20%20-77727F?style=flat-square) `#77727F` |
| Green | Positive / favorable indicator | ![](https://img.shields.io/badge/-%20%20%20%20-238636?style=flat-square) `#238636` |
| Amber | Caution / mid-range indicator | ![](https://img.shields.io/badge/-%20%20%20%20-E3A008?style=flat-square) `#E3A008` |
| Red | Attention / unfavorable indicator | ![](https://img.shields.io/badge/-%20%20%20%20-D92D20?style=flat-square) `#D92D20` |

These values are a suggested palette based on the screenshots' visual style, not a confirmed export of the Power BI theme. Replace them if the report uses different exact color codes.

### Formatting Principles

- Keep the left navigation panel dark and consistent across pages.
- Use white or very light backgrounds for the main canvas and visual cards.
- Apply purple to key chart series, KPI icons, headings, and selected navigation states.
- Use a consistent title hierarchy: page title, visual title, KPI label, supporting text.
- Keep KPI cards aligned and similar in size where possible.
- Use restrained shadows, borders, and rounded corners so the report feels clean rather than crowded.
- Keep chart titles short and descriptive; show units on axes where appropriate.
- Use a consistent number format, such as comma-separated headcount, percentages with a clear decimal policy, and salary with LPA or currency labels.
- Use green, amber, and red only when their meaning is clear and consistent.
- Make tables readable at the intended display size and avoid excessively small text.
- Ensure color is not the only way to communicate a status; add labels, symbols, or tooltips where possible.
- Check contrast and accessibility, especially for purple text on lavender backgrounds.

## 💡 Business Questions and Insights

The dashboard can help investigate the following questions. These are analytical prompts; actual findings should be stated only after validating the data and filters.

### Workforce Questions

- Which departments have the largest employee populations?
- Which locations account for the greatest workforce share?
- How does active headcount compare with total headcount?
- How does hiring activity change over the reporting period?
- What does average tenure indicate about workforce experience?

### Attrition and Retention Questions

- Which departments record the most exits by count?
- Which departments show higher attrition rates after considering headcount?
- How does exit activity vary across age bands, roles, locations, and periods?
- Is exit tenure concentrated at particular service stages?
- What additional employee-experience or operational factors should be investigated?

### Compensation Questions

- How are employees distributed across salary bands?
- Which departments or job levels have higher reported average salaries?
- How does salary vary by experience and location?
- How do mean and median salary compare?
- Are observed pay differences explained by role, level, tenure, location, or other factors that need further analysis?

### Performance and Development Questions

- How are performance ratings distributed?
- How does promotion activity vary by department or month?
- What is the reported training completion level?
- Which departments or teams have higher high-performer counts?
- Are promotion counts being compared fairly relative to employee population and eligibility?

### Executive Questions

- Which HR indicators should be prioritized for deeper analysis?
- Are workforce size, attrition, salary, promotion, and training measures moving in the same or different directions?
- Which department comparisons require additional context?
- What data or business process would help explain a pattern more clearly?

## 🏆 Business Value and Use Cases

| Stakeholder | Potential Use | Dashboard Support |
|---|---|---|
| HR Leadership | Review workforce indicators and priorities | Executive HR Summary |
| Workforce Planning | Understand headcount and location distribution | Workforce Overview |
| HR Operations | Track employee exits and retention patterns | Attrition & Retention |
| Compensation Team | Review payroll and salary distributions | Compensation & Salary |
| Talent Management | Explore performance, promotion, and training metrics | Performance & Promotion |
| Department Managers | Compare selected department or team indicators | Filters and scorecards |
| Business Analysts | Validate trends, compare segments, and prepare follow-up analysis | All pages and tables |

### Potential Benefits

- A consistent reporting experience across multiple HR topics
- Faster visual review of selected workforce indicators
- Easier comparison across departments and locations
- A structured starting point for HR questions and deeper analysis
- Improved communication of workforce patterns to non-technical audiences
- A portfolio demonstration of Power BI report design and HR analytics concepts

These are intended benefits of the dashboard design. Actual time savings, accuracy improvements, or business outcomes should be measured rather than assumed.

## 🧪 Validation, Limitations and Responsible Use

### Validation Checklist

- [ ] Confirm employee count against the source dataset and intended employee population.
- [ ] Validate attrition count, attrition rate, and retention rate definitions.
- [ ] Confirm salary units, currency, period, and included pay components.
- [ ] Check average and median salary against source-level calculations.
- [ ] Verify performance rating scale and high-performer threshold.
- [ ] Confirm promotion eligibility, count logic, and reporting period.
- [ ] Validate training completion denominator and category definitions.
- [ ] Test slicers, Clear Filters, navigation, and visual interactions.
- [ ] Check that each insight statement updates correctly or is clearly labeled as a fixed snapshot.
- [ ] Review map location labels and geocoding.
- [ ] Confirm screenshots do not expose personal or confidential employee information.

### Limitations

- Dashboard visuals summarize data; they do not establish causal relationships.
- KPI values depend on the definitions, time periods, and population selected.
- Department and location counts may be influenced by group size.
- Average salary and rating values can hide variation within a group.
- A composite department health score requires transparent calculation and validation.
- The screenshot-based project description does not confirm the exact CSV schema, DAX measures, data model, or cleaning steps.
- The report's values and insight statements should be refreshed and validated before formal use.

### Responsible Use

- Use aggregate reporting where possible and protect employee-level data.
- Avoid publishing employee identifiers, personal records, or confidential salary details.
- Do not use demographic breakdowns to stereotype or disadvantage employees.
- Treat attrition and performance patterns as prompts for further review, not as proof about individuals.
- Keep human review, fair processes, and business context central to HR decisions.

## 🚀 How to Open the Project

1. Download or clone the repository.
2. Open the Power BI `.pbix` file in Power BI Desktop. Add the PBIX to the repository or provide a separate project link if sharing is permitted.
3. Check that the source CSV path is correct on your computer.
4. Refresh the data if required and review any refresh warnings.
5. Navigate through the five dashboard pages.
6. Use the slicers to explore different departments, locations, periods, grades, roles, and categories.
7. Clear filters to return to the default report state.

**Power BI report link:** `Add your PBIX file or project link here`

**Dataset link / source note:** `Add approved source or dataset description here`

## 📂 Repository Structure

```text
Accenture-HR-Analytics/
├── README.md
├── images/
│   ├── 01-executive-summary.webp
│   ├── 02-performance-promotion.webp
│   ├── 03-compensation-salary.webp
│   ├── 04-attrition-retention.webp
│   ├── 05-workforce-overview.webp
│   ├── data-model.png          # Add your Power BI Model screenshot
│   └── csv-preview.png         # Add your CSV screenshot
└── Accenture-HR-Analytics.pbix  # Add PBIX if sharing is permitted
```

## 🔮 Future Enhancements

Possible next steps, if supported by the source data and project requirements:

- Add a dedicated date table and time-intelligence measures.
- Document all KPI formulas and business definitions in a measure dictionary.
- Add drill-through pages for department or location detail.
- Add tooltip pages with metric definitions and supporting context.
- Include workforce percentage alongside department headcount counts.
- Compare attrition counts and rates together to account for group size.
- Add data-quality indicators or a refresh status note.
- Improve accessibility with clear labels, contrast checks, and alternative visual cues.
- Add a documented data model and source-to-report lineage diagram.
- Add an executive narrative that updates from validated measures.
- Include a data dictionary and a short methodology section for reproducibility.
- Add report navigation guidance and a short user guide.

## 📝 Conclusion

The **Accenture India HR Analytics Dashboard** brings together five analytical views—Workforce Overview, Attrition & Retention, Compensation & Salary, Performance & Promotion, and Executive HR Summary—into a consistent Power BI reporting experience.

The project demonstrates how workforce data can be organized into KPI cards, trend charts, category comparisons, maps, scorecards, and filters to support structured analysis. Each page has a distinct purpose: understand the workforce, explore employee exits, review compensation, examine talent development, or summarize HR performance for leadership.

The dashboard's greatest value is as a clear starting point for evidence-based questions. Reliable definitions, data validation, privacy protection, and human interpretation remain essential when turning visual patterns into business decisions.

<div align="center">

**Turning workforce data into meaningful HR insights.**

</div>

## 👤 Author

**Your Name**  
Power BI | Data Analytics | Business Intelligence

- GitHub: `Add your GitHub profile`
- LinkedIn: `Add your LinkedIn profile`
- Portfolio: `Add your portfolio link`

---

<div align="center">

*Project documentation prepared for portfolio and learning purposes. Update placeholders and validate all dataset-specific details before publication.*

</div>
