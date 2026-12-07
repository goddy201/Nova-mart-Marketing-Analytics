# Nova-mart-Marketing-Analytics
End-to-End Marketing Campaign Analysis and Dashboarding

## Overview
This project is an end-to-end analysis of a 100,000-record marketing campaign dataset for a fictional retailer, NovaMart. The data covers January 2024 to December 2025 and includes spend, impressions, clicks, conversions, revenue and new customers across 6 channels, 5 regions and 6 audience segments. The goal was to assess data quality, clean the data, and turn it into actionable budget recommendations through exploratory analysis and interactive dashboards.

> **Note:** The dataset is synthetic (spend was rescaled by the data provider), so absolute values such as the ~23x ROAS are illustrative. Findings are best read as relative comparisons between categories.

## Data Quality Assessment
- Checked all 15 columns for missing values, duplicates, inconsistent text and data types: none found
- Validated funnel logic (Clicks ≤ Impressions, Conversions ≤ Clicks, New Customers ≤ Conversions): 0 violations
- Found 35 records with zero conversions and 0 revenue (kept; ratios left blank to avoid divide-by-zero)
- Identified heavy right-skewed spend and revenue distributions and flagged outliers instead of deleting them
- Documented logical inconsistencies in the labels:
  - Campaign names do not match their timing (e.g., "Diwali Mega Sale" appears in every month)
  - Campaign status is unrelated to campaign date
  - The "Existing Customers" audience shows 22.9% of conversions as new customers

## Data Cleaning and Processing
- Preserved the original dataset and kept all 100,000 rows, each traceable by `Campaign_Record_ID`
- Handled divide-by-zero cases for CPA, AOV and CAC by leaving them blank instead of zero
- Added outlier flags: `Flag_High_Spend_Weak_Return` and `Flag_ROAS_Extreme`
- Engineered 21 derived columns:
  - Time: Year, Quarter, Month, Month_Num, Weekday, Is_Weekend
  - KPIs: CTR, Click_to_Conv_Rate, CPC, CPM, CPA, AOV, ROAS, Profit_Proxy, New_Cust_Share, CAC
  - Segments: ROAS_Band, Spend_Tier, Is_Zero_Conv
- Logged every step in a cleaning log and data dictionary

## Key Findings
- **Channel mix:** YouTube and Influencer take 32.6% of spend but return only 9.3% of revenue (ROAS 5.3x and 8.6x)
- **Top channels:** Google Ads generates 58.8% of revenue from 34.3% of spend; Email has the highest ROAS (46.8x) on just 2.9% of spend
- **Audience and objective:** High Value Customers (40.7x) and Retention/Retargeting campaigns (39.4x / 37.2x) far outperform Brand Awareness (6.6x)
- **Regions:** Spend is split evenly, but South returns 31.8x versus 17.2x for East
- **Seasonality:** Q4 revenue is 27-31% above Q3 on flat spend; there was no overall growth from 2024 to 2025
- **Weak tail:** Records under 5x ROAS use 23.2% of spend but produce only 2.7% of revenue

## Recommendations
- Shift a share of YouTube and Influencer budget to Google Ads and Email (scenario modeled at +2.4% to +9.5% revenue)
- Apply a pause rule to campaigns below 5x ROAS after a learning period
- Prioritize Email and Retargeting/Retention for High Value and Existing customers
- Fund regions by return and investigate why East underperforms
- Improve mobile conversion (6.3% vs 7.9% on desktop)

## Outcome
- Analysis-ready dataset with documented quality issues
- Consistent KPI definitions for ROAS, CPA, CAC, AOV and CTR
- Dashboards for channel, audience, region and time-based analysis
- Prioritized, data-backed budget recommendations

## Tools Used
Claude AI

## Excel File
- <a href = "https://github.com/goddy201/Nova-mart-Marketing-Analytics/blob/main/NovaMart_Excel_Dashboard.xlsx"> File</a>
