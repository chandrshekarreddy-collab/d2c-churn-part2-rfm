# Part 2: RFM Segmentation & Retention Strategy

## Project Overview
This repository contains Part 2 of the D2C Customer Churn Intelligence capstone. 

The objective is to calculate Recency, Frequency, and Monetary (RFM) scores from raw customer order data and combine them with non-RFM behavioral signals (support tickets and web events). This allows the business to group customers into distinct segments and apply targeted, cost-effective retention campaigns rather than relying on universal discounting.

**Author:** s.chandra shekar reddy

## Repository Structure
* `rfm_segmentation.ipynb`: The main notebook containing data ingestion, RFM calculation, and segment assignment logic.
* `segments.csv`: The final exported dataset mapping every customer to their assigned segment.
* `retention_strategy.md`: A business-facing memo defining each segment and the recommended marketing action/budget priority.
* `manual_review_cases.md`: An analysis of 10 edge-case customers requiring manual intervention beyond automated rules.
* `README.md`: Project documentation.

## Methodology
1. **RFM Calculation:** Days since last order (Recency), total orders (Frequency), and total spend (Monetary) were calculated per customer.
2. **Quantile Scoring:** Customers were ranked from 1 to 4 across all three metrics using `pd.qcut`.
3. **Signal Integration:** Support ticket counts and web event activity were merged into the profiles.
4. **Strategic Segmentation:** Customers were mapped into groups like *Champions*, *At-Risk*, and *High-Value/Unhappy* based on combined metric thresholds.