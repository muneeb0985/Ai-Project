
# 🧠 AI Student Stress Prediction & Medical Recommendation System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

![Machine Learning](https://img.shields.io/badge/AI-Machine%20Learning-purple?style=for-the-badge)
![Authentication](https://img.shields.io/badge/Auth-JWT-black?style=for-the-badge)
![Project](https://img.shields.io/badge/Type-Full--Stack%20ML%20Application-success?style=for-the-badge)

**Machine Learning-Based Student Stress Assessment & Recommendation Platform**

An end-to-end machine learning and full-stack web application designed to assess student stress levels using academic, behavioral, lifestyle, and psychological survey responses. The system uses a Logistic Regression classification model trained on data from **1,000+ students** to predict stress categories and provide relevant health, psychological, and lifestyle recommendations.

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Project Objectives](#project-objectives)
- [Dataset](#dataset)
- [Technology Stack](#technology-stack)
- [System Workflow](#system-workflow)
- [Application Architecture](#application-architecture)
- [Machine Learning Approach](#machine-learning-approach)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [Learning Outcomes](#learning-outcomes)
- [Future Enhancements](#future-enhancements)
- [Disclaimer](#disclaimer)

---

## Overview

The **AI Student Stress Prediction & Medical Recommendation System** is a machine learning-based platform that helps students assess their stress levels through a structured questionnaire.

The application analyzes different factors that may contribute to student stress, including academic workload, sleeping habits, social interactions, physical activity, financial concerns, and psychological indicators.

A trained **Logistic Regression classification model** processes the submitted responses and predicts one of four stress categories:

- 🟢 Normal
- 🟡 Low Stress
- 🟠 Moderate Stress
- 🔴 High Stress

Based on the predicted category, the system provides relevant recommendations related to general health, psychological well-being, and lifestyle management.

Beyond machine learning, the project integrates a complete application workflow using Streamlit, FastAPI, JWT authentication, and MongoDB.

The project demonstrates how machine learning models can be integrated into a full-stack application to transform survey data into understandable predictions and actionable informational recommendations.

## Key Features

### 1. Student Stress Assessment

- **Comprehensive Questionnaire:** Collects information about academic workload, sleeping habits, social interactions, physical activity, financial concerns, and other stress-related factors.
- **Multi-Factor Assessment:** Evaluates academic, behavioral, lifestyle, and psychological indicators.
- **Structured Input Processing:** Processes questionnaire responses and prepares features for machine learning predictions.

### 2. Machine Learning-Based Prediction

- **Logistic Regression:** Uses a trained Scikit-Learn classification model to predict student stress categories.
- **Multi-Class Classification:** Classifies students into four different stress categories.
- **Prediction Results:** Displays the predicted stress category based on submitted questionnaire responses.
- **Model Evaluation:** Uses machine learning preprocessing and evaluation techniques to assess classification performance.

### 3. Personalized Recommendations

- **Medical Recommendations:** Provides general health-related guidance based on the predicted stress category.
- **Psychological Recommendations:** Suggests relevant stress-management and mental well-being practices.
- **Lifestyle Recommendations:** Provides guidance related to sleep, physical activity, daily routines, and healthy habits.
- **Category-Based Suggestions:** Selects relevant recommendations according to the predicted stress category.

### 4. Authentication and User Management

- **User Registration:** Allows students to create personal accounts.
- **Secure Login:** Implements authentication using JSON Web Tokens (JWT).
- **Authorization:** Protects authenticated application functionality.
- **Assessment History:** Stores previous assessment records and prediction results for individual users.

### 5. Interactive Web Dashboard

- **Streamlit Interface:** Provides an interactive and user-friendly web application.
- **Prediction Dashboard:** Displays stress prediction results and corresponding recommendations.
- **Assessment History:** Allows users to review previous stress assessments.
- **Data Visualization:** Presents relevant assessment information through visual elements.

---

## Project Objectives

The primary objective of this project is to develop a machine learning-based system that helps students assess their stress levels using different academic and personal indicators.

The project focuses on:

- Applying supervised machine learning to student survey data.
- Implementing Logistic Regression for multi-class classification.
- Identifying patterns associated with different stress categories.
- Transforming model predictions into understandable recommendations.
- Building a full-stack application around a trained machine learning model.
- Implementing authentication and individual assessment history.
- Integrating frontend, backend, machine learning, and database components.

## Dataset

The project uses a dataset containing responses from **1,000+ students**, covering multiple factors that may contribute to academic and personal stress.

The dataset includes different categories of features to help the machine learning model identify patterns associated with student stress levels.

### Dataset Categories

#### 📚 Academic Factors

- Daily study hours.
- Assignment workload.
- Examination pressure.
- Perceived academic performance.

#### 🌱 Lifestyle Factors

- Average sleeping hours.
- Physical activity frequency.
- Daily screen time.

#### 🧠 Psychological and Environmental Factors

- Social support.
- Financial concerns.
- Living conditions.

### Dataset Processing

The collected dataset is processed before being used for machine learning prediction.

The general workflow includes:

1. Loading and inspecting the dataset.
2. Identifying missing or inconsistent values.
3. Cleaning and preparing the dataset.
4. Processing relevant input features.
5. Preparing training and testing data.
6. Training the Logistic Regression classification model.
7. Evaluating model performance.
8. Using the trained model to predict student stress categories.

---

## Technology Stack

The application combines frontend development, backend API services, machine learning, data processing, and database technologies.

### Frontend

<p align="left">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
</p>

| Technology | Purpose |
|---|---|
| Streamlit | Builds the interactive web interface for questionnaires, prediction results, visualizations, and recommendation dashboards. |

### Backend and API

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

| Technology | Purpose |
|---|---|
| Python | Core programming language for application logic, data processing, and backend development. |
| FastAPI | Builds RESTful API endpoints and handles communication between frontend and backend components. |
| JWT | Handles authentication, session management, and authorization. |

### Machine Learning and Data Science

<p align="left">
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" />
</p>

| Technology | Purpose |
|---|---|
| Scikit-Learn | Implements Logistic Regression, preprocessing, and model evaluation. |
| Pandas | Handles dataset manipulation, data cleaning, and exploratory data analysis. |
| NumPy | Supports numerical computations and data processing operations. |
| TensorFlow / Keras | Supports supplementary data processing and feature extraction workflows, if used in the implementation. |

### Database

<p align="left">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
</p>

| Technology | Purpose |
|---|---|
| MongoDB | Stores user registration records, authentication-related information, assessment history, and previous prediction results. |

---

## System Workflow

The application follows a structured workflow that connects student questionnaire responses with machine learning predictions and personalized recommendations.

### End-to-End Workflow

```text
          Student Registration / Login
                       |
                       v
              Authentication (JWT)
                       |
                       v
              Stress Assessment
                       |
                       v
              Questionnaire Input
                       |
                       v
                Data Processing
                       |
                       v
              Logistic Regression
                       |
                       v
               Stress Prediction
                       |
             +---------+---------+
             |         |         |
             v         v         v
           Normal    Moderate   High
             |         |         |
             +---------+---------+
                       |
                       v
             Recommendation System
                       |
                       v
              Display Results
                       |
                       v
              Save Assessment
                       |
                       v
                 MongoDB
```

### Step-by-Step Process

**1. User Registration and Login**

Students create an account and authenticate using JWT-based authentication.

**2. Stress Assessment**

Authenticated students complete the stress assessment questionnaire by providing information about their academic, lifestyle, and psychological factors.

**3. Data Processing**

The submitted questionnaire responses are processed and converted into the appropriate input features required by the trained machine learning model.

**4. Stress Prediction**

The trained Logistic Regression model analyzes the submitted features and predicts the student's stress category.

**5. Recommendation Generation**

The system selects relevant health, psychological, and lifestyle recommendations according to the predicted category.

**6. Result Presentation**

The prediction results and corresponding recommendations are displayed through the Streamlit dashboard.

**7. Assessment Storage**

The assessment records and prediction results are stored in MongoDB for future reference.

---

## Application Architecture

The application is organized into different layers to separate user interaction, backend processing, machine learning prediction, and data storage.

```text
              ┌──────────────────────────┐
              │       Student/User       │
              └────────────┬─────────────┘
                           |
                           v
              ┌──────────────────────────┐
              │    Streamlit Frontend    │
              │                          │
              │  Questionnaire           │
              │  Dashboard               │
              │  Prediction Results      │
              │  Recommendations         │
              └────────────┬─────────────┘
                           |
                           v
              ┌──────────────────────────┐
              │      FastAPI Backend     │
              │                          │
              │  REST API Endpoints      │
              │  JWT Authentication      │
              │  Application Logic       │
              └────────────┬─────────────┘
                           |
                 ┌─────────┴─────────┐
                 |                   |
                 v                   v
       ┌──────────────────┐  ┌──────────────────┐
       │ Machine Learning │  │     MongoDB      │
       │                  │  │                  │
       │ Data Processing  │  │ User Records     │
       │ Logistic         │  │ Assessment       │
       │ Regression       │  │ History          │
       │ Stress Prediction│  │ Prediction Data  │
       └──────────────────┘  └──────────────────┘
```

### Architecture Responsibilities

| Component | Responsibility |
|---|---|
| Streamlit | Handles user interaction and displays results. |
| FastAPI | Provides backend services and REST API endpoints. |
| JWT | Manages authentication and authorization. |
| Machine Learning Model | Predicts student stress categories. |
| Recommendation System | Selects recommendations based on predicted categories. |
| MongoDB | Stores user information and assessment history. |

---

## Machine Learning Approach

The project uses **Logistic Regression**, a supervised machine learning algorithm, to classify student stress levels.

### Classification Categories

The model predicts one of the following four categories:

| Category | Description |
|---|---|
| Normal | Responses fall within the normal stress category. |
| Low Stress | Responses indicate a relatively low level of stress. |
| Moderate Stress | Responses indicate a moderate level of stress. |
| High Stress | Responses indicate a higher level of stress. |

### Model Workflow

1. Load the student dataset.
2. Prepare input features and target labels.
3. Clean and preprocess the data.
4. Split the dataset into training and testing sets.
5. Train the Logistic Regression model.
6. Generate predictions using the trained model.
7. Evaluate classification performance.
8. Integrate the trained model into the backend application.

The trained model is used by the backend to process new questionnaire submissions and generate predictions.

---

## Installation and Setup

Follow these steps to set up the project locally.

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or higher.
- Pip package manager.
- Virtual environment.
- MongoDB.
- Git.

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

If the project contains a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

Alternatively, install the main dependencies individually:

```bash
pip install streamlit fastapi uvicorn scikit-learn pandas numpy tensorflow pymongo python-jose passlib
```

### 6. Configure MongoDB

Make sure MongoDB is running and configure the database connection according to your project configuration.

### 7. Start the FastAPI Backend

```bash
uvicorn main:app --reload
```

Replace `main:app` with your actual FastAPI application module and instance if they have different names.

Access the interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

### 8. Start the Streamlit Frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run app.py
```

Replace `app.py` with your actual Streamlit entry-point filename if it is different.

The application will be available at:

```text
http://localhost:8501
```

---

## Learning Outcomes

Through this project, I gained practical experience in:

### Machine Learning

- Developing classification models using Scikit-Learn.
- Understanding Logistic Regression for multi-class classification.
- Performing data cleaning and preprocessing using Pandas and NumPy.
- Working with survey datasets and multiple input features.
- Training machine learning models and generating predictions.
- Evaluating classification performance.

### Backend Development

- Building RESTful APIs using FastAPI.
- Connecting frontend applications with backend services.
- Implementing JWT-based authentication and authorization.
- Organizing application logic into separate components.

### Database Management

- Integrating MongoDB with a Python application.
- Storing user registration information.
- Managing assessment records and prediction history.

### Full-Stack Integration

- Developing interactive dashboards using Streamlit.
- Connecting machine learning predictions with a web application.
- Integrating frontend, backend, model, and database components.
- Presenting prediction results and recommendations through an interactive interface.

---

## Future Enhancements

The project can be extended with additional features to improve its functionality and reliability.

- **Advanced Machine Learning Models:** Experiment with Random Forest, Support Vector Machines, Decision Trees, and other classification algorithms.
- **Hyperparameter Optimization:** Experiment with model parameters to improve classification performance.
- **Cross-Validation:** Use cross-validation for more reliable model evaluation.
- **Confusion Matrix:** Analyze correct and incorrect predictions for individual stress categories.
- **Historical Trend Analysis:** Provide visual comparisons of previous assessment results.
- **Enhanced Dashboard:** Introduce additional charts and insights into student stress-related factors.
- **Improved Recommendations:** Expand the recommendation system with more contextual and evidence-based guidance.
- **Model Monitoring:** Track model performance and identify changes in prediction patterns.

---

## Disclaimer

This project is developed for **educational and research purposes**.

Its predictions are based on questionnaire responses and machine learning classification. They should not be considered a medical diagnosis or a clinically validated assessment of psychological health.

The recommendations are intended for general informational purposes and do not replace professional medical or psychological advice.

Students experiencing significant or persistent stress should seek guidance from qualified healthcare professionals.

---

## About the Project

The **AI Student Stress Prediction & Medical Recommendation System** is an end-to-end machine learning and full-stack development project that combines data science, classification algorithms, backend API development, authentication, and database integration.

It demonstrates how machine learning can be integrated into a practical web application to analyze survey responses, generate predictions, and present relevant recommendations through an interactive platform.

---

<div align="center">

**Built with Python, Machine Learning & FastAPI 🧠**

*Combining AI and Software Engineering to Explore Student Well-Being.*

</div>
