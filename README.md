
# 🧠 AI Student Stress Prediction & Recommendation System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
</p>

<p align="center">
  <strong>An ML-powered platform for student stress assessment and well-being recommendations.</strong>
</p>

The **AI Student Stress Prediction & Recommendation System** is a machine learning-based application that analyzes student questionnaire responses related to academic workload, lifestyle, behavior, and psychological factors.

Using a **Logistic Regression classification model** trained on a dataset of **1,000+ student records**, the system predicts one of four stress categories and provides general recommendations to support healthier habits and student well-being.

The application combines machine learning with full-stack development through a Streamlit interface, FastAPI backend, JWT-based authentication, and MongoDB database.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Dataset](#-dataset)
- [Technology Stack](#-technology-stack)
- [How It Works](#-how-it-works)
- [Application Architecture](#-application-architecture)
- [Machine Learning Approach](#-machine-learning-approach)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#-running-the-application)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Disclaimer](#-disclaimer)
- [About the Project](#-about-the-project)

---

## 📖 Overview

The **AI Student Stress Prediction & Recommendation System** is an end-to-end machine learning application designed to help students understand potential stress indicators through a structured questionnaire.

Students provide information about different aspects of their daily lives, including:

- Academic workload and examination pressure
- Sleeping habits and daily routines
- Physical activity and screen time
- Social support and living conditions
- Financial concerns and other relevant factors

The submitted responses are processed and passed to a trained **Logistic Regression** model, which predicts one of four configured stress categories.

### Stress Prediction Categories

| Category | Description |
|---|---|
| 🟢 Normal | Responses are classified within the normal category. |
| 🟡 Low Stress | Responses indicate a relatively low stress category. |
| 🟠 Moderate Stress | Responses indicate a moderate stress category. |
| 🔴 High Stress | Responses indicate a higher stress category. |

After prediction, the application displays general lifestyle, health, and psychological well-being recommendations associated with the predicted category.

The goal is to make questionnaire-based stress assessment easier to understand through machine learning and an interactive application.

---

## 🎯 Problem Statement

Students may experience stress because of academic pressure, personal challenges, financial concerns, social conditions, and lifestyle habits.

However, understanding how these factors relate to reported stress can be difficult without a structured assessment process.

This project addresses the problem by providing a questionnaire-based platform that:

1. Collects information about different aspects of student life.
2. Processes questionnaire responses using machine learning.
3. Classifies responses into predefined stress categories.
4. Provides general recommendations based on the predicted category.
5. Stores assessment records for future reference.

The system is designed as an educational assessment aid, not as a medical or psychological diagnostic tool.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Apply supervised machine learning to student questionnaire data.
- Develop a multi-class classification model using Logistic Regression.
- Analyze academic, lifestyle, behavioral, and psychological input features.
- Present predictions in a simple and understandable format.
- Provide category-based informational recommendations.
- Build a full-stack application around a trained machine learning model.
- Implement user registration and JWT-based authentication.
- Store user assessment records and prediction history.
- Integrate the frontend, backend, machine learning model, and database into one workflow.

---

## ✨ Key Features

### 1. Student Stress Assessment

- **Structured Questionnaire:** Collects student responses about academic, lifestyle, behavioral, and psychological factors.
- **Multiple Input Factors:** Considers different aspects of student life instead of relying on a single indicator.
- **Input Processing:** Prepares questionnaire responses in the format expected by the trained model.

### 2. Machine Learning Prediction

- **Logistic Regression:** Uses a Scikit-learn classification model to predict stress categories.
- **Multi-Class Classification:** Supports four configured output categories.
- **Prediction Results:** Displays the predicted category in an understandable format.
- **Model Evaluation:** Supports performance evaluation using suitable classification metrics.

### 3. Recommendation System

- **Category-Based Recommendations:** Selects suggestions according to the predicted stress category.
- **Lifestyle Guidance:** Provides general suggestions related to sleep, physical activity, and daily routines.
- **Well-Being Suggestions:** Presents general stress-management and well-being information.
- **Informational Support:** Offers general guidance rather than medical prescriptions or diagnoses.

### 4. Authentication and User Management

- **User Registration:** Allows students to create an account.
- **Secure Login:** Uses JSON Web Tokens (JWT) for authentication.
- **Protected Functionality:** Restricts authenticated features to authorized users.
- **Assessment History:** Stores assessment records and prediction results for later review.

### 5. Interactive Dashboard

- **Streamlit Interface:** Provides the user-facing application.
- **Prediction Display:** Presents stress categories and related recommendations.
- **Assessment History:** Allows users to review previous assessments.
- **Visual Insights:** Uses dashboard elements to make assessment information easier to understand.

---

## 📊 Dataset

The project uses a dataset containing **1,000+ student records**. It includes questionnaire-related features representing different factors that may be associated with student stress.

### Dataset Feature Categories

#### 1. Academic Factors

- Daily study hours
- Assignment workload
- Examination pressure
- Perceived academic performance

#### 2. Lifestyle Factors

- Average sleeping hours
- Physical activity frequency
- Daily screen time

#### 3. Psychological and Environmental Factors

- Social support
- Financial concerns
- Living conditions

### Data Preparation Workflow

Before training the machine learning model, the dataset goes through a preparation process.

1. Load and inspect the dataset.
2. Identify missing, inconsistent, or invalid values.
3. Clean and prepare the input features.
4. Separate input features from target labels.
5. Split the dataset into training and testing sets.
6. Train the Logistic Regression classifier.
7. Evaluate the model using suitable classification metrics.
8. Save and integrate the trained model into the application.

> **Dataset Note:** The feature categories above describe the project at a high level. Actual dataset columns and preprocessing steps may differ depending on the implementation.

---

## 🛠️ Technology Stack

| Area | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Main language for application and ML development. |
| Frontend | Streamlit | Builds the questionnaire and interactive dashboard. |
| Backend | FastAPI | Provides REST APIs and backend services. |
| Machine Learning | Scikit-learn | Implements Logistic Regression and model evaluation. |
| Data Processing | Pandas | Supports dataset loading, cleaning, and manipulation. |
| Numerical Computing | NumPy | Performs numerical operations and data processing. |
| Database | MongoDB | Stores user information and assessment history. |
| Authentication | JWT | Supports token-based authentication and authorization. |

---

## ⚙️ How It Works

The application follows an end-to-end workflow, starting with user authentication and ending with prediction results and assessment storage.

### System Workflow

```text
                 Student
                    |
                    v
             Register / Login
                    |
                    v
           JWT Authentication
                    |
                    v
          Complete Questionnaire
                    |
                    v
            Submit Responses
                    |
                    v
             FastAPI Backend
                    |
                    v
           Input Preprocessing
                    |
                    v
       Logistic Regression Model
                    |
                    v
          Predicted Category
                    |
                    v
       Recommendation Selection
                    |
                    v
       Display Results in Streamlit
                    |
                    v
        Save Assessment Record
                    |
                    v
                 MongoDB
```

### Workflow Explanation

1. **Registration and Login:** A student creates an account or logs in using the authentication system.
2. **Questionnaire Completion:** The student provides responses about academic, lifestyle, and personal factors.
3. **Backend Processing:** FastAPI receives the submitted information and prepares it for prediction.
4. **Model Prediction:** The trained Logistic Regression model predicts one of the four configured stress categories.
5. **Recommendation Selection:** The application selects general recommendations associated with the predicted category.
6. **Result Display:** Streamlit presents the prediction and related recommendations.
7. **Record Storage:** The assessment and prediction result are stored in MongoDB for future reference.

---

## 🏗️ Application Architecture

The application separates the user interface, backend services, machine learning functionality, and database operations.

### Architecture Diagram

```text
                 ┌──────────────────────┐
                 │     Student/User     │
                 └──────────┬───────────┘
                            |
                            v
                 ┌──────────────────────┐
                 │  Streamlit Frontend  │
                 │                      │
                 │  Questionnaire      │
                 │  Dashboard           │
                 │  Prediction Results  │
                 │  Recommendations     │
                 └──────────┬───────────┘
                            |
                            v
                 ┌──────────────────────┐
                 │    FastAPI Backend   │
                 │                      │
                 │  REST API Endpoints  │
                 │  JWT Authentication │
                 │  Application Logic   │
                 └──────────┬───────────┘
                            |
               ┌────────────┴────────────┐
               |                         |
               v                         v
      ┌────────────────────┐   ┌────────────────────┐
      │ Machine Learning   │   │      MongoDB       │
      │                    │   │                    │
      │ Input Processing   │   │ User Records       │
      │ Logistic Regression│   │ Assessment History │
      │ Stress Prediction  │   │ Prediction Records │
      └────────────────────┘   └────────────────────┘
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Streamlit | Collects user responses and displays predictions and recommendations. |
| FastAPI | Handles API requests and coordinates backend operations. |
| JWT | Supports authentication and authorization. |
| ML Model | Classifies questionnaire responses into stress categories. |
| Recommendation Logic | Selects recommendations based on predicted categories. |
| MongoDB | Stores user records and assessment history. |

---

## 🤖 Machine Learning Approach

The project uses **Logistic Regression**, a supervised machine learning algorithm, to perform multi-class classification.

### Prediction Classes

The model is configured to predict four categories:

1. Normal
2. Low Stress
3. Moderate Stress
4. High Stress

### Model Development Workflow

```text
       Student Dataset
              |
              v
       Data Inspection
              |
              v
       Data Cleaning
              |
              v
      Feature Preparation
              |
              v
      Train/Test Split
              |
              v
    Logistic Regression
              |
              v
       Model Testing
              |
              v
      Model Evaluation
              |
              v
      Model Integration
```

### Model Evaluation

Model performance should be evaluated using multiple classification metrics rather than relying on accuracy alone.

| Metric | Meaning |
|---|---|
| Accuracy | Measures the overall percentage of correct predictions. |
| Precision | Measures how many predictions for a class were correct. |
| Recall | Measures how many actual records in a class were correctly identified. |
| F1-Score | Combines precision and recall into one score. |
| Confusion Matrix | Shows correct and incorrect predictions for each class. |

> **Evaluation Note:** Add actual test-set performance results here when available. Do not report accuracy or other performance values unless they have been measured on a held-out test set.

---

## 📁 Project Structure

The exact file and folder names may differ depending on the implementation. A possible project structure is shown below:

```text
student-stress-prediction/
│
├── backend/
│   ├── main.py
│   ├── routes/
│   ├── models/
│   ├── services/
│   └── database/
│
├── frontend/
│   └── app.py
│
├── ml/
│   ├── dataset/
│   ├── notebooks/
│   ├── preprocessing.py
│   ├── train.py
│   └── saved_model/
│
├── requirements.txt
├── README.md
└── .gitignore
```

> **Note:** This is an illustrative structure. Update it to match the actual folders and files in your repository before publishing.

---

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have the following installed:

- Python 3.10 or higher
- pip
- Git
- MongoDB
- A code editor such as VS Code

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Open the Project Directory

```bash
cd <project-folder>
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

If your repository contains a `requirements.txt` file, run:

```bash
pip install -r requirements.txt
```

Otherwise, install the packages required by your implementation:

```bash
pip install streamlit fastapi uvicorn scikit-learn pandas numpy pymongo python-jose passlib
```

> Install only the dependencies used by your project. Authentication libraries and their required extras may vary depending on your implementation.

### 6. Configure MongoDB

Make sure MongoDB is running and configure the database connection using the settings expected by your application.

**Important:** Do not commit database credentials, secret keys, or other sensitive configuration values to a public repository.

---

## ▶️ Running the Application

The application uses separate commands for the FastAPI backend and Streamlit frontend.

### 1. Start the FastAPI Backend

Open a terminal in the directory containing your FastAPI application and run:

```bash
uvicorn main:app --reload
```

If your application module or FastAPI instance has a different name, replace `main:app` accordingly.

The API documentation is normally available at:

```text
http://127.0.0.1:8000/docs
```

### 2. Start the Streamlit Frontend

Open a second terminal, activate the virtual environment, and run:

```bash
streamlit run app.py
```

Replace `app.py` with your actual Streamlit entry-point filename if necessary.

The Streamlit application is normally available at:

```text
http://localhost:8501
```

---

## 📚 Learning Outcomes

This project provides practical experience in machine learning, backend development, database management, and full-stack application integration.

### Machine Learning and Data Science

- Building a supervised classification model using Scikit-learn.
- Applying Logistic Regression to a multi-class classification problem.
- Cleaning and preparing data using Pandas and NumPy.
- Working with structured questionnaire data.
- Training, testing, and evaluating machine learning models.
- Integrating a trained model into an application workflow.

### Backend Development

- Building REST APIs using FastAPI.
- Handling requests between frontend and backend components.
- Implementing JWT-based authentication and authorization.
- Separating API routes and application responsibilities.

### Database Management

- Connecting a Python application to MongoDB.
- Managing user records.
- Storing assessment results and prediction history.

### Full-Stack Integration

- Building an interactive interface using Streamlit.
- Connecting frontend components to backend APIs.
- Integrating machine learning predictions into a web application.
- Presenting results and recommendations in a user-friendly format.

---

## 🔮 Future Improvements

The project can be improved further through the following enhancements:

- **Model Comparison:** Compare Logistic Regression with Random Forest, Support Vector Machines, and Decision Trees.
- **Hyperparameter Tuning:** Find suitable model parameters using a controlled validation process.
- **Cross-Validation:** Evaluate model performance across multiple data splits.
- **Explainable Predictions:** Show which input factors contributed to a prediction, where supported by the model and methodology.
- **Historical Trend Analysis:** Visualize changes across a user's previous assessments.
- **Enhanced Dashboard:** Add clearer visual summaries and comparisons.
- **Improved Recommendations:** Expand recommendations using reliable, evidence-based sources.
- **Model Monitoring:** Track prediction patterns and evaluate whether model performance changes over time.

---

## ⚠️ Disclaimer

This project is developed for **educational and research purposes only**.

The system generates predictions from questionnaire responses using a machine learning classification model. These predictions are not medical diagnoses and should not be treated as clinically validated assessments of mental or physical health.

The recommendations are general informational suggestions. They do not replace professional medical or psychological advice, diagnosis, or treatment.

The model's predictions may be affected by dataset quality, sample size, feature selection, and training limitations. A predicted category should not be used as a measure of a student's personality, ability, or overall well-being.

Anyone experiencing significant or persistent stress should consider seeking support from a qualified healthcare or mental health professional.

---

## 👨‍💻 About the Project

The **AI Student Stress Prediction & Recommendation System** brings together machine learning, data processing, backend API development, authentication, database integration, and interactive dashboard development.

It demonstrates an end-to-end application workflow in which structured student responses are processed by a trained classification model, converted into understandable prediction results, and paired with relevant informational recommendations.

<p align="center">
  <strong>Built with Python, Machine Learning, FastAPI, Streamlit, and MongoDB.</strong>
  <br><br>
  <em>Exploring how machine learning can support student well-being through data-driven insights.</em>
</p>
