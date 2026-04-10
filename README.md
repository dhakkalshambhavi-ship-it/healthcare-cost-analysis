 healthcare-cost-analysis
Predicting healthcare costs using machine learning
# Healthcare Cost Prediction & Optimization

📌 Objective
This project applies machine learning techniques to predict healthcare costs and identify key drivers of medical expenditure, with a focus on supporting data-driven decision-making in insurance and healthcare management.


 📊 Dataset
The dataset includes demographic and health-related features such as:
- Age
- BMI (Body Mass Index)
- Smoking status
- Number of children
- Region

Target variable:
- Healthcare charges


🤖 Models Used
- Linear Regression (baseline model)
- Random Forest Regressor (advanced model)



 📈 Results

| Model             | R² Score | MAE |
| Linear Regression | 0.78     | 4202 |
| Random Forest     | 0.86     | 2562 |

👉 Random Forest performed significantly better, capturing complex relationships in the data.


## 🔍 Key Insights

- Smoking is the most significant factor influencing healthcare costs (~60%)
- BMI is the second strongest predictor
- Age has a moderate impact
- Other features have minimal influence

👉 Lifestyle factors are the primary drivers of healthcare expenditure.


## 🔄 Scenario Analysis

A simulation was conducted by modifying a patient's profile:
- Removed smoking status
- Reduced BMI

👉 Result: Predicted healthcare costs decreased significantly.

This demonstrates the impact of lifestyle changes on reducing medical expenses.


 💼 Business Recommendations

- Implement risk-based pricing for high-risk individuals
- Promote preventive healthcare programs (smoking cessation, fitness)
- Use predictive analytics for early identification of high-cost patients

 🧾 Conclusion

This project demonstrates how machine learning can be used to predict healthcare costs and identify key cost drivers.

👉 It highlights the importance of combining data analytics with business decision-making in the healthcare industry.
