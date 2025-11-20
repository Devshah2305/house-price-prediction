# 🏡 House Price Prediction — Machine Learning Project

A complete end-to-end machine learning project to predict **house prices** using multiple regression models.  
The objective is to compare different algorithms and select the most accurate one.  
After evaluating several models, **XGBoost** emerged as the best performer.

---

## 📌 **Key Features**
- Data cleaning & preprocessing  
- Exploratory data analysis (EDA)  
- Correlation heatmap for feature understanding  
- Model training using:
  - Linear Regression  
  - Lasso / Ridge  
  - Decision Tree  
  - Random Forest  
  - Gradient Boosting  
  - KNN  
  - Support Vector Regression  
  - XGBoost  
- Performance comparison of all models  
- Visualization of metrics & feature importance  
- Final prediction using best model  

---

## 📁 **Project Structure**

```
houseprice-prediction/
│
├── data/
│   ├── train_model.csv
│   ├── test_model.csv
│
├── notebooks/
│   └── houseprice.ipynb
│
├── plots/
│   ├── correlation_heatmap.png
│   ├── model_comparison.png
│   └── feature_importance.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📈 **Model Performance Summary**

| Model | RMSE | R² Score |
|-------|---------|-------------|
| Linear Regression | ... | ... |
| Random Forest | ... | ... |
| Gradient Boosting | ... | ... |
| **XGBoost (Best)** | **Lowest RMSE** | **Highest R²** |

👉 Replace values with your actual scores.

---

## 📊 **Visualizations Included**
- Correlation Heatmap  
- All-model accuracy comparison  
- XGBoost feature importance  
- Actual vs Predicted plot  

All figures are saved in `plots/`.

---

## 🚀 **How to Run the Project**

### 1️⃣ Clone the repository
```bash
git clone https://github.com/YOUR-USERNAME/houseprice-prediction.git
cd houseprice-prediction
```

### 2️⃣ Install required libraries
```bash
pip install -r requirements.txt
```

### 3️⃣ Launch Jupyter Notebook
```bash
jupyter notebook
```

Open:
```
notebooks/houseprice.ipynb
```

---

## 📦 **Dependencies**
All dependencies are listed in `requirements.txt`:

```
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
```

---

## 🤝 **Contributions**
Pull requests are welcome!  
For major changes, please open an issue first to discuss your ideas.

---

## 📬 **Contact**
**Dev Shah**  
📧 Email: shahdev2305@gmail.com  
🔗 LinkedIn: www.linkedin.com/in/devshah2305

If you found this project useful, consider giving it a ⭐ on GitHub!

