# 🧠 AI Student Stress Prediction & Recommendation System

### Machine Learning-Based Student Stress Classification and Well-Being Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/JWT-Authentication-black?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT">
</p>

---

## 📌 Overview

The **AI Student Stress Prediction & Recommendation System** is a machine learning-based application designed to analyze student-related factors and predict their stress levels.

The system uses a **Logistic Regression classification model** trained on a dataset containing more than **1,000 student records**. It evaluates different academic, lifestyle, and personal factors to classify students into four stress categories:

- Normal
- Low Stress
- Moderate Stress
- High Stress

Based on the predicted category, the system provides general recommendations to help students improve their daily routines, manage academic responsibilities, and maintain a healthier lifestyle.

The application combines a **FastAPI backend**, **Streamlit frontend**, **Scikit-learn machine learning model**, and **MongoDB database** to provide an interactive platform for student stress assessment.

## 🎯 Problem Statement

Students face different types of academic and personal challenges that can affect their daily lives and overall well-being.

Factors such as academic workload, examination pressure, sleep patterns, screen time, physical activity, and social support can contribute to different stress levels.

Without a structured assessment system, students may find it difficult to understand how these factors relate to their stress levels.

This project aims to provide a machine learning-based solution that analyzes these factors and generates stress-level predictions along with general recommendations.

## 💡 Proposed Solution

The system collects information through a structured student questionnaire and processes the submitted data using a trained Logistic Regression model.

The predicted stress category is then used to provide relevant recommendations.

The application also includes user authentication and MongoDB integration to support user accounts and assessment history.

## ✨ Key Features

### 🧠 Machine Learning-Based Stress Prediction
- Uses a Logistic Regression classification model.
- Analyzes multiple student-related factors.
- Predicts four stress categories.
- Uses a dataset containing more than 1,000 student records.

### 📋 Student Assessment Questionnaire
Collects information related to:

- Daily study hours
- Assignment workload
- Examination pressure
- Perceived academic performance
- Sleeping hours
- Physical activity frequency
- Screen time
- Social support
- Financial concerns
- Living conditions

### 💡 Recommendation System
- Generates recommendations based on the predicted stress category.
- Provides general lifestyle and academic suggestions.
- Encourages better time management and healthy daily routines.
- Offers suggestions related to sleep, physical activity, relaxation, and support.

### 🔐 User Authentication
- User registration and login.
- JWT-based authentication.
- Protected access to user-related functionality.

### 🗄️ Database Integration
- MongoDB database integration.
- Stores user information.
- Maintains student assessment history.

### 📊 Interactive Dashboard
- Built using Streamlit.
- Displays predicted stress categories.
- Presents recommendations.
- Provides access to previous assessment records.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Main programming language |
| FastAPI | Backend API development |
| Streamlit | Interactive frontend |
| Scikit-learn | Machine learning model |
| Logistic Regression | Stress classification |
| Pandas | Data processing |
| NumPy | Numerical operations |
| MongoDB | Database management |
| JWT | User authentication |

## 🏗️ System Architecture

The application follows a frontend-backend architecture in which Streamlit communicates with the FastAPI backend. The backend handles prediction requests, authentication, database operations, and communication with the trained machine learning model.

```text
                 ┌─────────────────────────┐
                 │      Streamlit UI       │
                 │                         │
                 │  Student Questionnaire  │
                 │  Prediction Dashboard   │
                 │  Recommendations        │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │       FastAPI           │
                 │                         │
                 │  API Management         │
                 │  Authentication         │
                 │  Prediction Processing  │
                 │  Database Operations    │
                 └────────────┬────────────┘
                              │
                 ┌────────────┴────────────┐
                 ▼                         ▼
      ┌────────────────────┐    ┌────────────────────┐
      │ Machine Learning   │    │     MongoDB        │
      │                    │    │                    │
      │ Logistic Regression│    │ User Information   │
      │ Stress Prediction  │    │ Assessment History  │
      └────────────────────┘    └────────────────────┘
```

## 🔄 Application Workflow

1. **User Registration/Login:** The student creates an account or logs into the application.
2. **Questionnaire:** The student provides information about academic, lifestyle, and personal factors.
3. **Data Submission:** The questionnaire data is submitted to the FastAPI backend.
4. **Data Processing:** The backend prepares the submitted information for the trained model.
5. **Stress Prediction:** The Logistic Regression model predicts the student's stress category.
6. **Recommendation Generation:** The system selects general recommendations based on the predicted category.
7. **Result Display:** The predicted stress category and recommendations are displayed through Streamlit.
8. **Assessment History:** Assessment information is stored in MongoDB for future access.

