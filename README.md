# Campaign Performance Monitoring And Budget Automation

An automated marketing analytics solution built with Microsoft Excel to monitor advertising campaign performance, track budget utilisation, identify overspending and underspending, and provide visual insights through performance dashboards.

![Campaign Performance Tracker](screenshots/Performance%20Tracker.png)

## Project Overview

Managing multiple advertising campaigns across different markets, advertising formats, and budget allocations requires continuous monitoring of campaign expenditure and delivery.

This project demonstrates an integrated campaign monitoring solution comprising an automated performance tracker and a performance dashboard.

The solution provides centralised campaign visibility, automated budget calculations, delivery monitoring, performance reporting, and email notifications when predefined campaign conditions are triggered.

**Project Category:** Marketing Analytics | Advertising Analytics | Performance Reporting | Budget Automation

**Industry:** Digital Advertising | AdTech | Betting & Gaming

**Primary Tool:** Microsoft Excel

## Business Problem

Managing multiple advertising campaigns across different markets presents several operational challenges:

- Difficulty monitoring advertising expenditure across multiple campaigns.
- Risk of exceeding approved advertising budgets.
- Delayed identification of overspending and underspending.
- Limited visibility into campaign delivery against expected targets.
- Manual calculations of remaining budgets and budget utilisation.
- Time-consuming campaign performance reporting.
- Delays in communicating budget and delivery issues to relevant stakeholders.

A centralised monitoring and reporting solution was needed to improve budget control, campaign visibility, and operational efficiency.

## Project Objectives

The solution was developed to:

1. Centralise campaign performance and budget information.
2. Monitor advertising expenditure against approved budgets.
3. Automatically identify overspending and underspending.
4. Track campaign delivery against expected targets.
5. Calculate remaining budgets and budget utilisation.
6. Provide visual insights into campaign performance through dashboards.
7. Generate automated email alerts when predefined conditions are triggered.
8. Support timely, data-driven campaign management decisions.

## Solution Components

The project consists of two major components:

### 1. Automated Campaign Performance Tracker

The performance tracker serves as the operational monitoring layer, consolidating campaign expenditure, delivery metrics, and budget information.

![Campaign Performance Tracker](screenshots/Performance%20Tracker.png)

**Key Features**

- **Automated Budget Monitoring:** Tracks approved monthly budgets, actual expenditure, and remaining balances.
- **Overspending Detection:** Identifies campaigns exceeding their allocated budgets.
- **Underspending Detection:** Flags campaigns with expenditure below expected budget utilisation.
- **Campaign Delivery Monitoring:** Compares expected delivery against actual campaign delivery.
- **Automated Calculations:** Calculates daily spend, remaining budget, and percentage of budget consumed.
- **Status Classification:** Automatically categorises campaign budget status.
- **Email Notifications:** Sends automated alerts when predefined budget or delivery conditions are met.
- **Multi-Market Monitoring:** Supports campaign monitoring across different countries and advertising formats.

### 2. Campaign Performance Dashboard

The performance dashboard provides a visual summary of advertising campaign activities, allowing stakeholders to understand campaign performance, budget utilisation, and delivery trends.

<img width="3638" height="1252" alt="Performance Tracker" src="https://github.com/user-attachments/assets/8b2057ee-f302-43b1-8f63-aac6bf0ee038" />


**Dashboard Metrics & Visualisations**

- Total Approved Advertising Budget.
- Total Advertising Spend.
- Remaining Advertising Budget.
- Budget Utilisation Percentage.
- Total Impressions and Clicks.
- Campaign Delivery Performance.
- Cost Per Click (CPC).
- Campaign-Level Performance Comparison.
- Market-Level Performance Analysis.
- Overspending and Underspending Overview.

The dashboard complements the automated tracker by transforming campaign-level information into visual insights that support reporting, performance evaluation, and budget decisions.

## Key Performance Indicators (KPIs)

| KPI | Description |
|---|---|
| Monthly Budget | Approved advertising budget |
| Actual Spend | Total advertising expenditure |
| Remaining Budget | Unspent campaign budget |
| Budget Utilisation (%) | Percentage of allocated budget consumed |
| Daily Spend | Daily advertising expenditure |
| Impressions | Number of advertising impressions |
| Clicks | Total clicks generated |
| CPC | Cost per Click |
| Expected Delivery | Target campaign delivery |
| Actual Delivery | Campaign delivery achieved |
| Delivery Variance | Difference between expected and actual delivery |
| Campaign Status | Current campaign monitoring status |

## Budget Monitoring Logic

The tracker uses automated calculations and status classification to monitor advertising expenditure.

| Condition | Status |
|---|---|
| Actual spend exceeds approved budget | Over Spending |
| Actual spend is below approved budget | Under Spending |
| Actual spend equals approved budget | Budget Fully Utilised |

Conditional formatting provides visual indicators to highlight campaigns that require attention.

## Automated Email Notifications

The solution incorporates email notifications to communicate predefined campaign monitoring conditions to relevant stakeholders.

Examples include:

- Campaign budget overspending.
- Campaign expenditure requiring attention.
- Campaign delivery monitoring alerts.

This reduces reliance on manual monitoring and supports timely intervention.

## Tools & Technologies

- **Microsoft Excel:** Campaign tracking, performance reporting, calculations, and dashboards.
- **Excel Formulas:** Automated budget calculations and campaign monitoring.
- **Conditional Formatting:** Visual identification of budget and delivery status.
- **Data Validation:** Structured campaign status management.
- **Email Automation:** Automated notifications based on predefined monitoring conditions.

## Business Value

The solution supports advertising operations through:

- Improved visibility into advertising expenditure.
- Early identification of potential budget overruns.
- Better monitoring of campaign delivery.
- Reduced repetitive manual monitoring and reporting.
- Improved communication through automated email notifications.
- Centralised campaign performance reporting.
- Data-driven campaign management and budget allocation decisions.

## Repository Structure

```text
campaign-performance-budget-tracker/
│
├── README.md
│
├── screenshots/
│   ├── performance-tracker.png
│   └── performance-dashboard.png
│
├── sample-data/
│   └── sample-campaign-data.xlsx
│
└── documentation/
    └── business-requirements.md
```

## Data Privacy & Project Context

This portfolio project demonstrates practical experience in marketing analytics, programmatic advertising performance measurement, campaign budget monitoring, and reporting automation.

All client identifiers, proprietary information, and commercially sensitive data have been excluded from the portfolio demonstration.

All displayed figures are fictional and intended solely for demonstration purposes. The project does not disclose confidential campaign or client information.

## About the Author

**Blessing Ajibokun**

Marketing Technology and Performance Marketing Specialist | Marketing Data Analyst

Specialising in marketing analytics, programmatic advertising, campaign performance measurement, marketing attribution, and automation.

- LinkedIn: https://www.linkedin.com/in/ajibokunblessing/
- GitHub: https://github.com/A-BlessingTheAnalyst/
