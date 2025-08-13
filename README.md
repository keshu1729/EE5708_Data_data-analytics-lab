# Data Analytics Lab – IIT Madras (2024)

This repository contains my completed assignments and final exam projects for the **EE5708: Data Analytics Laboratory** course at **IIT Madras**.  
Each assignment demonstrates the application of mathematical concepts, statistical techniques, and machine learning models to solve real-world data analytics problems.

---

## 📂 Contents

### **Assignments**

1. **Socioeconomic Factors & Cancer Outcomes – Linear Regression**  
   - **Goal:** Predict cancer incidence and mortality rates in the US using socioeconomic factors (poverty, income, health insurance).  
   - **Skills:** Data cleaning, exploratory data analysis (EDA), feature selection, statistical analysis, linear regression modeling.  
   - **Key Insight:** Higher poverty correlates with higher cancer incidence/mortality; health insurance improves survival but has limited preventive impact.

2. **Titanic Survival Prediction – Logistic Regression**  
   - **Goal:** Predict passenger survival on RMS Titanic using demographic and travel features.  
   - **Skills:** Missing value imputation, feature engineering (titles, family size), EDA, logistic regression.  
   - **Accuracy:** ~81.6%  
   - **Key Insight:** Survival was strongly influenced by gender, class, and whether traveling with family.

3. **Income Prediction – Naive Bayes**  
   - **Goal:** Predict if annual income exceeds $50K using US Census demographic data.  
   - **Skills:** Handling categorical & continuous variables, Gaussian & categorical Naive Bayes, feature impact analysis.  
   - **Accuracy:** ~83.2% after feature refinement.  
   - **Key Insight:** Age, education level, marital status, and working hours per week are major income determinants.

4. **Car Safety Classification – Decision Tree**  
   - **Goal:** Classify cars based on safety ratings using categorical automotive attributes.  
   - **Skills:** Decision tree training, Gini impurity, information gain, model visualization.  
   - **Accuracy:** 100% (due to exhaustive dataset).  
   - **Key Insight:** Safety and seating capacity dominate decision splits.

5. **Car Safety Classification – Random Forest**  
   - **Goal:** Improve generalization over decision trees using Random Forest ensemble learning.  
   - **Skills:** Bagging, feature importance analysis, model tuning.  
   - **Key Insight:** Random Forest reduces overfitting and provides robust predictions with high accuracy.

---

### **Final Exam Project**

**Stock Price Prediction – Linear Regression with Technical Indicators**  
- **Goal:** Predict daily closing prices for multiple companies and indices using price history and technical indicators (SMA, EMA, volatility).  
- **Data:** Time-series datasets including open, high, low, volume, and closing prices.  
- **Skills:** Time-series feature engineering, correlation analysis, model evaluation (RMSE), visualization.  
- **Key Insight:** Open, high, and low prices are perfectly correlated with closing prices; SMA and EMA help capture trend reversals.  
- **Performance:**  
  - Cognizant: RMSE ≈ 0.33  
  - HCL Tech: RMSE ≈ 6.66  
  - ICICI Bank: RMSE ≈ 3.24  

---

## 🛠️ Technologies Used
- **Languages:** Python  
- **Libraries:** NumPy, Pandas, Matplotlib, Seaborn, scikit-learn  
- **Concepts:** Linear Regression, Logistic Regression, Naive Bayes, Decision Trees, Random Forest, Gradient Descent, Statistical Analysis, Time-Series Indicators.

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/data-analytics-lab.git
   cd data-analytics-lab
