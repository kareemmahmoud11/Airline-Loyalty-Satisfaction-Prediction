# Airline-Loyalty-Satisfaction-Prediction
This project analyzes and predicts airline passenger satisfaction and customer loyalty using machine learning. It explores key factors that influence the travel experience and provides insights to help airlines improve services and build stronger customer relationships.

# ✈️ Airline Passenger Satisfaction & Loyalty Prediction  

## 📌 Project Overview  
This project focuses on predicting airline passenger satisfaction and customer loyalty using **Machine Learning**.  
The dataset represents a passenger satisfaction survey with various service-related and demographic features.  
The goal is to identify the most important factors that influence passenger satisfaction and build high-performing models to predict whether a passenger is satisfied or dissatisfied.  

---

## 🛠️ Data Preprocessing & Feature Engineering  
- **Outlier Handling**: Applied **feature extraction** instead of removal, since the data contained important information.  
- **Missing Values Handling**: Properly handled missing values to keep the dataset consistent.  
- **Feature Engineering**: Created and transformed features to improve interpretability and model performance.  

---

## 🤖 Machine Learning Models  

### 1️⃣ XGBoost Classifier  
- **Training Accuracy**: 97% | **Testing Accuracy**: 96%  
- **AUC**: 0.998 (Train), 0.995 (Test)  
- No significant overfitting detected.  

### 2️⃣ Random Forest Classifier  
- **Training Accuracy**: 97% | **Testing Accuracy**: 96%  
- **AUC**: 0.998 (Train), 0.993 (Test)  
- Stable results, consistent with XGBoost.  

### 3️⃣ Voting Classifier (XGBoost + Random Forest)  
- **Training Accuracy**: 97% | **Testing Accuracy**: 96%  
- **AUC**: 0.998 (Train), 0.995 (Test)  
- Strong predictive power with excellent balance across metrics.  

---

## ⚙️ Model Optimization  
- Used **Grid Search** for hyperparameter tuning.  
- Achieved high **precision, recall, and F1-score** on both satisfied and dissatisfied passengers.  

---

## 📊 Key Insights  
- Service quality factors such as **online boarding, inflight entertainment, seat comfort, and cleanliness** strongly influence satisfaction.  
- **Demographics (age, travel class, customer type)** and **operational factors (flight delays)** also affect loyalty.  
- Ensemble learning provided a **robust, generalized model** with consistent results.  

---

## 🚀 Conclusion  
This project shows how **feature engineering** + **ensemble models** (XGBoost & Random Forest) can provide powerful insights into **airline passenger satisfaction and loyalty**.  
The insights can help airlines **improve services, reduce dissatisfaction, and build stronger customer loyalty**.  

---

