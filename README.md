# 📊 Financial Statement Data Preparation

## 🧩 Project Overview
This project demonstrates how to clean, analyze, and visualize company **financial statement data** using **Python**.  
It can be used for any company dataset containing financial metrics such as revenue, profit, assets, liabilities, and equity.

---

## 🎯 Objectives
- Prepare and clean raw financial data.  
- Calculate key financial performance indicators (KPIs).  
- Visualize financial trends using Python libraries.  
- Save cleaned and enhanced datasets for further use.

---

## 🧠 Key KPIs Calculated
| KPI | Formula | Description |
|------|----------|-------------|
| **Revenue Growth %** | (Current Revenue - Previous Revenue) / Previous Revenue × 100 | Measures company growth |
| **Profit Margin %** | Net Profit / Revenue × 100 | Indicates profitability |
| **Debt-to-Equity Ratio** | Total Liabilities / Shareholders’ Equity | Shows leverage and risk |

---

## 📂 Project Files
```
📁 Financial_Statement_Project/
├── financials.csv                  # Input dataset (raw data)
├── cleaned_financials.csv           # Output after cleaning and calculations
├── financial_statement_project.py   # Main Python script
├── Financial_Statement_Project_Report.pdf  # Detailed project report
└── README.md                        # Project overview and guide
```

---

## 🧰 Technologies Used
- **Python 3.x**
- **pandas** – for data manipulation  
- **numpy** – for numeric calculations  
- **matplotlib** – for data visualization  

---

## 🧑‍💻 How to Run
1. Install the required packages:
   ```bash
   pip install pandas numpy matplotlib
   ```

2. Ensure you have a dataset named `financials.csv` in the same folder with columns:
   ```
   Year, Revenue, Net_Profit, Total_Assets, Total_Liabilities, Shareholders_Equity
   ```

3. Run the script:
   ```bash
   python financial_statement_project.py
   ```

4. The script will:
   - Clean the dataset  
   - Compute KPIs  
   - Display graphs  
   - Save the enhanced file as `cleaned_financials.csv`

---

## 📈 Expected Output
- Console display of calculated KPIs  
- Matplotlib chart showing **Revenue Growth % over years**  
- Cleaned and enhanced dataset file: `cleaned_financials.csv`

---

## 🚀 Future Enhancements
- Add more ratios like **ROA**, **ROE**, and **Current Ratio**.  
- Integrate Excel automation or a Streamlit dashboard.  
- Include data validation for incorrect inputs.

---

## 🏁 Conclusion
This project provides a solid foundation for understanding **financial data analysis** using Python.  
It helps students and beginners explore company performance metrics in a structured, automated way.

---

📚 **Author:** SALONI SINHA  
🎓 **Project Type:** Student Academic Project  
🕒 **Duration:** November 2025  
