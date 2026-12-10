# 📦 StockWise – Inventory Demand Forecasting Using Machine Learning

### Forecast Inventory Demand, Optimize Business Decisions

StockWise is a Machine Learning-powered inventory demand forecasting application that predicts product demand based on inventory levels, pricing, discounts, promotions, weather conditions, seasonality, and other business factors.

Built using Python, Scikit-learn, and Streamlit, this project aims to help retail businesses make smarter inventory decisions, reduce stock shortages, and minimize excess inventory.

---

## 🎯 Project Objective

Inventory management is an important challenge for retail businesses.

Two major problems businesses face are:

- **Overstocking:** Excess inventory increases storage costs and blocks business capital.
- **Understocking:** Insufficient inventory results in lost sales and customer dissatisfaction.

The objective of StockWise is to develop a Machine Learning model that predicts product demand and supports better inventory planning.

---

## ✨ Key Features

- Interactive Streamlit dashboard.
- Product and store selection.
- Inventory level and units ordered inputs.
- Price, discount, and competitor pricing inputs.
- Promotion, weather, and seasonality information.
- Date-based demand prediction.
- Machine Learning-based demand forecasting.
- Model performance comparison.
- Inventory analysis to support business decisions.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine Learning |
| Joblib | Model saving and loading |
| Streamlit | Web application |
 
---

## 📊 Machine Learning Workflow

### 1. Exploratory Data Analysis (EDA)

Performed exploratory data analysis to understand the dataset and identify useful patterns.

Analysis included:

- Demand distribution.
- Missing value analysis.
- Outlier detection.
- Category-wise demand.
- Weekday vs demand.
- Price vs demand.
- Numerical feature relationships.
- Correlation analysis.
- Inventory level vs demand.

### 2. Data Cleaning

- Checked missing values.
- Identified duplicate records.
- Examined unusual observations.
- Prepared the dataset for modeling.

### 3. Feature Engineering

Extracted date-related features to help the model identify temporal patterns.

Features included:

- Year
- Month
- Day
- Weekday


### 4. Feature Selection

Selected relevant numerical and categorical variables based on exploratory analysis and their potential contribution to demand prediction.

### 5. Data Preprocessing

- Categorical variable encoding.
- Numerical feature preparation.
- Train-test splitting.
- Preparation of data for regression modeling.

### 6. Model Building

Developed and compared three regression algorithms:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

### 7. Hyperparameter Tuning

Applied hyperparameter tuning to optimize the selected Random Forest model and improve its predictive performance.

### 8. Model Evaluation

Evaluated the models using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

---

## 📈 Model Performance Comparison

Three regression models were compared to identify the best-performing algorithm.

### R² Score Comparison

![R2 Comparison](assets/r2_comparison.png)

### MAE Comparison

![MAE Comparison](assets/mae_comparison.png)

Based on the comparison:

- Linear Regression provided the baseline performance.
- Decision Tree improved prediction performance.
- Random Forest achieved the highest R² score and lowest MAE among the three models.

Therefore, Random Forest Regressor was selected as the final model.

---

## 🖥️ Streamlit Application

StockWise provides an interactive dashboard that allows users to enter product and inventory information and generate demand predictions.

### Application Interface

![StockWise Dashboard](assets/stockwise_dashboard.png)

### Prediction Features

Users can provide:

- Store ID
- Product ID
- Inventory Level
- Units Ordered
- Product Price
- Discount
- Competitor Pricing
- Category
- Weather
- Seasonality
- Promotion
- Date

After clicking the **Predict Demand** button, the application generates an estimated product demand.

---

## 📂 Project Structure

```text
Demand_forcast/
│
├── assets/
│   ├── final_ML_Project.ipynb
│   ├── inventory_bg.jpg
│   ├── logo.png
│   ├── r2_comparison.png
│   ├── mae_comparison.png
│   └── stockwise_dashboard.png
│
├── data/
│   └── demand_forecasting.csv
│
├── model/
│   └── Trained model files
│
├── utils/
│   └── styles.py
│
├── app.py
├── about.py
├── chart.py
├── dataset.py
├── overview.py
├── prediction.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Rinshad007/Demand_forcast.git
```

### 2. Navigate to the Project Directory

```bash
cd Demand_forcast
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:(Command Prompt)**

```bash
venv\Scripts\activate
```

**Windows:(PowerShell)**

```bash
.\venv\Scripts\Activate.ps1
```

**Mac / Linux:**

```bash
source venv/bin/activate
```


### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

---

## 🚀 Future Improvements

- Incorporate holiday and festival indicators.
- Add historical lag and rolling average features.
- Experiment with advanced algorithms such as XGBoost and LightGBM.
- Integrate real-time sales and inventory databases.
- Improve forecasting using dedicated time-series techniques.
- Deploy the application on cloud platforms.

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Solving real-world business problems using Machine Learning.
- Exploratory Data Analysis.
- Data cleaning and preprocessing.
- Feature engineering and selection.
- Regression model development.
- Model comparison and hyperparameter tuning.
- Model evaluation.
- Deploying Machine Learning applications using Streamlit.

---

## 👨‍💻 Author

**Muhammed Rinshad**

GitHub: [Rinshad007](https://github.com/Rinshad007)

**Project Repository:** [Demand_forcast](https://github.com/Rinshad007/Demand_forcast)

**Live Demo :** https://demandforcast-app.streamlit.app/

---

⭐ If you find this project interesting, consider giving the repository a star!

Feedback and suggestions are welcome.
