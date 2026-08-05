# Walmart Sales Analysis

## Overview
Comprehensive analysis of 6,435 weekly sales records across 45 Walmart stores from May 2010 to July 2028. This project demonstrates Excel data analysis, visualization, and business intelligence skills.

## Objective
Identify key drivers of retail sales and provide actionable insights for business planning and decision-making.

## Dataset
- Records: 6,435 weekly sales observations
- Stores: 45 store locations
- Time Period:*May 2010 - July 2028 (18+ years)
- Columns: Store, Date, Weekly_Sales, Holiday_Flag, Temperature, Fuel_Price, CPI, Unemployment

## Analysis Performed

### Data Preparation
- Cleaned and validated 6,435 rows of data
- Added 7 calculated columns:
  - Sales_Millions (revenue in millions)
  - Holiday_Label (Holiday Week / Regular Week)
  - Temperature_Category (Cold / Moderate / Hot)
  - Gas_Price_Category (High / Low)
  - Year, Quarter, Month (time components)

### Pivot Tables (11 total)
- Store Performance: Ranked all 45 stores by sales
- Holiday Impact (SUM & AVG): Holiday vs regular week comparison
- Temperature Impact (SUM & AVG): Sales by weather conditions
- Gas Price Impact (SUM & AVG): Fuel price relationship
- Yearly Growth (SUM & AVG): Year-over-year trends
- Quarterly Performance: Seasonal patterns

### Visualizations
- 8 visual charts (bar, column, line)
- Interactive dashboard with 4 KPI cards
- Clear titles and professional formatting

## Key Findings

### 1. Holiday Impact
- Holiday weeks generate 7.8% higher sales ($1.12M vs $1.04M)
- Each holiday week adds ~$81,632 in revenue
- Strategic implication: Holidays are critical for profitability

### 2. Seasonality & Temperature
- Cold weeks drive 9% higher sales than hot weeks
- Clear seasonal pattern with winter (cold + holidays) as strongest season
- Strategic implication: Focus inventory and staffing on fall/winter months

### 3. Store Performance
- Top store generates 6.9x more revenue than bottom store
- 40%+ performance variance across stores
- Strategic implication: High-traffic locations vastly outperform rural areas

### 4. Year-over-Year Growth
- Highly volatile business with inconsistent growth
- Best years: 2015 (+19.8%), 2018 (+65.1%), 2026 (+83.9%)
- Worst years: 2022 (-42.5%), 2027 (-55.8%)
- Strategic implication: Focus on stabilizing business and identifying drivers of peak years

### 5. Quarterly Performance
- Q4 (Oct-Dec) typically strongest (holiday season)
- Q1-Q3 show inconsistent patterns
- Strategic implication: Annual strategy must prioritize Q4 maximization

### 6. Most Important Factor
- Weather/Seasonality is the strongest predictor (+9.0%)
- Holiday timing aligns with cold weather = maximum impact
- Strategic implication: Build entire annual plan around seasonal cycle

## Files in This Repository

- **Walmart_Sales_Analysis.xlsx** - Complete analysis with:
  - Data_Clean sheet (6,435 rows + 7 calculated columns)
  - 11 pivot tables (comprehensive analysis)
  - Professional dashboard (8 charts + 4 KPIs)
  - Notes sheet (8 business questions answered)
  
- Walmart_Sales.csv - Raw data source

## Business Recommendations

1. Prioritize Holiday Season
   - Allocate 40%+ of annual budget to Q4
   - Launch marketing campaigns in September
   - Increase staffing before October

2. Focus on High-Traffic Stores
   - Study best practices from top performers
   - Implement improvements at underperforming stores
   - Local marketing for weak locations

3. Plan Seasonally
   - Increase inventory for cold weather months
   - Prepare for Q1 slowdown with cost controls
   - Build forecast models around seasonal patterns

4. Monitor Economic Indicators
   - Track unemployment and CPI as leading indicators
   - Adjust product mix during recessions (value focus)
   - Monitor fuel prices for consumer spending impact

5. Stabilize Business
   - Current volatility (±50% YoY swings) is unsustainable
   - Identify what drove peak years (2015, 2018, 2026)
   - Implement consistent strategies to reduce variance

## How to Use This Project

1. Download Walmart_Sales_Analysis.xlsx
2. Open in Excel
3. View Dashboard sheet for visual summary
4. Explore pivot tables for detailed analysis
5. Read Notes sheet for business question answers

## Key Insights for Data Analysis Interview

This project demonstrates:
- Ability to work with large datasets (6,435 rows)
- Data cleaning and preparation skills
- Advanced Excel features (pivot tables, calculated columns)
- Dashboard design and visualization
- Business intelligence and insight generation
- Strategic thinking and recommendations
- Communication of complex findings
