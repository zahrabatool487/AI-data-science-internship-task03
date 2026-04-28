# Predicting Insurance Claim Amounts Project

## Predicting Insurance Claim Amounts

## Project Overview
Developed a predictive system to estimate medical insurance claim amounts using Linear Regression, achieving 78.3% accuracy in explaining cost variations.  
The model identifies key cost drivers and enables interactive predictions for insurance companies and policyholders.

---

## Problem Statement
Insurance companies struggle with accurate medical cost prediction due to:
- Complex multivariate relationships
- High variability in medical expenses
- Significant lifestyle impacts (e.g., smoking)

Inaccurate predictions lead to financial losses or unaffordable premiums.

---

## Dataset Details
- **Records:** 1,338 insurance claims  
- **Features:** Age, BMI, smoking status, children, sex, region  
- **Target Variable:** Insurance charges ($1,122 - $63,770)  
- **Key Pattern:** Right-skewed distribution with smokers showing dramatically higher costs

---

## Objective
Build an interpretable model to:
- Predict individual insurance costs  
- Identify key cost-driving factors  
- Enable what-if analysis for different scenarios  
- Provide actionable business insights  

---

## Approach
- **Data Processing:** One-hot encoding for categorical variables, feature scaling  
- **Model:** Linear Regression for interpretability  
- **Evaluation Metrics:** MAE, RMSE, R²  
- **Visualization:** Scatter plots, box plots, correlation heatmaps  
- **Interface:** Interactive prediction system  

---

## Key Results

### Model Performance
- **MAE:** $4,135 (average prediction error)  
- **RMSE:** $5,962 (accounts for larger errors)  
- **R² Score:** 0.783 (78.3% variance explained)  
- **Training Time:** < 1 second  

### Critical Insights
- **Smoking Status:**  
  - #1 cost driver  
  - Smokers pay $23,615+ more annually
  - 280% higher costs than non-smokers  

- **Age Impact:**  
  - Each year adds $257 to annual charges  
  - Linear progression from age 18–64  

- **BMI Effect:**  
  - Each BMI unit adds $337 to costs  
  - Obesity (BMI > 30) significantly increases expenses  

- **Regional Variations:**  
  - Southeast: Highest average costs  
  - Southwest: Lowest average costs  
  - Up to 15% regional price differences  

---

## Business Impact

### For Insurance Companies
- Implement tiered pricing based on smoking status  
- Develop smoking cessation incentive programs  
- Create regional pricing strategies  
- Use model for risk assessment and premium calculation  

### For Policyholders
- Quitting smoking can reduce costs by 70%+  
- Maintaining healthy BMI saves $2,000–$5,000 annually 
- Consider regional cost differences when relocating  
- Plan for age-related cost increases  

---

## What-If Analysis Examples
- 35-year-old male, BMI 25, 2 children:
  - Non-smoker: $8,200  
  - Smoker: $31,800 (288% increase)  

- **Age progression (non-smoker):**  
  - Age 25: $5,400  
  - Age 45: $10,700  
  - Age 65: $16,000  

---

## Technical Highlights
- **Preprocessing Pipeline:** Integrated scaling and encoding  
- **Interactive System:** User-friendly prediction interface  
- **Visual Explanations:** Clear feature impact breakdowns  
- **Modular Design:** Reusable, well-documented code  

---

## Limitations & Improvements
- **Current:** Linear Regression with basic features  
- **Recommended:** Add interaction terms (e.g., age × smoker, BMI × smoker)  
- **Future:** Try Random Forest / Gradient Boosting for non-linear patterns  
- **Enhancement:** Include health history and lifestyle factors  

---

## Conclusion
Successfully created a practical insurance cost prediction system that:
- Provides accurate cost estimates (MAE: $4,135)  
- Clearly identifies smoking as the dominant cost factor  
- Offers actionable insights for premium calculation and risk management
- Serves as a foundation for more advanced predictive models  

The system demonstrates that lifestyle factors, particularly smoking, have a dramatically larger impact on medical costs than demographic factors alone, providing valuable guidance for insurance pricing and public health initiatives.
