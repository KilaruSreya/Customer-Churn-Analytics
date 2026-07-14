# Customer Churn Analytics & Retention Strategy

## 📌 Overview

Customer churn is a major challenge for subscription-based businesses because losing existing customers directly impacts revenue and long-term growth. This project analyzes customer behavior to identify the key factors contributing to customer churn and develops a Machine Learning model to predict customers who are likely to leave.

The project follows a complete data analytics workflow, including data cleaning, exploratory data analysis (EDA), SQL analysis, predictive modeling, and business recommendations.

---

## 🎯 Objectives

* Analyze customer churn patterns using real-world customer data.
* Perform data cleaning and preprocessing.
* Explore customer behavior through visualizations.
* Answer business questions using SQL.
* Build a Machine Learning model to predict customer churn.
* Recommend strategies to improve customer retention.

---

## 📂 Dataset

* **Dataset:** IBM Telco Customer Churn Dataset
* **Source:** Kaggle
* **Records:** 7,043 Customers
* **Features:** 33

The dataset includes:

* Customer demographics
* Contract information
* Internet services
* Payment methods
* Monthly and total charges
* Customer churn status

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* SQLite (SQL)
* Scikit-learn
* Google Colab

---

## 📈 Project Workflow

1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. SQL Business Analysis
6. Data Preprocessing
7. Machine Learning Model
8. Model Evaluation
9. Feature Importance Analysis
10. Business Insights
11. Business Recommendations
12. Conclusion

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

* Customer Churn Distribution
* Gender vs Customer Churn
* Contract Type vs Churn
* Internet Service vs Churn
* Payment Method vs Churn
* Monthly Charges Distribution
* Customer Tenure Distribution

---

## 🗄️ SQL Analysis

Business questions answered using SQL:

* What is the overall customer churn rate?
* Which contract type has the highest churn?
* Which payment method has the highest churn?
* Which internet service has the highest churn?
* How much revenue is lost due to customer churn?
* What are the major reasons for customer churn?

---

## 🤖 Machine Learning

### Model Used

* Random Forest Classifier

### Workflow

* Data preprocessing
* Label encoding
* Train-test split
* Model training
* Model prediction
* Model evaluation
* Feature importance analysis

---

## 📌 Key Business Insights

* The overall customer churn rate is **26.54%**.
* Customers with **Month-to-month contracts** have the highest churn rate (**42.71%**).
* Customers using **Electronic Check** have the highest churn rate (**45.29%**).
* Customers using **Fiber Optic** internet service have a significantly higher churn rate (**41.89%**) than DSL customers.
* Long-term contracts significantly improve customer retention.
* Customers with shorter tenure are more likely to churn than long-term customers.

---

## 💡 Business Recommendations

* Encourage customers to switch to annual or two-year contracts through discounts and loyalty rewards.
* Improve service quality and customer support for Fiber Optic users.
* Promote automatic payment methods to reduce churn among Electronic Check users.
* Use predictive analytics to identify high-risk customers before they churn.
* Launch personalized customer retention campaigns based on churn predictions.
* Reward loyal customers through exclusive offers and retention programs.

---

## 📁 Repository Structure

```text
Customer-Churn-Analytics/
│
├── Customer_Churn_Analytics.ipynb
├── README.md
├── requirements.txt
├── clean_customer_churn.csv
├── customer_churn_model.pkl
└── customer_churn.xlsx
```

---

## 🚀 How to Run

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open `Customer_Churn_Analytics.ipynb` using **Google Colab** or **Jupyter Notebook**.
4. Run all cells sequentially.

---

## 📈 Results

This project successfully demonstrates an end-to-end customer churn analytics pipeline by combining:

* Data Cleaning
* Exploratory Data Analysis
* SQL Business Analysis
* Machine Learning
* Business Insights
* Business Recommendations

The developed model helps identify customers at risk of leaving, enabling businesses to take proactive retention measures and reduce revenue loss.

---

## 🔮 Future Improvements

* Compare additional machine learning models such as XGBoost, LightGBM, and Logistic Regression.
* Perform hyperparameter tuning to improve prediction accuracy.
* Develop an interactive dashboard using Power BI or Tableau.
* Deploy the model as a web application using Streamlit or Flask.

---

## 👩‍💻 Author

**K. Sreya**

B.Tech, Artificial intillenge 

Indian Institute of Technology Hyderabad (IIT Hyderabad)
