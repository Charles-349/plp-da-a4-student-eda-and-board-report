<WritingBlock id="58321" variant="document"># Assignment 4: Student Performance EDA and Duka Board Report

## Project Overview

## This repository contains two data analysis engagements:

1. Student Performance EDA — explored student results, attendance, study hours, school type, and county patterns to identify performance trends and areas for improvement.
   
3. Duka Sales Board Report — analyzed sales revenue, products, branches, monthly performance, and sales channels to support business decisions.
   
## Student Performance EDA: Key Insights

- The dataset contains 1,200 student records.
- The overall average score was approximately 72.01.
- Private school students averaged 76.01, compared with 70.46 for public school students, a difference of 5.55 marks.
- Study hours had a positive relationship with average score; the fitted trend had a slope of approximately 2.12 and an R² of 0.495.
- Attendance was positively associated with average score. These findings describe the synthetic dataset and do not establish causation.
  
## Duka Sales: Key Insights

- Total revenue was KES 71,792,500 across 1,000 orders.
- Nairobi led branch revenue with KES 26,106,100.
- Laptops generated the highest product revenue at KES 41,535,000.
- April was the strongest month, with KES 13,518,300; June was the weakest, with KES 10,903,400.
- In-store sales generated KES 40,969,200, ahead of online and phone orders.
  
## One-Page Board Report

![Duka Sales Board Report](reports/duka_board_report.png)

## Board Summary

The Duka sales analysis reviewed 1,000 orders and KES 71.79 million in revenue from January to June 2026. Nairobi contributed KES 26.11 million, or 36.4% of revenue, and led branches. Laptops were the product category generating KES 41.54 million. April was the strongest month at KES 13.52 million, while June was the weakest at KES 10.90 million, showing a slowdown. In-store sales generated KES 40.97 million, ahead of online sales at KES 22.79 million and phone orders at KES 8.04 million. Management should investigate June’s decline, review stock availability and promotion timing for laptops, and assess opportunities to grow online sales. Branch managers should compare product mix and order patterns before reallocating inventory. These results describe the dataset and should not be treated as verified business records or proof of causes. Monitoring revenue, orders, channel mix and branch performance can help management identify changes and test targeted actions.

## Dashboard

Open the Duka Sales Performance Dashboard

Dashboard screenshots are included in figures/ and documented in dashboard.md.

## Repository Contents

- generate_data.py — generates the student and Duka datasets.
- student_eda.ipynb — student performance exploratory data analysis.
- board_report.ipynb — Duka sales analysis and board report charts.
- figures/ — exported EDA charts, sales charts, and dashboard screenshots.
- reports/duka_board_report.png — one-page Duka board report.
- dashboard.md — dashboard link and screenshot documentation.
- requirements.txt — Python package dependencies.
  
## How to Run

Install the required packages:

Generate the datasets:

python generate_data.py


Open student_eda.ipynb and board_report.ipynb in Jupyter Notebook or Google Colab, then run the notebook cells in order.

## Limitations
The datasets are generated for learning and analysis. Results should not be interpreted as actual school or business records. Relationships in the student data are observational and do not prove that one factor causes another.
