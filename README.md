# 🩺 Diabetes Prediction System

### Machine Learning | Logistic Regression | Python | Streamlit

A Machine Learning web application that predicts the likelihood of diabetes based on selected health indicators using a trained Logistic Regression classification model.

This project demonstrates an end-to-end Machine Learning workflow, from model training and evaluation to saving the trained model and integrating it into an interactive web application using Streamlit.

---

## 📌 Project Overview

The Diabetes Prediction System is an interactive web application designed to demonstrate how Machine Learning can be applied to a binary classification problem.

Users can enter health-related information, and the application uses a trained Logistic Regression model to generate a prediction.

**Objective:** Build and deploy a Machine Learning classification model that predicts diabetes outcomes based on patient health indicators.

## ✨ Features

- Interactive and user-friendly Streamlit interface.
- Diabetes prediction using Logistic Regression.
- Eight health-related input features.
- Pre-trained Machine Learning model loaded using Pickle.
- Instant prediction results.
- Model evaluation using multiple classification metrics.
- Online deployment capability through Streamlit Community Cloud.

## 📊 Dataset & Input Features

The model uses the following eight input features:

| Feature | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Glucose concentration |
| Blood Pressure | Diastolic blood pressure |
| Skin Thickness | Triceps skinfold thickness |
| Insulin | Insulin level |
| BMI | Body Mass Index |
| Diabetes Pedigree Function | Family-history-related diabetes indicator |
| Age | Age in years |

**Target Variable:** `Outcome`

- `0` – No diabetes
- `1` – Diabetes

## 🤖 Machine Learning Model

**Algorithm:** Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used for binary classification. It estimates the probability of an observation belonging to a particular class.

### Model Development Workflow

1. Importing the required Python libraries.
2. Loading and exploring the dataset.
3. Separating independent variables (X) and dependent variable (y).
4. Splitting the dataset into training and testing sets.
5. Training the Logistic Regression classifier.
6. Generating predictions using test data.
7. Evaluating model performance.
8. Performing cross-validation.
9. Saving the trained model using Pickle.
10. Integrating the model into a Streamlit application.

## 📈 Model Performance

The trained model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 74.03% |
| Mean Cross-Validation Accuracy | 77.22% |

### Confusion Matrix

| | Predicted: No Diabetes | Predicted: Diabetes |
|---|---:|---:|
| Actual: No Diabetes | 78 | 21 |
| Actual: Diabetes | 19 | 36 |

Additional evaluation metrics included:

- Precision
- Recall
- F1-score
- Confusion Matrix
- Cross-validation

These metrics provide a broader understanding of the model's classification performance.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| Scikit-learn | Machine Learning and model evaluation |
| Streamlit | Interactive web application |
| Pickle | Saving and loading the trained model |
| Git | Version control |
| GitHub | Source code management and hosting |

## 📁 Project Structure

```text
diabetes-prediction-app/
│
├── app.py
│
├── logistic_regression_model.pkl
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

### File Descriptions

- `app.py` – Main Streamlit application.
- `logistic_regression_model.pkl` – Saved Logistic Regression model.
- `requirements.txt` – Required Python dependencies and versions.
- `.gitignore` – Specifies files and folders excluded from Git tracking.
- `README.md` – Project documentation.

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sdpanizami-alt/diabetes-prediction-app.git
```

### 2. Navigate to the Project Directory

```bash
cd diabetes-prediction-app
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Run the Application

```bash
python -m streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

## 🌐 Deployment

The application is designed for deployment using **Streamlit Community Cloud**.

Deployment steps:

1. Push the project files to GitHub.
2. Connect your GitHub account to Streamlit Community Cloud
