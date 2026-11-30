# HR Analytics Dashboard \| Employee Attrition Analysis

## Project Overview

The **HR Analytics Dashboard** is an interactive Power BI report
designed to explore employee headcount, active employees, and employee
attrition. It helps HR teams review workforce patterns and compare
attrition across departments, age groups, gender, salary slabs, job
roles, job satisfaction, and years of experience.

## Project Objectives

-   Monitor total employees, active employees, attrition count, and
    attrition rate.
-   Compare attrition across departments and salary slabs.
-   Explore workforce distribution by age group and gender.
-   Review attrition by job role and job satisfaction rating.
-   Examine attrition patterns across total years of experience.
-   Use slicers to focus the report on selected departments and age
    groups.

## Dashboard Features

### KPI Cards

-   Total Employees
-   Active Employees
-   Attrition Count
-   Attrition Rate %
-   Average Age
-   Average Experiences

### Visualizations

-   **Attrition by Department:** shows how attrition is distributed
    among departments.
-   **Attrition by Salary Slab:** compares attrition counts across
    salary bands.
-   **Attrition by Job Role & Job Satisfaction:** summarizes attrition
    across roles and satisfaction ratings.
-   **Age Group Distribution:** compares employee counts by age group
    and attrition status.
-   **Attrition by Gender:** shows attrition distribution by gender.
-   **Attrition Trend by Experience:** visualizes attrition patterns
    across years of experience.
-   **Department-wise Employee Count:** compares employee counts across
    departments.

## Interactivity

-   Department slicer for filtering the report by department.
-   Age Group slicer for filtering by age group.
-   KPI cards and charts update according to the selected filters.

## Tools Used

-   Microsoft Power BI
-   Power Query / data preparation (if used in the project)
-   Data visualization and interactive report design

> Note: Confirm the exact data-preparation tools and data source used in
> your project before publishing this README. The screenshots show the
> dashboard visuals, but do not identify the original dataset or every
> preparation step.

## Sample Observations

The screenshots demonstrate that dashboard values change when filters
are applied. For example, one filtered view shows IT with 90 employees
and 12 attritions, while another shows Operations with 512 employees and
43 attritions. These are filter-specific views and should not be treated
as overall company totals.

## How to Use

1.  Open the Power BI report (`.pbix`) in Microsoft Power BI Desktop.
2.  Use the Department and Age Group slicers to filter the dashboard.
3.  Review the KPI cards for a high-level summary.
4.  Compare the charts to explore attrition patterns by department,
    salary slab, age group, gender, job role, satisfaction, and
    experience.
5.  Clear slicer selections to return to a broader view.

## Repository Structure

A suggested structure for publishing the project:

``` text
HR-Analytics-Dashboard/
├── README.md
├── HR_Analytics_Dashboard.pbix
└── screenshots/
    ├── dashboard-overview.png
    ├── department-filter.png
    └── age-group-filter.png
```

Rename files and folders to match your actual project.

## Business Value

This dashboard can help HR stakeholders identify workforce patterns and
decide where further investigation may be useful. It supports
exploratory analysis; it does not by itself explain the causes of
attrition or prove that a factor causes employees to leave.

## Future Improvements

-   Add a clear data dictionary and document the source dataset.
-   Include a date-based attrition trend if suitable date fields are
    available.
-   Add drill-through pages for department and job role analysis.
-   Add tooltip pages and accessible color/label formatting.
-   Validate KPI definitions and document the formulas used.

## Author

**Siva**\
Power BI \| Data Analytics \| HR Analytics

------------------------------------------------------------------------

If you publish this project, include only data and screenshots you are
permitted to share. Avoid uploading confidential employee information.
