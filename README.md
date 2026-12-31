# MarketMindz | Marketing Campaign Performance & Customer Analytics

![Power BI](https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811?style=flat&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-217346?style=flat)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-0078D4?style=flat)
![Status](https://img.shields.io/badge/Project-Completed-success?style=flat)

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Dataset Overview](#dataset-overview)
- [Tools and Technologies](#tools-and-technologies)
- [Project Methodology](#project-methodology)
- [Dashboard Overview](#dashboard-overview)
- [Key Findings and Insights](#key-findings-and-insights)
- [Business Recommendations](#business-recommendations)
- [Data Quality and Limitations](#data-quality-and-limitations)
- [Business Value](#business-value)
- [Skills Demonstrated](#skills-demonstrated)
- [Interactive Dashboard](#interactive-dashboard)
- [Project Attribution](#project-attribution)
- [About the Author](#about-the-author)

---

## Project Overview

This end-to-end Business Intelligence project explores marketing campaign performance, customer demographics, product sales and purchasing behaviour for a food and beverage retail business.

The project was developed using Microsoft Power BI to transform raw marketing data into an interactive analytical solution that supports data-driven decision-making.

The analysis covers 2,240 customers, six marketing campaigns, six product categories and four purchasing channels, providing a comprehensive understanding of customer behaviour and revenue performance.

Originally completed in August 2024, the project demonstrates my ability to translate business requirements into meaningful analytical solutions, from data preparation and modelling to dashboard development, insight generation and business recommendations.

---

## Business Problem

MarketMindz, a market research firm, is collaborating with a small retail vendor specializing in food and beverage products.

The retailer is still developing its understanding of its target market, customer demographics and purchasing behaviour. Although marketing and transactional data are available, the business requires a centralized analytical solution to evaluate campaign effectiveness, identify high-performing products and better understand the characteristics of its customers.

As the BI Developer for this case study, my responsibility was to develop an interactive Power BI report that transforms the available data into actionable business insights.

---

## Project Objectives

The project was designed to answer four key business questions:

1. How are the six recent marketing campaigns performing?
2. Which products generate the most revenue?
3. Who are the customers, and what are their demographic characteristics?
4. What factors are associated with campaign acceptance and customer purchasing decisions?

The broader objective was to help the business identify opportunities for improved customer targeting, marketing resource allocation and sales performance.

---

## Dataset Overview

The dataset contains customer-level marketing, demographic and purchasing information.

| Metric | Value |
|---|---:|
| Total Customers | 2,240 |
| Marketing Campaigns | 6 |
| Product Categories | 6 |
| Purchasing Channels | 4 |
| Total Product Revenue | Approximately $1.36M |
| Total Recorded Purchases Across Channels | Approximately 33,400 |
| Average Customer Age | 56 years |

### Data Categories

**Customer Demographics**

- Age
- Income
- Educational attainment
- Marital status
- Number of children at home
- Number of teenagers at home

**Marketing Campaign Data**

- Campaign acceptance
- Campaign-associated purchases
- Campaign-associated revenue
- Customer participation across campaigns

**Product Categories**

- Wine
- Meat
- Baked goods
- Fish
- Sweet products
- Fruit

**Purchasing Channels**

- Physical stores
- Website
- Catalog
- Deal-based purchases

---

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Power BI Desktop | Dashboard development, visualization and business intelligence reporting |
| Power Query | Data extraction, transformation and preparation |
| DAX | Calculated measures, aggregations and performance metrics |
| Power BI Data Model | Organizing related datasets for analytical reporting |
| Power BI Key Influencers | Exploring factors associated with campaign acceptance and customer spending |
| Power BI Slicers | Interactive filtering and product-level analysis |

---

## Project Methodology

### 1. Business Requirements and Problem Definition

- Translated the business scenario into four core analytical questions.
- Identified relevant metrics for evaluating marketing, product and customer performance.
- Structured the report around the information needs of business stakeholders.

### 2. Data Extraction and Transformation

Used Power Query to prepare the marketing dataset for analysis.

The data preparation stage focused on organizing customer demographics, campaign information, product spending and purchasing channel data into a structure suitable for business intelligence reporting.

### 3. Data Modelling

Developed a Power BI data model using the following tables:

- marketing_data
- campaign
- products
- platform
- Image URL

The model supported analysis across marketing campaigns, customer demographics, product categories and purchasing channels.

### 4. DAX and Analytical Calculations

Used DAX to develop measures and calculations supporting the report's analytical requirements.

Key metrics included:

- Total customers
- Total sales revenue
- Product-level revenue
- Campaign-associated purchases
- Campaign-associated revenue
- Average customer income
- Average customer age
- Purchase volume by channel
- Customer demographic distributions

### 5. Exploratory Data Analysis

Explored the dataset to identify patterns and relationships across:

- Campaign acceptance and revenue performance
- Product preferences
- Customer income and spending
- Household composition
- Age and purchasing behaviour
- Purchasing channel preferences

### 6. Dashboard Development and Data Storytelling

Designed a four-page Power BI report with three dedicated analytical pages.

The report incorporated:

- KPI cards
- Bar and column charts
- 100% stacked column and bar charts
- Donut charts
- Error bars
- Interactive product slicers
- Key Influencers visuals
- Consistent colour coding
- Business-focused chart titles
- Insight annotations

Each analytical page was structured around specific business questions to make the findings accessible to both technical and non-technical stakeholders.

---

## Dashboard Overview

### Page 1: Business Problem and Objectives

Introduces the business scenario, establishes the analytical context and outlines the four primary business questions addressed throughout the report.

![Business Problem](images/01-business-problem.png)

### Page 2: Campaign Performance

Evaluates marketing campaign performance, product revenue and purchasing channel preferences.

This page answers:

- Which campaign generated the highest number of attributed purchases?
- Which campaigns generated the most revenue?
- Which products performed best across campaigns?
- Which purchasing channels were most frequently used?
- How did product preferences vary across campaigns?

![Campaign Performance](images/02-campaign-performance.png)

### Page 3: Buyer Composition

Provides a detailed overview of customer demographics and purchasing preferences.

This page examines:

- Total customer population
- Average customer income and age
- Educational attainment
- Marital status
- Household composition
- Income distribution across campaigns
- Product preferences across age groups

![Buyer Composition](images/03-buyer-composition.png)

### Page 4: Purchase Drivers

Uses Power BI's Key Influencers visual to explore factors associated with campaign acceptance and customer spending.

The page allows users to select individual campaigns and product categories to investigate how income, household composition and other customer characteristics relate to purchasing behaviour.

![Purchase Drivers](images/04-purchase-drivers.png)

---

## Key Findings and Insights

### 1. Campaign 6 Was the Strongest-Performing Marketing Campaign

| Campaign | Attributed Purchases | Associated Revenue |
|---|---:|---:|
| Campaign 6 | 334 | $330K |
| Campaign 5 | 163 | $260K |
| Campaign 1 | 144 | $210K |
| Campaign 4 | 167 | $190K |
| Campaign 3 | 163 | $120K |
| Campaign 2 | 30 | $40K |

Campaign 6 recorded the highest number of attributed purchases and generated the highest associated revenue.

- Recorded 334 attributed purchases, twice the volume of the next highest campaign.
- Generated approximately $330,000 in associated revenue.
- Generated approximately 8.25 times the associated revenue of Campaign 2.

Campaign 5 generated approximately $260,000 in associated revenue despite recording fewer attributed purchases than Campaign 4.

This highlights the importance of evaluating campaigns using both purchase volume and revenue rather than relying on a single performance metric.

### 2. Wine Was the Leading Revenue-Generating Product

| Product Category | Revenue |
|---|---:|
| Wine | $681K |
| Meat | $374K |
| Baked Goods | $99K |
| Fish | $84K |
| Sweet Products | $61K |
| Fruit | Approximately $59K |

Wine accounted for approximately 50% of total product revenue, making it the strongest-performing product category.

Wine and meat collectively generated approximately $1.06 million, representing nearly 78% of total product revenue.

Wine also represented between 51% and 69% of product spending across the six campaigns.

This indicates a significant concentration of revenue within the two leading product categories.

### 3. Physical Stores Remained the Preferred Purchasing Channel

| Purchasing Channel | Purchase Volume | Approximate Share |
|---|---:|---:|
| Store | 13,000 | 38.9% |
| Web | 9,200 | 27.5% |
| Catalog | 6,000 | 18.0% |
| Deal | 5,200 | 15.6% |

Physical stores recorded approximately 13,000 purchases, making them the most frequently used purchasing channel.

Store purchases were also the leading purchase category across all six marketing campaigns.

However, web purchases accounted for approximately 27.5% of recorded purchase volume, highlighting an opportunity to strengthen digital customer engagement.

### 4. Customer Demographics Reveal Opportunities for Targeted Marketing

The analysis identified the following characteristics within the customer population:

- 2,240 customers were represented in the dataset.
- 1,127 customers held a graduation-level qualification, representing approximately 50.3% of the customer base.
- 864 customers were married, representing approximately 38.6% of customers.
- Approximately 58% of customers had no children at home.
- Approximately 52% of customers had no teenagers at home.

The report also identified variations in product preferences across age groups, with wine representing a larger share of spending among many older customer segments.

These findings provide a foundation for demographic-based customer segmentation.

### 5. Income Was Strongly Associated With Campaign Acceptance

Using Power BI's Key Influencers visual, the analysis identified several factors associated with Campaign 1 acceptance.

| Customer Characteristic | Relative Likelihood of Campaign 1 Acceptance |
|---|---:|
| Income above $60,585 | 7.82x |
| No children at home | 3.65x |
| No teenagers at home | 1.80x |
| Married | 1.38x |

Customers earning more than $60,585 were approximately 7.82 times as likely to accept Campaign 1 compared with customers outside that income group, according to the Key Influencers analysis.

Income and household composition emerged as important characteristics for understanding campaign participation.

### 6. Customer Spending Varied With Income and Household Composition

The Key Influencers analysis also identified customer characteristics associated with higher average sales.

| Customer Characteristic | Associated Increase in Average Sales |
|---|---:|
| Income above $67,381 | $172.20 |
| No children at home | $159.10 |
| Three or fewer website visits in the previous month | $141.90 |
| No teenagers at home | $70.32 |

These findings suggest that income and household composition could be useful variables when developing customer segmentation and marketing strategies.

The identified relationships are statistical associations and should not be interpreted as evidence of causation.

---

## Business Recommendations

### 1. Prioritize High-Performing Marketing Campaigns

Investigate the characteristics of Campaigns 6 and 5 to understand their stronger revenue performance.

Evaluate campaign messaging, customer targeting and promotional strategies before replicating successful approaches in future campaigns.

Campaign 2 should be reviewed to identify potential reasons for its comparatively low purchase volume and associated revenue.

### 2. Develop Product-Specific Marketing Strategies

Given that wine and meat account for approximately 78% of total product revenue, the business should evaluate opportunities to:

- Strengthen promotions around its leading product categories.
- Develop complementary product bundles.
- Explore cross-selling opportunities.
- Test promotional strategies for lower-performing product categories.

Product profitability and margins should also be considered before making resource allocation decisions.

### 3. Strengthen Omnichannel Customer Engagement

Maintain a strong physical retail presence while exploring opportunities to increase digital engagement.

Potential strategies include:

- Personalized online promotions.
- Targeted digital marketing campaigns.
- Integration of online and in-store customer experiences.
- Monitoring purchasing behaviour across channels.

### 4. Introduce Data-Driven Customer Segmentation

Use income, age, household composition and purchasing preferences to develop more relevant customer segments.

Test personalized marketing strategies against broad, undifferentiated campaigns to determine whether segmentation improves customer engagement and campaign acceptance.

### 5. Establish Ongoing Campaign Performance Monitoring

Use the Power BI dashboard as a foundation for recurring marketing performance reviews.

Future reporting should incorporate additional metrics such as:

- Campaign conversion rate
- Customer acquisition cost
- Return on marketing investment
- Customer lifetime value
- Customer retention rate
- Product profitability

These metrics would provide a more comprehensive assessment of marketing effectiveness when the required data becomes available.

---

## Data Quality and Limitations

The following considerations are important when interpreting the findings:

- The analysis is based on a historical sample of marketing and customer data.
- The dataset does not establish that identified customer characteristics directly cause campaign acceptance or increased spending.
- Campaign-associated revenue should not be interpreted as incremental revenue generated exclusively by a campaign.
- Campaign costs and product margins are required to evaluate profitability and return on marketing investment.
- Unusually high customer age values, including ages above 120, are visible in the dataset and require further investigation and validation.
- Findings should be validated against updated customer data before being applied to current marketing decisions.

Future improvements would include stronger data validation rules, additional campaign cost information and time-based performance analysis.

---

## Business Value

The Power BI solution provides a centralized view of marketing performance, customer characteristics and purchasing behaviour.

It demonstrates how business intelligence can support:

- Identification of high-performing marketing campaigns.
- Revenue concentration analysis across product categories.
- Customer segmentation and targeted marketing.
- Evaluation of purchasing channel preferences.
- Identification of potential cross-selling opportunities.
- Exploration of factors associated with customer spending.
- More informed marketing and resource allocation decisions.

The project transforms raw marketing data into an accessible analytical solution that supports business decision-making.

---

## Skills Demonstrated

### Technical Skills

- Microsoft Power BI
- Power Query and ETL
- DAX measures and calculations
- Data preparation
- Data modelling
- Exploratory data analysis
- KPI development
- Interactive dashboard development
- Key Influencers analysis
- Data visualization
- Business intelligence reporting

### Analytical and Business Skills

- Business requirements interpretation
- Marketing campaign analysis
- Customer segmentation
- Revenue performance analysis
- Product performance analysis
- Purchasing behaviour analysis
- Statistical association interpretation
- Data storytelling
- Business recommendation development
- Stakeholder-focused reporting

---

## Repository Structure

    MarketMindz-Marketing-Analytics-PowerBI/
    |
    |-- README.md
    |
    |-- dashboard/
    |   |-- Marketing Research Project.pbix
    |
    |-- images/
    |   |-- 01-business-problem.png
    |   |-- 02-campaign-performance.png
    |   |-- 03-buyer-composition.png
    |   |-- 04-purchase-drivers.png

---

## Interactive Dashboard

Explore the interactive Power BI report using the link below:

[View the Interactive Power BI Dashboard](https://lnkd.in/e6jHjJBi)

---

## Project Attribution

This project was originally completed in August 2024 as part of a Udemy-based Business Intelligence learning project.

The business scenario and learning framework were provided through the course. I independently worked through the project implementation from start to finish, including data preparation, data modelling, analytical calculations, dashboard development and interpretation of business insights.

The project is presented as part of my professional data analytics portfolio to demonstrate the practical application of Power BI and business intelligence concepts.

---

## About the Author

**Doyinsola Egbewande**

Data Analyst | Business Intelligence | Data Visualization

I am a data analytics professional with a background in Computer Science and experience transforming complex datasets into meaningful insights that support business decision-making.

My technical interests include SQL, Power BI, Tableau, Python, data modelling and business intelligence reporting.

I am particularly interested in developing analytical solutions that bridge the gap between technical data analysis and practical business needs.

---

*Turning complex data into clear, actionable business insights.*
