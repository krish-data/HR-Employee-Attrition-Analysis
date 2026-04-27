# CASE STUDY: Predictive HR Analytics & Retention Strategy
**Author:** Krishna Endla
---

## 1. Project Background
Employee turnover is one of the most significant "hidden costs" in corporate management. When an employee leaves, the company loses institutional knowledge and incurs high recruitment/training costs. This project was designed to transform raw HR data into a predictive tool that quantifies the financial impact of retention strategies.

## 2. The Business Problem
HR leadership at a global enterprise identified a high attrition rate (16.12%) but lacked the tools to:
1.  Identify exactly **who** was leaving and **why**.
2.  Predict **how much** it would cost to fix the problem through salary adjustments.
3.  Calculate the **ROI** of increasing the compensation budget.

## 3. Data Strategy & Preparation
I utilized the IBM HR Analytics dataset (1,470 records). To ensure the data was "Boardroom Ready," I performed the following preprocessing steps in **Python**:
* **Outlier Removal:** Verified there were no duplicate entries or missing salary data.
* **Feature Engineering:** Grouped granular data into logical business bins:
    * *Distance:* 0-5 miles (Near), 6-15 miles (Moderate), 15+ miles (Far).
    * *Age:* 18-29, 30-39, 40-49, 50-60.
* **Standardization:** Converted text-based attrition into a numeric rate for complex DAX calculations.

## 4. The Solution: The "What-If" Simulator
The differentiator of this project is the **Strategic Simulation Page**. Using **DAX**, I built a dynamic model that allows executives to:
* **Toggle Salary Increases:** Use a slider to propose a 0% to 20% raise.
* **See Real-Time Impact:** Instantly visualize how many people are "Saved" from leaving.
* **Financial Modeling:** Converted saved employees into a dollar value based on a standard replacement cost of $5,000 per head.

## 5. Key Findings & Insights
Through analysis of the heatmaps and simulation data, I discovered:
* **The Distance Factor:** Employees living 15+ miles away have significantly higher attrition, regardless of satisfaction levels.
* **The "Sweet Spot":** An 8% salary increase creates the highest "Value-to-Cost" ratio for the company.
* **Departmental ROI:** The Research & Development department accounts for nearly 65% of potential recruitment savings ($190,000 out of $295,000).

## 6. Conclusion & Recommendations
**Recommendations for HR Leadership:**
1.  **Prioritize R&D:** Focus initial retention budgets on the R&D department to maximize financial ROI.
2.  **Hybrid Work Policy:** For employees in the "Far" distance category, implement a hybrid work model to reduce the commute-related attrition risk.
3.  **Targeted Raises:** Use the 8% benchmark for performance-based raises to optimize the retention-to-expense ratio.

---
**Technical Skills Demonstrated:** Python (Pandas), DAX, Power BI, UI/UX Design, Financial Modeling, Stakeholder Communication.