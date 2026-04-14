# Credit Rating Analysis using PySpark

## Objective
The objective of this project is to build a rule-based credit rating model using financial data of companies. The model evaluates financial stability based on profitability, leverage, liquidity, and debt servicing capability.

---

## Project Overview
This project analyzes financial data of major metal sector companies over a five-year period (2020–2024). Using PySpark, key financial ratios are computed and used to assign credit scores and ratings.

The project simulates a simplified version of how credit rating frameworks evaluate company risk and financial strength.

---

## Tools and Technologies
- Python  
- PySpark  
- Pandas  
- Google Colab  

---

## Dataset
The dataset consists of financial data for five companies across five years and includes:

- Revenue  
- Net Income  
- Total Debt  
- Equity  
- Interest Expense  
- Operating Cash Flow  
- Capital Expenditure  

---

## Methodology

### Data Cleaning
- Removed missing/null values  
- Ensured correct data types for numerical analysis  

### Feature Engineering
Calculated key financial ratios:
- Return on Equity (ROE) for profitability  
- Debt-to-Equity Ratio for leverage  
- Interest Coverage Ratio for debt servicing ability  
- Free Cash Flow (FCF) for liquidity  

### Multi-Year Aggregation
- Computed average financial ratios across five years  
- Reduced short-term volatility and improved analytical consistency  

### Credit Scoring Model
- Developed a rule-based scoring system out of 100  
- Assigned weights based on financial relevance:
  - Interest Coverage: 30  
  - Debt-to-Equity: 25  
  - ROE: 25  
  - Free Cash Flow: 20  

### Rating Assignment
Companies were classified into:
- AAA: Excellent financial health  
- AA: Strong financial position  
- A: Moderate risk  
- BBB: Higher risk  

---

## Key Insights
- Hindalco emerged as the strongest company due to high profitability, low leverage, and strong interest coverage.  
- Tata Steel and JSW Steel demonstrated strong performance with moderate risk levels.  
- SAIL and Jindal Steel showed relatively weaker financial stability due to lower coverage ratios.  
- Interest coverage and leverage were the most influential factors in determining credit scores.  
- Companies with consistent positive free cash flow exhibited stronger financial resilience.  

---

## Output
- Company-wise credit scores  
- Credit ratings (AAA to BBB)  
- Ranking based on financial strength  

---

## Project Report
A detailed report is available in the file:  
Credit_Rating_Analysis_Report.pdf

---

## Conclusion
This project demonstrates how financial data can be transformed into a structured credit rating system using PySpark. It highlights the importance of profitability, leverage management, and liquidity in evaluating company risk.

---

## Future Improvements
- Extend analysis to more companies and sectors  
- Incorporate machine learning models for dynamic scoring  
- Include macroeconomic indicators  
- Develop an interactive dashboard using Power BI or Streamlit  

---

## Author
Aniket Chakroborty  
Aspiring Data Analyst and Financial Analyst  
CFA Level 1 Candidate  

Email: magnes706@gmail.com  
LinkedIn: https://www.linkedin.com/in/aniket-chakroborty-9a3a28308
