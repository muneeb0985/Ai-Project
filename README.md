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

<p align="center">
  <strong>Machine Learning • Stress Classification • Personalized Assessment • Recommendations • Full-Stack Integration</strong>
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Proposed Solution](#-proposed-solution)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Application Workflow](#-application-workflow)
- [Machine Learning Approach](#-machine-learning-approach)
- [Model Evaluation](#-model-evaluation)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Future Enhancements](#-future-enhancements)
- [Limitations and Responsible Use](#-limitations-and-responsible-use)
- [Project Objectives](#-project-objectives)
- [Learning Outcomes](#-learning-outcomes)

---

## 📖 Overview

The **AI Student Stress Prediction & Recommendation System** is a machine learning-based application designed to analyze student-related factors and predict their stress levels.

The system uses a **Logistic Regression classification model** trained on a dataset containing more than **1,000 student records**. It evaluates academic, lifestyle, and personal factors to classify students into four stress categories:

- Normal
- Low Stress
- Moderate Stress
- High Stress

Based on the predicted category, the application provides general recommendations to help students improve their daily routines, manage academic responsibilities, and maintain healthier lifestyle habits.

The project combines **Scikit-learn** for machine learning, **FastAPI** for backend API development, **Streamlit** for the interactive frontend, and **MongoDB** for database management.

### Project Highlights

| Component | Implementation |
|---|---|
| Application Type | Machine Learning-Based Student Assessment |
| Machine Learning Algorithm | Logistic Regression |
| Dataset | 1,000+ student records |
| Prediction Type | Multi-Class Classification |
| Prediction Categories | 4 Stress Categories |
| Backend | FastAPI |
| Frontend | Streamlit |
| Database | MongoDB |
| Authentication | JWT |

---

## 🎯 Problem Statement

Students face different academic and personal challenges that can affect their daily routines and overall well-being.

Factors such as academic workload, examination pressure, sleep patterns, screen time, physical activity, and social support may contribute to different stress levels.

Without a structured assessment system, students may find it difficult to understand how these factors relate to their stress levels.

This project addresses the problem by developing a machine learning-based application that analyzes student-related information, predicts stress categories, and provides general recommendations.

---

## 💡 Proposed Solution

The proposed system uses a structured student questionnaire to collect information about academic responsibilities, lifestyle habits, and personal circumstances.

The submitted information is processed by the FastAPI backend and passed to a trained Logistic Regression model.

The model predicts one of four stress categories. Based on the predicted category, the application provides relevant general recommendations.

The system also integrates JWT-based authentication and MongoDB to support user accounts and assessment history.

### Solution Pipeline

```text
Student Information
        |
        v
Student Questionnaire
        |
        v
Data Submission
        |
        v
FastAPI Backend
        |
        v
Data Processing
        |
        v
Logistic Regression Model
        |
        v
Stress Category Prediction
        |
        v
Recommendation Generation
        |
        v
Streamlit Dashboard
        |
        v
Assessment History
```

---

## ✨ Key Features

### 🧠 1. Machine Learning-Based Stress Prediction

Uses a supervised machine learning model to classify student stress levels.

- Logistic Regression classification.
- Analysis of multiple student-related factors.
- Four stress prediction categories.
- Training dataset containing more than 1,000 student records.

### 📋 2. Student Assessment Questionnaire

Collects information related to different aspects of student life.

| Category | Assessment Factors |
|---|---|
| Academic | Daily study hours, assignment workload, examination pressure, perceived academic performance |
| Lifestyle | Sleeping hours, physical activity frequency, screen time |
| Personal | Social support, financial concerns, living conditions |

These factors are submitted to the backend for processing and prediction.

### 💡 3. Recommendation System

Provides general suggestions based on the predicted stress category.

- Suggestions for better time management.
- Recommendations for maintaining healthy sleep routines.
- Encouragement of regular physical activity.
- Relaxation and stress-management suggestions.
- Guidance related to academic responsibilities and social support.

### 🔐 4. User Authentication

Implements JWT-based authentication to support secure user access.

- User registration.
- User login.
- JWT-based authentication.
- Protected access to user-related functionality.

### 🗄️ 5. MongoDB Database Integration

Uses MongoDB to manage application data.

- Stores user information.
- Maintains student assessment history.
- Supports access to previous assessment records.

### 📊 6. Interactive Dashboard

Developed using Streamlit to provide an interactive interface.

- Student assessment questionnaire.
- Displays predicted stress categories.
- Presents recommendations.
- Provides access to previous assessment records.

---

## 🛠️ Technology Stack

The application combines machine learning, backend development, frontend development, and database technologies.

### Technologies and Tools

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
</p>

### Technology Responsibilities

| Technology | Purpose |
|---|---|
| **Python 3.10+** | Main programming language. |
| **FastAPI** | Handles backend API development and application operations. |
| **Streamlit** | Provides the interactive frontend and dashboard. |
| **Scikit-learn** | Implements machine learning functionality. |
| **Logistic Regression** | Classifies student stress categories. |
| **Pandas** | Supports dataset loading and data processing. |
| **NumPy** | Handles numerical operations. |
| **MongoDB** | Stores user information and assessment history. |
| **JWT** | Supports user authentication. |

---

## 🏗️ System Architecture

The application follows a **frontend-backend architecture** in which Streamlit communicates with the FastAPI backend.

The backend handles incoming requests, authentication, prediction processing, and database operations. It also connects to the trained machine learning model to generate stress predictions.

### Architecture Diagram

```text
                 ┌─────────────────────────┐
                 │      STREAMLIT UI       │
                 │                         │
                 │  Student Questionnaire  │
                 │  Prediction Dashboard   │
                 │  Recommendations        │
                 └────────────┬────────────┘
                              |
                              v
                 ┌─────────────────────────┐
                 │        FASTAPI          │
                 │                         │
                 │  API Management         │
                 │  Authentication         │
                 │  Prediction Processing  │
                 │  Database Operations    │
                 └────────────┬────────────┘
                              |
                 ┌────────────┴────────────┐
                 |                         |
                 v                         v
      ┌────────────────────┐    ┌────────────────────┐
      │ MACHINE LEARNING   │    │      MONGODB       │
      │                    │    │                    │
      │ Logistic Regression│    │ User Information   │
      │ Stress Prediction  │    │ Assessment History │
      └────────────────────┘    └────────────────────┘
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Streamlit | Provides the student-facing interface and dashboard. |
| FastAPI | Handles backend requests and application operations. |
| Authentication | Manages JWT-based user authentication. |
| Machine Learning Model | Predicts student stress categories. |
| Recommendation System | Provides suggestions based on predicted categories. |
| MongoDB | Stores user information and assessment records. |

---

## 🔄 Application Workflow

The application follows a sequence of steps to process student information and generate results.

1. **User Registration/Login:** The student creates an account or logs into the application.
2. **Questionnaire:** The student provides information about academic, lifestyle, and personal factors.
3. **Data Submission:** The questionnaire information is submitted to the FastAPI backend.
4. **Data Processing:** The backend prepares the submitted information for the trained model.
5. **Stress Prediction:** The Logistic Regression model predicts the student's stress category.
6. **Recommendation Generation:** The system selects general recommendations based on the predicted category.
7. **Result Display:** The predicted category and recommendations are displayed through Streamlit.
8. **Assessment Storage:** Assessment information is stored in MongoDB.
9. **History Access:** Users can access their previous assessment records.

---

## 🤖 Machine Learning Approach

### Logistic Regression Classification

The project uses **Logistic Regression**, a supervised machine learning classification algorithm, to predict student stress categories.

The model learns relationships between student-related input factors and their corresponding stress categories using the training dataset.

Since the application predicts four possible categories, the model performs a multi-class classification task.

### Prediction Categories

| Category | Description |
|---|---|
| Normal | Indicates a normal stress classification. |
| Low Stress | Indicates a low stress classification. |
| Moderate Stress | Indicates a moderate stress classification. |
| High Stress | Indicates a high stress classification. |

### Machine Learning Pipeline

The machine learning process follows these general stages:

```text
       STUDENT DATASET
              |
              v
        DATA LOADING
              |
              v
   DATA INSPECTION AND CLEANING
              |
              v
      FEATURE PREPARATION
              |
              v
   TARGET VARIABLE SEPARATION
              |
              v
        TRAIN-TEST SPLIT
              |
              v
  LOGISTIC REGRESSION TRAINING
              |
              v
       MODEL EVALUATION
              |
              v
        TRAINED MODEL
              |
              v
      STRESS PREDICTION
```

### Model Evaluation

The model can be evaluated using standard classification metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures the proportion of correct predictions. |
| Precision | Measures how many predicted instances of a class are correct. |
| Recall | Measures how many actual instances of a class are correctly identified. |
| F1-Score | Combines precision and recall into a single metric. |
| Confusion Matrix | Shows correct and incorrect predictions across classes. |

Actual evaluation scores should be added after running the model evaluation.

---

## 📁 Project Structure

The following is an illustrative representation of the application's organization. Actual filenames and directories may vary depending on the implementation.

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

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure the following tools are installed:

- [Python 3.10+](https://www.python.org/)
- [Git](https://git-scm.com/)
- MongoDB
- Visual Studio Code or another code editor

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

If a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

Otherwise, install the main packages used by the project:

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

---

## 📈 Future Enhancements

Potential improvements to extend the application's functionality include:

- [ ] Experiment with additional machine learning classification algorithms.
- [ ] Apply hyperparameter tuning to improve model performance.
- [ ] Use cross-validation for more reliable model evaluation.
- [ ] Integrate explainable AI techniques to understand prediction factors.
- [ ] Improve the recommendation system.
- [ ] Add historical stress assessment trends.
- [ ] Enhance dashboard visualizations.
- [ ] Compare multiple assessments over time.
- [ ] Improve the overall user interface and experience.

---

## 🔒 Limitations and Responsible Use

The system is designed as an academic machine learning project. Its predictions should be interpreted carefully.

- **Dataset Dependency:** Predictions depend on the quality and representativeness of the training dataset.
- **Prediction Limitations:** Model predictions are estimates and may not accurately represent every student's situation.
- **General Recommendations:** Recommendations are general suggestions and not personalized medical treatment.
- **Not a Diagnostic Tool:** The application is not designed to diagnose mental health conditions.
- **Professional Support:** Students experiencing serious or ongoing difficulties should seek appropriate professional support.

---

## 🎓 Project Objectives

The main objectives of this project are:

1. Apply machine learning techniques to student stress classification.
2. Analyze relationships between academic, lifestyle, and personal factors.
3. Develop an interactive student stress assessment application.
4. Provide general recommendations based on predicted stress categories.
5. Integrate machine learning with backend APIs and database functionality.
6. Gain practical experience in developing a complete machine learning application.

---

## 📚 Learning Outcomes

This project provides practical experience with:

- Supervised Machine Learning.
- Logistic Regression Classification.
- Data Preprocessing and Feature Preparation.
- Model Training and Evaluation.
- FastAPI Backend Development.
- Streamlit Application Development.
- MongoDB Database Integration.
- JWT-Based Authentication.
- Machine Learning Model Integration.
- Full-Stack Application Architecture.

---

<p align="center">
  <strong>Machine Learning • Student Well-Being • Practical AI Development 🚀</strong>
</p>
