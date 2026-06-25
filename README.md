# TheLook E-commerce Analytics

## Business Context & Problem
TheLook, a fictional e-commerce clothing site, needed to evaluate inventory growth trends, strategically position products, and understand user retention patterns. Without a data-driven framework, product and marketing teams made decisions based on intuition rather than evidence.

## Techniques & Approach
- **Platform:** BigQuery/SQL
- **Methods:** Used `DATE_TRUNC` and `LAG()` window functions to calculate month-over-month inventory growth rates. Applied `SAFE_DIVIDE` to handle edge cases without query failures. Built a BCG Matrix classification framework entirely in SQL, categorizing products into Stars, Cash Cows, Question Marks, and Dogs based on growth and market share. Created a 12-month retention cohort analysis using `PARTITION BY` to track user stickiness over time.

## Impact & Results
- Classified products into BCG quadrants: **"Leggings"** identified as a **Star** (high growth, high share) — invest heavily. **"Dresses"** as a **Cash Cow** (low growth, high share) — milk for profit.
- Revealed that early-stage user retention improved throughout 2022, climbing from **4% to 13%** in Month 0 — demonstrating that onboarding improvements were working.

## Key Learnings
Framing business strategy (like the BCG Matrix) using pure SQL data manipulations demonstrates that strategic thinking isn't limited to BI tools. This project proved that SQL is not just a query language — it's a business strategy tool when wielded with frameworks like cohort analysis and portfolio classification.
