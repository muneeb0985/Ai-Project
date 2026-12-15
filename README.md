# 🧠 AI Student Stress Prediction & Recommendation System

### Machine Learning-Based Student Stress Classification and Well-Being Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--learn-Machine_Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
</p>

<p align="center">
  <strong>An end-to-end machine learning application that analyzes student questionnaire responses, predicts stress categories, and provides personalized well-being recommendations.</strong>
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Dataset and Input Features](#-dataset-and-input-features)
- [Technology Stack](#️-technology-stack)
- [System Architecture](#️-system-architecture)
- [System Workflow](#-system-workflow)
- [Machine Learning Approach](#-machine-learning-approach)
- [Recommendation System](#-recommendation-system)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#️-running-the-application)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Limitations and Disclaimer](#️-limitations-and-disclaimer)
- [About the Project](#-about-the-project)

---

## 📌 Overview

The **AI Student Stress Prediction & Recommendation System** is a machine learning-based application designed to analyze factors associated with student stress and provide meaningful insights through an interactive assessment platform.

Students experience different levels of stress due to academic workload, examination pressure, sleeping habits, physical activity, financial concerns, social support, and other lifestyle factors.

This project uses a structured questionnaire to collect student information and applies a **Logistic Regression classification model** trained on a dataset containing **1,000+ student records**.

The system classifies student responses into four predefined categories:

- Normal
- Low Stress
- Moderate Stress
- High Stress

Based on the predicted category, the application provides general lifestyle and well-being recommendations to help students understand potential stress indicators and identify areas where healthier habits may be beneficial.

The application combines machine learning, backend API development, authentication, database management, and interactive visualization into an integrated platform.

### Key Highlights

- Machine learning-based multi-class stress classification.
- Dataset containing 1,000+ student records.
- Structured student assessment questionnaire.
- Logistic Regression classification model.
- Four predefined stress categories.
- Category-based well-being recommendations.
- REST API development using FastAPI.
- JWT-based authentication.
- MongoDB integration for assessment records.
- Interactive dashboard using Streamlit.
- Assessment history and result visualization.

### Project at a Glance

| Component | Description |
|---|---|
| Project Type | Machine Learning Application |
| Learning Approach | Supervised Learning |
| ML Algorithm | Logistic Regression |
| Classification | Multi-Class |
| Dataset Size | 1,000+ student records |
| Backend | FastAPI |
| Frontend | Streamlit |
| Database | MongoDB |
| Authentication | JWT |

---

## 🎯 Problem Statement

Students experience different forms of stress due to academic pressure, examination preparation, financial difficulties, lifestyle habits, personal challenges, and social conditions.

Identifying these factors and understanding their relationship with student stress can be difficult without a structured assessment process.

Traditional approaches to understanding student stress may lack automated analysis, consistent assessment, and easily accessible feedback.

This project addresses these challenges by developing a machine learning-based platform that analyzes student questionnaire responses and classifies them into predefined stress categories.

### Proposed Solution

The system provides an integrated platform that:

1. Collects information about academic, lifestyle, and personal factors.
2. Processes questionnaire responses using data preprocessing techniques.
3. Applies a trained machine learning model to classify stress categories.
4. Displays understandable prediction results.
5. Provides general recommendations based on the predicted category.
6. Maintains assessment history for future reference.

The primary goal is to demonstrate how machine learning can be integrated into a practical application to support student well-being awareness.

---

## 🎯 Project Objectives

The main objectives of this project include:

- Develop a supervised machine learning model for student stress classification.
- Implement multi-class classification using Logistic Regression.
- Analyze multiple factors associated with student stress.
- Process structured questionnaire data for machine learning predictions.
- Provide understandable classification results.
- Develop a recommendation mechanism based on predicted categories.
- Build REST APIs using FastAPI.
- Implement user registration and JWT-based authentication.
- Store user information and assessment history in MongoDB.
- Integrate the machine learning model with an interactive Streamlit interface.

---

## ✨ Key Features

### 1. Student Stress Assessment

The application collects information through a structured questionnaire covering different aspects of student life.

**Features:**

- **Structured Questionnaire:** Collects information about academic pressure, lifestyle, and personal circumstances.
- **Multiple Input Factors:** Considers different aspects of student life.
- **Input Validation:** Supports collecting structured responses.
- **Input Processing:** Prepares questionnaire responses in the format required by the trained model.

### 2. Machine Learning-Based Prediction

The system uses a Logistic Regression model to classify student questionnaire responses.

**Features:**

- **Logistic Regression:** Implements supervised classification using Scikit-learn.
- **Multi-Class Classification:** Predicts one of four predefined stress categories.
- **Prediction Results:** Displays the predicted category in an understandable format.
- **Model Evaluation:** Supports evaluation through classification metrics.

### 3. Personalized Well-Being Recommendations

The recommendation mechanism provides general suggestions based on the predicted stress category.

**Features:**

- **Category-Based Suggestions:** Provides recommendations according to the predicted category.
- **Lifestyle Guidance:** Includes suggestions related to sleeping habits, physical activity, and daily routines.
- **Well-Being Support:** Provides informational suggestions related to stress management.
- **Actionable Information:** Helps students identify possible areas for lifestyle improvement.

### 4. Authentication and User Management

The application includes authentication functionality to support individual user accounts.

**Features:**

- User registration and account creation.
- Secure login using JWT authentication.
- Token-based authorization for protected functionality.
- Assessment history associated with user records.

### 5. Interactive Dashboard

The Streamlit interface provides a centralized environment for completing assessments and reviewing results.

**Features:**

- Interactive questionnaire.
- Stress prediction visualization.
- Recommendation display.
- Previous assessment history.
- Dashboard insights for easier result interpretation.

---

## 📊 Dataset and Input Features

The project uses a dataset containing **1,000+ student records** for machine learning model development.

The dataset represents different academic, lifestyle, behavioral, and environmental factors associated with student stress.

### Dataset Feature Categories

#### 1. Academic Factors

These features represent the academic workload and pressure experienced by students.

- Daily study hours.
- Assignment workload.
- Examination pressure.
- Perceived academic performance.

#### 2. Lifestyle Factors

These features describe students' daily habits and routines.

- Average sleeping hours.
- Physical activity frequency.
- Daily screen time.

#### 3. Psychological and Environmental Factors

These features represent personal and environmental circumstances.

- Social support.
- Financial concerns.
- Living conditions.

### Data Preprocessing Workflow

Before training the model, the dataset follows a preparation process.

| Stage | Description |
|---|---|
| Data Loading | Load the student dataset for analysis. |
| Data Inspection | Examine the dataset and understand its structure. |
| Data Cleaning | Identify missing, inconsistent, and invalid values. |
| Feature Preparation | Prepare input features for machine learning. |
| Target Separation | Separate input variables from target stress categories. |
| Train-Test Split | Divide the dataset into training and testing sets. |
| Model Training | Train the Logistic Regression classifier. |
| Model Evaluation | Evaluate the model using classification metrics. |
| Model Saving | Save the trained model for application integration. |

> **Dataset Note:** The feature categories described above represent the project's conceptual input groups. Actual dataset columns, preprocessing operations, and data sources should be documented according to the implemented dataset.

---

## 🛠️ Technology Stack

The project uses Python-based technologies to develop the machine learning model, backend services, frontend interface, and database integration.

### Technology Overview

| Category | Technology | Purpose |
|---|---|---|
| Programming Language | Python 3.10+ | Main development language |
| Frontend | Streamlit | Interactive questionnaire and dashboard |
| Backend | FastAPI | REST API development |
| Machine Learning | Scikit-learn | Logistic Regression and model evaluation |
| Data Processing | Pandas | Dataset loading and manipulation |
| Numerical Computing | NumPy | Numerical operations |
| Database | MongoDB | User records and assessment history |
| Authentication | JWT | Authentication and authorization |

### Technology Badges

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
</p>

---

## 🏗️ System Architecture

The application follows a modular architecture that separates frontend functionality, backend services, machine learning operations, authentication, and database management.

The Streamlit frontend collects student information and displays prediction results. FastAPI handles API requests and backend operations, while the machine learning component performs stress classification.

MongoDB is used to manage user information and assessment records.

### High-Level Architecture

```text
                  ┌─────────────────────────┐
                  │                         │
                  │      Student/User       │
                  │                         │
                  └────────────┬────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │                         │
                  │    Streamlit Frontend   │
                  │                         │
                  │  - Questionnaire        │
                  │  - Dashboard            │
                  │  - Prediction Results   │
                  │  - Recommendations      │
                  │                         │
                  └────────────┬────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │                         │
                  │     FastAPI Backend     │
                  │                         │
                  │  - REST APIs            │
                  │  - Authentication      │
                  │  - Request Handling    │
                  │  - Application Logic   │
                  │                         │
                  └────────────┬────────────┘
                               │
                    ┌──────────┴───────────┐
                    │                      │
                    ▼                      ▼
          ┌──────────────────┐   ┌──────────────────┐
          │                  │   │                  │
          │ Machine Learning │   │     MongoDB      │
          │                  │   │                  │
          │ - Preprocessing  │   │ - User Records   │
          │ - Logistic Reg.  │   │ - Assessments    │
          │ - Classification │   │ - Prediction Data│
          │                  │   │                  │
          └──────────────────┘   └──────────────────┘
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Streamlit | Collects questionnaire responses and displays results. |
| FastAPI | Handles API requests and backend operations. |
| JWT | Supports user authentication and authorization. |
| Machine Learning Model | Classifies student responses into stress categories. |
| Recommendation Logic | Selects recommendations according to predicted categories. |
| MongoDB | Stores user information and assessment history. |

---

## ⚙️ System Workflow

The application follows a structured workflow, beginning with user authentication and ending with prediction results and assessment storage.

### End-to-End Workflow

```text
                   STUDENT
                      │
                      ▼
                Register / Login
                      │
                      ▼
               JWT Authentication
                      │
                      ▼
             Complete Questionnaire
                      │
                      ▼
                Submit Responses
                      │
                      ▼
                FastAPI Backend
                      │
                      ▼
                 Input Processing
                      │
                      ▼
            Logistic Regression Model
                      │
                      ▼
               Stress Classification
                      │
                      ▼
             Recommendation Selection
                      │
                      ▼
                Display Results
                      │
                      ▼
              Save Assessment Record
                      │
                      ▼
                    MongoDB
```

### Workflow Explanation

**Step 1: User Authentication**

The student creates an account or logs in using the authentication system. JWT tokens support access to protected functionality.

**Step 2: Questionnaire Completion**

The student answers questions related to academic workload, sleeping habits, physical activity, screen time, social support, and other relevant factors.

**Step 3: Response Submission**

The questionnaire responses are submitted to the FastAPI backend through API requests.

**Step 4: Input Preprocessing**

The backend prepares the submitted information according to the input format expected by the trained machine learning model.

**Step 5: Stress Prediction**

The Logistic Regression model processes the prepared features and predicts one of the four configured stress categories.

**Step 6: Recommendation Selection**

The recommendation mechanism selects general well-being suggestions associated with the predicted category.

**Step 7: Result Visualization**

The Streamlit interface displays the predicted category and corresponding recommendations.

**Step 8: Assessment Storage**

The assessment information and prediction results are stored in MongoDB for future reference.

---

## 🤖 Machine Learning Approach

The project uses **Logistic Regression**, a supervised machine learning algorithm, to classify student questionnaire responses into four predefined categories.

### Why Logistic Regression?

Logistic Regression is a classification algorithm that estimates the probability of an input belonging to a particular class.

It is suitable for demonstrating multi-class classification problems where the objective is to assign input records to predefined categories.

In this project, the algorithm analyzes questionnaire-related features and predicts the corresponding stress category.

### Prediction Categories

| Category | Description |
|---|---|
| Normal | Responses classified within the normal category. |
| Low Stress | Responses classified within the low-stress category. |
| Moderate Stress | Responses classified within the moderate-stress category. |
| High Stress | Responses classified within the high-stress category. |

### Model Development Workflow

```text
             Student Dataset
                    │
                    ▼
               Data Inspection
                    │
                    ▼
                Data Cleaning
                    │
                    ▼
             Feature Preparation
                    │
                    ▼
               Target Separation
                    │
                    ▼
                Train-Test Split
                    │
                    ▼
            Logistic Regression
                    │
                    ▼
                 Model Testing
                    │
                    ▼
               Model Evaluation
                    │
                    ▼
                Model Saving
                    │
                    ▼
           Application Integration
```

### Model Evaluation Metrics

The model can be evaluated using the following classification metrics:

| Metric | Explanation |
|---|---|
| Accuracy | Measures the overall percentage of correct predictions. |
| Precision | Measures how many predictions for a particular class were correct. |
| Recall | Measures how many actual records of a class were correctly identified. |
| F1-Score | Combines precision and recall into one evaluation score. |
| Confusion Matrix | Shows correct and incorrect predictions for each class. |

> **Model Evaluation Note:** Actual accuracy, precision, recall, and F1-score values should be added after evaluating the model on a held-out test dataset. No performance values are assumed in this README.

---

## 💡 Recommendation System

The application includes a category-based recommendation mechanism that provides general suggestions according to the predicted stress category.

The objective is to make the prediction more understandable by providing relevant informational guidance.

### Recommendation Categories

| Predicted Category | Recommendation Focus |
|---|---|
| Normal | Maintain healthy daily routines and habits. |
| Low Stress | Maintain a balanced lifestyle and healthy sleep schedule. |
| Moderate Stress | Focus on time management, physical activity, and relaxation. |
| High Stress | Consider seeking appropriate support and using healthy stress-management strategies. |

### Recommendation Workflow

1. Receive the predicted stress category.
2. Identify the corresponding recommendation category.
3. Retrieve relevant general well-being suggestions.
4. Display the recommendations alongside the prediction result.

The recommendations are informational and should not be considered medical prescriptions or psychological diagnoses.

---

## 📁 Project Structure

The following is an illustrative project structure. Actual folder and file names should be updated according to the repository implementation.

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

### Directory Description

| Folder/File | Purpose |
|---|---|
| `backend/` | Contains FastAPI backend functionality. |
| `backend/routes/` | Handles API endpoints. |
| `backend/models/` | Contains application and data models. |
| `backend/services/` | Contains backend business logic. |
| `backend/database/` | Handles database connectivity and operations. |
| `frontend/` | Contains the Streamlit application. |
| `ml/dataset/` | Contains the machine learning dataset. |
| `ml/notebooks/` | Contains experimentation notebooks. |
| `ml/preprocessing.py` | Handles data preprocessing. |
| `ml/train.py` | Contains model training functionality. |
| `ml/saved_model/` | Stores the trained model. |

---

## 🚀 Installation and Setup

Follow these instructions to configure and run the application locally.

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or higher
- pip
- Git
- MongoDB
- Visual Studio Code or another code editor

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd <project-folder>
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

If a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

Alternatively, install the main dependencies:

```bash
pip install streamlit fastapi uvicorn scikit-learn pandas numpy pymongo python-jose passlib
```

Install only the packages required by the actual implementation. Authentication libraries may require additional dependencies or optional extras depending on their configuration.

### 6. Configure MongoDB

Make sure MongoDB is installed and running.

Configure the database connection according to the application's database settings.

**Security Reminders:**

- Do not upload database credentials to GitHub.
- Do not expose JWT secret keys.
- Keep sensitive configuration values outside publicly accessible source code.

---

## ▶️ Running the Application

The application uses separate processes for the FastAPI backend and Streamlit frontend.

### 1. Start the FastAPI Backend

Open a terminal in the directory containing your FastAPI application.

Run:

```bash
uvicorn main:app --reload
```

If your main application file is located inside a different directory, adjust the module path accordingly.

The backend will normally run at:

```text
http://127.0.0.1:8000
```

### 2. Access API Documentation

FastAPI provides interactive API documentation through Swagger UI.

Open:

```text
http://127.0.0.1:8000/docs
```

This interface allows you to inspect and test available API endpoints.

### 3. Start the Streamlit Frontend

Open another terminal and activate the virtual environment.

Run:

```bash
streamlit run app.py
```

Replace `app.py` with the actual Streamlit entry-point filename if necessary.

The frontend will normally be available at:

```text
http://localhost:8501
```

---

## 📚 Learning Outcomes

This project demonstrates practical experience in machine learning development, data processing, backend engineering, database integration, and full-stack application development.

### Machine Learning and Data Science

- Understanding supervised machine learning.
- Implementing Logistic Regression for multi-class classification.
- Working with structured questionnaire datasets.
- Cleaning and preparing data using Pandas and NumPy.
- Splitting datasets into training and testing sets.
- Evaluating classification models.
- Integrating trained machine learning models into applications.

### Backend Development

- Building REST APIs using FastAPI.
- Handling frontend-to-backend communication.
- Implementing JWT-based authentication.
- Managing API requests and responses.
- Organizing backend functionality into separate components.

### Database Management

- Integrating MongoDB with a Python application.
- Managing user information.
- Storing assessment records.
- Maintaining prediction history.

### Full-Stack Development

- Building interactive interfaces using Streamlit.
- Connecting frontend components with backend APIs.
- Integrating machine learning predictions into an application.
- Displaying prediction results and recommendations.
- Developing an end-to-end application workflow.

---

## 🔮 Future Improvements

The project can be extended through additional machine learning capabilities and application enhancements.

### Machine Learning Improvements

- **Model Comparison:** Compare Logistic Regression with Random Forest, Decision Trees, and Support Vector Machines.
- **Hyperparameter Tuning:** Experiment with different model parameters to improve performance.
- **Cross-Validation:** Evaluate model performance using multiple data splits.
- **Feature Explainability:** Provide insights into the factors influencing model predictions using suitable explainability methods.
- **Model Monitoring:** Monitor prediction patterns and evaluate model performance over time.

### Application Improvements

- **Historical Trend Analysis:** Visualize changes across previous student assessments.
- **Enhanced Dashboard:** Introduce additional visualizations and statistical summaries.
- **Improved Recommendations:** Expand recommendation categories using reliable informational sources.
- **User Experience:** Improve questionnaire navigation and result presentation.
- **Assessment Comparison:** Allow users to compare previous assessment results.

---

## ⚠️ Limitations and Disclaimer

This project is developed for **educational and research purposes only**.

The system uses machine learning to classify questionnaire responses into predefined categories. Its predictions are not medical diagnoses and should not be interpreted as clinically validated measurements of mental health.

The recommendations are general informational suggestions and do not replace professional medical or psychological advice, diagnosis, or treatment.

The reliability of predictions may depend on several factors, including:

- Dataset quality and size.
- Selection of input features.
- Data preprocessing methods.
- Model training methodology.
- Distribution of the target categories.
- Performance on unseen data.

The system should not be used to judge a student's personality, academic ability, or overall mental well-being.

Students experiencing significant or persistent stress should consider seeking support from qualified healthcare or mental health professionals.

---

## 👨‍💻 About the Project

The **AI Student Stress Prediction & Recommendation System** demonstrates the integration of machine learning and full-stack application development to address a student well-being-related problem.

By combining structured questionnaire data, Logistic Regression classification, recommendation logic, REST APIs, authentication, and database management, the project provides an end-to-end example of applying machine learning within a practical software application.

It demonstrates how a trained machine learning model can be integrated into a complete application workflow, from collecting user information to generating predictions and presenting understandable results.

---

<p align="center">

### 🧠 Understand. Predict. Improve.

<strong>Using Machine Learning to Explore Student Stress Indicators and Support Well-Being Awareness.</strong>

</p>
