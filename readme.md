# 💰 Loan Status Prediction using Machine Learning

A **Machine Learning Binary Classification project** that predicts whether a loan application will be **approved or rejected** based on applicant details.

This system helps finance companies **automate the loan eligibility process**, reducing manual effort and decision time.

---

## 🎯 Project Objective

To build a machine learning model that predicts:

- **1 → Loan Approved**
- **0 → Loan Not Approved**

based on information provided in an online loan application.

---

## 🧠 Problem Type

- **Machine Learning Task:** Binary Classification  
- **Domain:** Finance / Banking  

---

## 📁 Project Structure

Loan-Status-Prediction/
│
├── main.ipynb 
└── README.md 
|__loan_dataset.csv


---

## 🧾 Dataset Information

- **Dataset:** Loan Status Dataset (from Kaggle)
- Contains applicant details such as:
  - Gender
  - Marital Status
  - Education
  - Dependents
  - Applicant Income
  - Loan Amount
  - Credit History
  - Property Area

**Target Variable:** Loan Status (Approved / Not Approved)

---

## 🔄 Project Workflow

### 1️⃣ Data Collection
- Used a real-world **loan application dataset** commonly used in ML practice.
- Loaded the dataset into a Pandas DataFrame.

---

### 2️⃣ Data Pre-processing

#### 🔹 Handling Missing Values
- Detected missing values in columns like:
  - Gender
  - Married
  - Dependents
  - LoanAmount
- Since the dataset was relatively small, **rows with missing values were dropped** to maintain data quality.

#### 🔹 Label Encoding
- Converted categorical text data into numerical form so the model can understand it.

**Examples:**
- Yes / No → 1 / 0  
- Male / Female → 1 / 0  
- Graduate / Not Graduate → 1 / 0  

- Replaced **"3+"** in the *Dependents* column with **4** for numerical processing.

---

### 3️⃣ Data Visualization
- Used **Seaborn (countplot)** to analyze relationships between features and loan approval status.

#### 📊 Key Insights:
- Graduates have a higher chance of loan approval.
- Married applicants are more likely to get loans approved.
- Credit history plays a crucial role in approval decisions.

---

### 4️⃣ Train-Test Split
- Separated the dataset into:
  - **X → Features**
  - **Y → Target (Loan Status)**
- Split data into:
  - **90% Training**
  - **10% Testing**

---

### 5️⃣ Model Training
- Used **Support Vector Machine (SVM)** with a **Linear Kernel**.
- Implemented using **Support Vector Classifier (SVC)**.
- SVM is effective for:
  - Binary classification
  - High-dimensional data

---

### 6️⃣ Model Evaluation

| Dataset | Accuracy |
|-------|----------|
| Training Data | ~79.8% |
| Test Data | ~83.3% |

✔️ Comparable training and testing accuracy  
✔️ Indicates **no overfitting**  
✔️ Model generalizes well on unseen data  

---

### 7️⃣ Predictive System
- Built a system that:
  - Takes new applicant details as input
  - Uses the trained SVM model
  - Predicts loan approval status

#### ✅ Output Examples:
- **"The loan is approved"**
- **"The loan is not approved"**

---

## 🛠️ Technologies & Libraries Used

- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**
  - SVC
  - train_test_split
  - accuracy_score

---

## 🚀 Key Learnings

- End-to-end ML pipeline implementation
- Handling missing data and categorical features
- Feature analysis using data visualization
- Binary classification using Support Vector Machines
- Building a real-world predictive system

---

## 👨‍💻 Author

**Ankush Rana**  
CSE (AI & ML) Student  

⭐ *If you find this project useful, consider starring the repository!*

---