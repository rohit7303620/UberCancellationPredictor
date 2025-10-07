# 🚗 Ride Cancellation Prediction using Machine Learning

## 📘 Overview
This project analyzes one year of Uber ride booking data to predict whether a ride will be **Cancelled** or **Completed**.  
It applies **machine learning classification models** to detect patterns behind ride cancellations caused by customers, drivers, or operational issues.

---

## 🎯 Objective
The goal of this project is to:
- Identify the key factors responsible for ride cancellations  
- Predict cancellation probability in real time  
- Help ride-sharing platforms reduce cancellation rates and improve customer satisfaction  

---

## 📊 Dataset
**File:** `ncr_ride_bookings.csv`  
**Description:** Contains one year of Uber booking data with the following features:

| Column Name | Description |
|--------------|-------------|
| Booking Time | Time when the booking was made |
| Booking Status | Whether the ride was *Cancelled* or *Completed* |
| Cancellation Reason | Whether cancelled by *Customer* or *Driver* |
| Complaint Order | Indicates if there was a complaint |
| AVT / CAT / Vehicle Type | Operational & vehicle-related details |

---

## ⚙️ Tech Stack
- **Language:** Python 3.10+  
- **Libraries:**
  - Pandas  
  - NumPy  
  - Matplotlib  
  - Seaborn  
  - Scikit-learn  

---

## 📈 Data Visualization
Visualizations used to understand the data and patterns:
- Ride status distribution  
- Cancellation reason counts  
- Hourly and daily cancellation trends  
- Correlation heatmap between features  

Example:
```python
sns.countplot(x='Booking Status', data=df)
plt.title('Ride Status Distribution')
plt.show()

```
## 🤖 Machine Learning Model
**Models used:**

- Logistic Regression – Baseline classification model
- Random Forest Classifier – Advanced model for better accuracy
- Target Variable (Y): Booking Status
- Feature Variables (X): All other columns except the target.

## 🧪 Model Evaluation
**Metrics used for evaluating model performance:**
- Accuracy Score
- Confusion Matrix
- Classification Report

Example output:
```python
Accuracy: 99.6%
Precision: 0.95
Recall: 0.96
F1-Score: 0.95
```
## 📢 Future Improvements
- Integrate live booking API for real-time prediction
- Add driver rating & location data for better accuracy
- Deploy interactive dashboard using Streamlit

## 👨‍💻 Author

**Rohit**
- B.Tech in Artificial Intelligence & Data Science
- 📧 Email: rk3231002@gmail.com

- 🌐 GitHub: github.com/rohit7303620