## 🤖 Machine Learning Approach

### Logistic Regression

The project uses **Logistic Regression**, a supervised machine learning classification algorithm, to predict student stress categories.

The model learns relationships between student-related input factors and their corresponding stress categories using the training dataset.

### Prediction Categories

| Category | Description |
|---|---|
| Normal | Indicates a normal stress classification |
| Low Stress | Indicates a low stress classification |
| Moderate Stress | Indicates a moderate stress classification |
| High Stress | Indicates a high stress classification |

### Machine Learning Pipeline

```text
Student Dataset
      │
      ▼
Data Loading
      │
      ▼
Data Inspection and Cleaning
      │
      ▼
Feature Preparation
      │
      ▼
Target Variable Separation
      │
      ▼
Train-Test Split
      │
      ▼
Logistic Regression Training
      │
      ▼
Model Evaluation
      │
      ▼
Trained Model
      │
      ▼
Stress Prediction
```

### Model Evaluation

The model can be evaluated using commonly used classification metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Actual evaluation scores should be added after running the model evaluation.

## 📁 Project Structure

The following is an illustrative structure. Adjust it according to the actual folders and files in your repository.

```text
AI-Student-Stress-Prediction/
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

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone <repository-url>
```

Navigate to the project directory:

```bash
cd <project-folder>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

If a `requirements.txt` file is not available, the following packages represent the technologies used in the project:

```bash
pip install streamlit fastapi uvicorn scikit-learn pandas numpy pymongo python-jose passlib
```

Install any additional packages required by your actual implementation.

### 4. Configure MongoDB

Make sure MongoDB is available and configure the database connection according to your backend implementation.

Keep database credentials and authentication secrets private. Do not upload sensitive configuration values to GitHub.

### 5. Run the Backend

If your FastAPI application uses `main.py` and exposes an `app` instance, run:

```bash
uvicorn main:app --reload
```

Adjust the command according to the actual location of your FastAPI application.

### 6. Run the Frontend

If your Streamlit application is located in `app.py`, run:

```bash
streamlit run app.py
```

Adjust the file path if your frontend entry point is different.

## 📈 Future Enhancements

Potential improvements include:

- Experimenting with additional machine learning classification algorithms.
- Hyperparameter tuning to improve model performance.
- Applying cross-validation for more reliable evaluation.
- Adding explainable AI techniques to understand prediction factors.
- Improving the recommendation system.
- Adding historical stress assessment trends.
- Enhancing dashboard visualizations.
- Comparing multiple assessments over time.
- Improving the overall user interface and experience.

## 🔒 Limitations and Responsible Use

- Predictions depend on the quality and representativeness of the training dataset.
- Model predictions are estimates and may not accurately represent every student's situation.
- Recommendations are general suggestions, not personalized medical treatment.
- The system is an academic machine learning project and is not intended to diagnose mental health conditions.
- Students experiencing serious or ongoing difficulties should seek appropriate professional support.

## 🎓 Project Objectives

The main objectives of this project are:

1. To apply machine learning techniques to student stress classification.
2. To identify relationships between academic, lifestyle, and personal factors.
3. To develop an interactive student stress assessment application.
4. To provide general recommendations based on predicted stress categories.
5. To integrate machine learning with backend APIs and database functionality.
6. To gain practical experience in developing a complete machine learning application.

## 📚 Learning Outcomes

Through this project, the following concepts are explored:

- Supervised machine learning.
- Logistic Regression classification.
- Data preprocessing and feature preparation.
- Model training and evaluation.
- FastAPI backend development.
- Streamlit application development.
- MongoDB database integration.
- JWT-based authentication.
- Integration of machine learning models into applications.

## 👨‍💻 About the Project

The **AI Student Stress Prediction & Recommendation System** demonstrates how machine learning can be integrated into a full-stack application to analyze student-related information, classify stress categories, and provide general recommendations.

It combines machine learning, backend development, database management, and interactive dashboard development in a single project.

---

<p align="center">
  <b>Developed as a Machine Learning and Full-Stack Development Project</b>
</p>
