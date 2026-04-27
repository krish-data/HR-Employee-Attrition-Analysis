# Enterprise Employee Retention & Salary Simulation (HR Analytics)

## 📌 Project Overview
This project is an **Executive Decision Support System** designed to help HR leadership minimize turnover costs. It combines historical data analysis with predictive modeling to simulate how salary adjustments impact employee attrition and corporate recruitment budgets.

## 🛠️ Tech Stack
- **Data Preparation:** Python (Pandas)
- **Business Logic:** DAX (Data Analysis Expressions)
- **Visualization:** Power BI Desktop

## 🚀 Key Features

### 1. Automated Data Pipeline (Python)
- **Cleaning:** Handled null values and dropped redundant columns (StandardHours, EmployeeCount).
- **Feature Engineering:** Created categorical bins for "Age" (4 brackets) and "Distance from Home" (Near, Moderate, Far) to improve visual clarity.
- **Data Export:** Processed raw IBM HR data into a structured `.csv` for Power BI ingestion.

### 2. Predictive "What-If" Simulation (DAX)
- **Dynamic Parameter:** Created a `Salary Increase %` slider (0% to 20%) allowing users to simulate various compensation strategies.
- **Attrition Logic:** Developed a DAX measure to recalculate attrition risk based on the proposed salary increase.
- **Financial Impact:** Real-time calculation of "Employees Saved" and "Retention Savings," assuming a conservative replacement cost of $5,000 per employee.

### 3. Executive UI/UX Design
- **Dual-Page Suite:** Includes an "Attrition Overview" for root-cause analysis and a "Retention Simulator" for strategic planning.
- **Interactive Heatmaps:** Highlighting attrition "hot spots" across Education Fields and Income Levels.
- **Pill-Style Navigation:** Custom button navigation for a seamless software-like experience.

## 📈 Business Insights (Example Results)
- **High-Risk Segment:** Identified that Sales employees living "Far" from the office have a 21% attrition rate.
- **ROI Achievement:** A simulated **8% salary increase** projected a saving of **59 employees**, leading to a **$295,000 reduction** in annual hiring costs.
- **Strategic Priority:** The Research & Development department showed the highest ROI for retention spending.

## 📂 Project Structure
- `/Data`: Raw and Cleaned CSV files.
- `/Scripts`: Python data cleaning script (`data_cleaning.py`).
- `/Dashboard`: The final Power BI `.pbix` file.
- `/Documentation`: PDF export and technical case study.

---