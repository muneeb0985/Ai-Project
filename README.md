# 🧠 AI Student Stress Prediction & Recommendation System

### Machine Learning-Based Student Stress Classification and Well-Being Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine_Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/JWT-Authentication-black?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT">
</p>

<p align="center">
  <strong>Machine Learning • Stress Classification • Student Assessment • Personalized Recommendations • Full-Stack Integration</strong>
</p>

---

## 📑 Table of Contents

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
- [Running the Application](#-running-the-application)
- [Future Enhancements](#-future-enhancements)
- [Limitations and Responsible Use](#-limitations-and-responsible-use)
- [Project Objectives](#-project-objectives)
- [Learning Outcomes](#-learning-outcomes)

---

## 📖 Overview

The **AI Student Stress Prediction & Recommendation System** is a machine learning-based application designed to analyze student-related factors and predict their stress levels.

The system uses a **Logistic Regression classification model** trained on a dataset containing more than **1,000 student records**.

It considers different academic, lifestyle, and personal factors to classify students into four stress categories:

- Normal
- Low Stress
- Moderate Stress
- High Stress

After predicting a stress category, the application provides general recommendations to help students improve their daily routines, manage academic responsibilities, and maintain healthier lifestyle habits.

The project combines machine learning, backend development, frontend development, and database management into one application.

It uses:

- **Scikit-learn** for machine learning and stress classification.
- **FastAPI** for backend API development.
- **Streamlit** for the interactive frontend.
- **MongoDB** for storing user information and assessment history.
- **JWT** for user authentication.

### ✨ Key Highlights

- 🧠 Machine learning-based student stress classification.
- 📊 Dataset containing more than 1,000 student records.
- 🎯 Four-class stress prediction.
- 📋 Structured student assessment questionnaire.
- 💡 Recommendations based on predicted stress categories.
- 🔐 JWT-based user authentication.
- 🗄️ MongoDB integration for user and assessment data.
- ⚡ FastAPI backend for application operations.
- 🖥️ Interactive Streamlit dashboard.
- 📚 Access to previous assessment records.

### Project Information

| Component | Implementation |
|---|---|
| Project Name | AI Student Stress Prediction & Recommendation System |
| Category | Artificial Intelligence / Machine Learning |
| Programming Language | Python 3.10+ |
| Machine Learning Algorithm | Logistic Regression |
| Dataset | 1,000+ student records |
| Prediction Type | Multi-Class Classification |
| Prediction Categories | 4 Stress Categories |
| Backend | FastAPI |
| Frontend | Streamlit |
| Database | MongoDB |
| Authentication | JWT |
| ML Library | Scikit-learn |

---

## 🎯 Problem Statement

Students face different academic and personal challenges that can affect their daily routines and overall well-being.

Factors such as academic workload, examination pressure, sleeping habits, screen time, physical activity, and social support may be related to different stress levels.

Without a structured assessment system, students may find it difficult to understand how these factors relate to their stress levels.

This project addresses the problem by developing a machine learning-based application that:

1. Collects information about academic, lifestyle, and personal factors.
2. Analyzes the submitted information using a trained machine learning model.
3. Predicts one of four stress categories.
4. Provides general recommendations based on the predicted category.
5. Maintains assessment records for future reference.

**Main Goal:** Develop an accessible machine learning application that helps students understand their assessment results and become more aware of factors that may affect their well-being.

---

## 💡 Proposed Solution

The proposed system uses a structured student questionnaire to collect information about academic responsibilities, lifestyle habits, and personal circumstances.

The submitted information is sent to the FastAPI backend, where it is processed and passed to a trained Logistic Regression model.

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

The application uses a supervised machine learning model to classify student stress levels.

**Capabilities:**

- Logistic Regression classification.
- Analysis of multiple student-related factors.
- Four stress prediction categories.
- Training dataset containing more than 1,000 student records.
- Automated prediction through the backend.

### 📋 2. Student Assessment Questionnaire

The system collects information related to different aspects of student life.

| Category | Assessment Factors |
|---|---|
| Academic | Daily study hours, assignment workload, examination pressure, perceived academic performance |
| Lifestyle | Sleeping hours, physical activity frequency, screen time |
| Personal | Social support, financial concerns, living conditions |

The collected information is submitted to the backend for processing and prediction.

### 💡 3. Recommendation System

After predicting a stress category, the application provides general suggestions related to student well-being.

**Recommendation Areas:**

- Better time management.
- Maintaining healthy sleep routines.
- Regular physical activity.
- Relaxation and stress-management practices.
- Managing academic responsibilities.
- Building and maintaining social support.

### 🔐 4. User Authentication

The application implements JWT-based authentication to support user access.

**Capabilities:**

- User registration.
- User login.
- JWT-based authentication.
- Protected access to user-related functionality.

### 🗄️ 5. MongoDB Database Integration

MongoDB is used to manage application data.

**Capabilities:**

- Store user information.
- Maintain student assessment history.
- Support access to previous assessment records.

### 📊 6. Interactive Dashboard

The Streamlit frontend provides an interface for interacting with the application.

**Capabilities:**

- Student assessment questionnaire.
- Display predicted stress categories.
- Present recommendations.
- Provide access to previous assessment records.

---

## 🛠️ Technology Stack

The application combines machine learning, backend development, frontend development, and database technologies.

### Technologies and Tools

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT">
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

The application follows a frontend-backend architecture in which Streamlit communicates with the FastAPI backend.

The backend handles incoming requests, authentication, prediction processing, and database operations. It also connects to the trained machine learning model to generate stress predictions.

### Architecture Diagram

```text
              +---------------------------+
              |        STREAMLIT UI       |
              |                           |
              |   Student Questionnaire   |
              |   Prediction Dashboard    |
              |   Recommendations         |
              |   Assessment History      |
              +-------------+-------------+
                            |
                            | API Requests
                            v
              +---------------------------+
              |         FASTAPI           |
              |                           |
              |   API Management          |
              |   Authentication          |
              |   Prediction Processing   |
              |   Database Operations     |
              +-------------+-------------+
                            |
                 +----------+----------+
                 |                     |
                 v                     v
       +--------------------+  +--------------------+
       | MACHINE LEARNING   |  |      MONGODB       |
       |                    |  |                    |
       | Logistic Regression|  | User Information   |
       | Stress Prediction  |  | Assessment History |
       +--------------------+  +--------------------+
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

### Architecture Benefits

- Separation of frontend and backend responsibilities.
- Independent API and user interface development.
- Centralized database management.
- Reusable machine learning components.
- Organized authentication and prediction workflows.
- Easier maintenance and future improvements.

---

## 🔄 Application Workflow

The application follows a sequence of steps to process student information and generate results.

### Step-by-Step Process

| Step | Operation | Description |
|---|---|---|
| 1 | User Registration / Login | The student creates an account or logs into the application. |
| 2 | Questionnaire | The student provides academic, lifestyle, and personal information. |
| 3 | Data Submission | Questionnaire information is submitted to FastAPI. |
| 4 | Data Processing | The backend prepares the information for the trained model. |
| 5 | Stress Prediction | Logistic Regression predicts the student's stress category. |
| 6 | Recommendation Generation | The system selects general recommendations based on the predicted category. |
| 7 | Result Display | The predicted category and recommendations are displayed through Streamlit. |
| 8 | Assessment Storage | Assessment information is stored in MongoDB. |
| 9 | History Access | Users can access their previous assessment records. |

### Workflow Diagram

```text
       User Registration / Login
                  |
                  v
        Student Questionnaire
                  |
                  v
           Submit Answers
                  |
                  v
           FastAPI Backend
                  |
                  v
          Process Features
                  |
                  v
      Logistic Regression Model
                  |
                  v
       Predicted Stress Level
                  |
                  v
      Generate Recommendations
                  |
                  v
        Display Results in UI
                  |
                  v
         Store Assessment
                  |
                  v
          MongoDB Database
                  |
                  v
         Assessment History
```

---

## 🤖 Machine Learning Approach

### Logistic Regression Classification

The project uses **Logistic Regression**, a supervised machine learning classification algorithm, to predict student stress categories.

The model learns relationships between student-related input factors and their corresponding stress categories using the training dataset.

Although its name contains the word "Regression", Logistic Regression is commonly used for classification problems.

Since this application predicts four possible categories, it performs a **multi-class classification task**.

### Prediction Categories

| Category | Description |
|---|---|
| Normal | Indicates a normal stress classification. |
| Low Stress | Indicates a low stress classification. |
| Moderate Stress | Indicates a moderate stress classification. |
| High Stress | Indicates a high stress classification. |

### Input Features

The model considers different student-related factors.

| Feature Group | Example Factors |
|---|---|
| Academic | Study hours, assignment workload, examination pressure, academic performance |
| Lifestyle | Sleeping hours, physical activity, screen time |
| Personal | Social support, financial concerns, living conditions |

### How Logistic Regression Works

Logistic Regression estimates the probability of an input belonging to a particular class.

For a multi-class classification problem, the model can calculate probabilities for all four stress categories and select the category with the highest predicted probability.

The general Softmax function used for multi-class probability estimation is:

\[
P(y=k \mid x) =
\frac{e^{z_k}}{\sum_{j=1}^{K}e^{z_j}}
\]

Where:

- \(P(y=k \mid x)\) is the probability of belonging to class \(k\).
- \(z_k\) is the model score for class \(k\).
- \(K\) is the total number of classes.
- \(x\) represents the input features.

The predicted category is selected based on the highest probability.

### Machine Learning Pipeline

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

### Model Training Process

1. Load the student dataset.
2. Inspect and prepare the available records.
3. Separate input features and target labels.
4. Split the dataset into training and testing sets.
5. Train the Logistic Regression classifier.
6. Evaluate the trained model.
7. Use the trained model for stress classification.

---

## 📊 Model Evaluation

The model can be evaluated using standard classification metrics.

These metrics help measure how effectively the model predicts the four stress categories.

| Metric | Purpose |
|---|---|
| Accuracy | Measures the proportion of correct predictions. |
| Precision | Measures how many predicted instances of a class are correct. |
| Recall | Measures how many actual instances of a class are correctly identified. |
| F1-Score | Combines precision and recall into a single metric. |
| Confusion Matrix | Shows correct and incorrect predictions across classes. |

### Evaluation Formulas

**Accuracy**

\[
Accuracy = \frac{Correct\ Predictions}{Total\ Predictions}
\]

**Precision**

\[
Precision = \frac{TP}{TP+FP}
\]

**Recall**

\[
Recall = \frac{TP}{TP+FN}
\]

**F1-Score**

\[
F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
\]

Where:

- TP = True Positives
- FP = False Positives
- FN = False Negatives

**Evaluation Note:** Actual evaluation scores should be added after running the model evaluation. No accuracy or performance score is assumed in this README.

---

## 📁 Project Structure

The following is an illustrative representation of how the application can be organized.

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

### Directory Description

| Directory | Responsibility |
|---|---|
| `backend/` | Contains the FastAPI backend functionality. |
| `backend/routes/` | Organizes backend API routes. |
| `backend/models/` | Contains model-related components. |
| `backend/services/` | Contains application processing logic. |
| `backend/database/` | Handles database operations. |
| `frontend/` | Contains the Streamlit application. |
| `ml/` | Contains machine learning-related files. |
| `ml/dataset/` | Stores dataset files. |
| `ml/notebooks/` | Contains experimentation notebooks. |
| `ml/saved_model/` | Stores trained model files. |

> **Note:** This structure is illustrative. Update the directories and filenames according to your actual repository.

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

**Linux / macOS:**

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

## ▶️ Running the Application

The backend and frontend should be started in separate terminals during local development.

### Terminal 1: FastAPI Backend

Activate the Python virtual environment and run:

```bash
uvicorn main:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive documentation:

```text
http://127.0.0.1:8000/docs
```

### Terminal 2: Streamlit Frontend

Run:

```bash
streamlit run app.py
```

Streamlit will display the local application URL in the terminal.

Open that URL in your browser to access the student stress assessment application.

> **Note:** These commands assume the backend and frontend entry points are named `main.py` and `app.py`. Adjust them according to your actual project structure.

---

## 🚀 Future Enhancements

The application can be extended with additional capabilities to improve prediction performance, recommendations, and user experience.

### Machine Learning Improvements

- [ ] **Algorithm Comparison:** Experiment with Random Forest, Decision Tree, and other classification algorithms.
- [ ] **Hyperparameter Tuning:** Optimize model parameters to improve performance.
- [ ] **Cross-Validation:** Evaluate model performance across different data splits.
- [ ] **Explainable AI:** Help users understand which input factors influenced predictions.
- [ ] **Model Comparison:** Compare the performance of different trained models.
- [ ] **Class Imbalance Handling:** Explore methods to handle unequal numbers of records across stress categories.

### Recommendation System Improvements

- [ ] **Improved Recommendations:** Provide more relevant suggestions for each stress category.
- [ ] **Personalized Suggestions:** Consider individual assessment factors when generating recommendations.
- [ ] **Additional Recommendation Categories:** Expand the range of available well-being suggestions.

### Dashboard and Application Improvements

- [ ] **Assessment History Visualization:** Display previous assessment results in charts.
- [ ] **Progress Tracking:** Allow users to compare their assessments over time.
- [ ] **Dashboard Analytics:** Introduce additional visualizations and summaries.
- [ ] **User Experience Improvements:** Improve navigation and interface design.
- [ ] **Assessment Reports:** Provide downloadable assessment summaries.

---

## 🔒 Limitations and Responsible Use

The system is designed as an academic machine learning project. Its predictions should be interpreted carefully.

- **Dataset Dependency:** Predictions depend on the quality and representativeness of the training dataset.
- **Prediction Limitations:** Model predictions are estimates and may not accurately represent every student's situation.
- **General Recommendations:** Recommendations are general suggestions and not personalized medical treatment.
- **Not a Diagnostic Tool:** The application is not designed to diagnose mental health conditions.
- **Professional Support:** Students experiencing serious or ongoing difficulties should seek appropriate professional support.
- **Privacy:** Student information and assessment records should be handled responsibly and protected from unauthorized access.

### Responsible AI Considerations

- Student information should be collected and stored securely.
- Users should understand how their assessment information is used.
- Authentication and access controls should protect personal assessment records.
- Model predictions should not be treated as medical diagnoses.
- Recommendations should support awareness rather than replace professional guidance.

---

## 🎯 Project Objectives

The main objectives of this project are:

1. Apply machine learning techniques to student stress classification.
2. Analyze relationships between academic, lifestyle, and personal factors.
3. Develop an interactive student stress assessment application.
4. Provide general recommendations based on predicted stress categories.
5. Integrate machine learning with backend APIs and database functionality.
6. Implement JWT-based authentication.
7. Maintain assessment records using MongoDB.
8. Gain practical experience in developing a complete machine learning application.

---

## 📚 Learning Outcomes

Developing this project provides practical experience across several areas of software engineering and artificial intelligence.

### Machine Learning

- Understanding supervised machine learning.
- Implementing Logistic Regression classification.
- Working with structured datasets.
- Performing data preprocessing and feature preparation.
- Training and evaluating classification models.
- Understanding multi-class prediction.
- Applying classification evaluation metrics.

### Backend Development

- Developing REST APIs using FastAPI.
- Processing incoming application requests.
- Integrating machine learning models into backend services.
- Implementing JWT-based authentication.
- Organizing backend application logic.

### Database Management

- Working with MongoDB.
- Storing user information.
- Maintaining assessment records.
- Integrating database operations into backend applications.

### Frontend Development

- Building interactive interfaces using Streamlit.
- Creating student assessment forms.
- Displaying machine learning predictions.
- Presenting recommendation results.
- Developing dashboard functionality.

### Software Engineering

- Designing frontend-backend architecture.
- Integrating machine learning with application services.
- Organizing application components.
- Developing a complete machine learning-based application.
- Understanding the connection between AI models and real-world software applications.

---

<p align="center">
  <strong>🧠 Machine Learning • Student Well-Being • Practical AI Development 🚀</strong>
</p>

<p align="center">
  <strong>Turning Student Data into Meaningful Insights.</strong>
</p>
