
# 🧠 AI Student Stress Prediction & Medical Recommendation System

### Machine Learning-Based Stress Assessment & Recommendation Platform

An end-to-end **machine learning and full-stack web application** designed to assess, predict, and help manage student stress levels. The system analyzes academic, behavioral, lifestyle, and psychological survey responses collected from **1,000+ students** to identify potential stress levels using a trained **Logistic Regression classification model**.

Based on the predicted stress category, the application provides personalized medical, psychological, and lifestyle recommendations to help students better understand and manage their stress.

The platform combines machine learning, REST API development, secure authentication, and database integration to deliver an interactive student stress assessment experience.

---

## 🚀 Key Features

### 📝 Student Stress Assessment
- **Comprehensive Questionnaire:** Collects information about academic workload, sleeping habits, social interactions, physical activity, financial concerns, and other stress-related factors.
- **Multi-Factor Assessment:** Evaluates different academic, behavioral, lifestyle, and psychological indicators.
- **Data Processing:** Processes questionnaire responses and prepares the input features for machine learning predictions.

### 🤖 Machine Learning-Based Prediction
- **Logistic Regression Classification:** Uses a trained Scikit-Learn Logistic Regression model to predict student stress levels.
- **Multi-Class Classification:** Classifies students into four different stress categories:
  - 🟢 **Normal**
  - 🟡 **Low Stress**
  - 🟠 **Moderate Stress**
  - 🔴 **High Stress**
- **Prediction Results:** Displays the predicted stress category based on the student's submitted questionnaire.
- **Model Evaluation:** Uses machine learning preprocessing and evaluation techniques to assess classification performance.

### 💡 Personalized Recommendations
- **Medical Recommendations:** Provides general health-related guidance based on the predicted stress category.
- **Psychological Recommendations:** Suggests relevant stress-management and mental well-being practices.
- **Lifestyle Recommendations:** Provides guidance related to sleep, physical activity, daily routines, and healthy habits.
- **Category-Based Suggestions:** Adapts recommendations according to the predicted stress level.

### 🔐 Authentication & User Management
- **User Registration:** Allows students to create personal accounts.
- **Secure Login:** Implements authentication using JSON Web Tokens (JWT).
- **Authorization:** Protects authenticated application functionality.
- **Assessment History:** Stores previous assessment records and prediction results for individual users.

### 📊 Interactive Web Dashboard
- **Streamlit Interface:** Provides an interactive and user-friendly web application.
- **Prediction Dashboard:** Displays stress prediction results and corresponding recommendations.
- **Assessment History:** Allows users to review their previous stress assessments.
- **Data Visualization:** Presents relevant assessment information through visual elements.

---

## 🛠️ Technology Stack

The application combines frontend development, backend API services, machine learning, data processing, and database technologies.

### Frontend

<p align="left">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
</p>

| Technology | Purpose |
|---|---|
| **Streamlit** | Builds the interactive web interface for questionnaires, prediction results, visualizations, and recommendation dashboards. |

### Backend & API

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

| Technology | Purpose |
|---|---|
| **Python** | Core programming language for application logic, data processing, and backend development. |
| **FastAPI** | Builds RESTful API endpoints and handles communication between the frontend and backend. |
| **JWT** | Handles authentication, session management, and authorization. |

### Machine Learning & Data Science

<p align="left">
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" />
</p>

| Technology | Purpose |
|---|---|
| **Scikit-Learn** | Implements the Logistic Regression classification model, data preprocessing, and model evaluation. |
| **Pandas** | Handles dataset manipulation, data cleaning, and exploratory data analysis. |
| **NumPy** | Supports numerical computations and data processing operations. |
| **TensorFlow / Keras** | Supports supplementary data preprocessing and feature extraction workflows. |

### Database

<p align="left">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
</p>

| Technology | Purpose |
|---|---|
| **MongoDB** | Stores user registration records, authentication-related information, assessment history, and previous prediction results. |

---

## 📊 Dataset Overview

The project uses a dataset containing survey responses from **1,000+ students**, covering multiple factors that may contribute to academic and personal stress.

The dataset includes different categories of features to help the machine learning model identify patterns associated with student stress levels.

### Data Categories

#### 📚 Academic Factors
- Daily study hours
- Assignment workload
- Examination pressure
- Perceived academic performance

#### 🌱 Lifestyle Factors
- Average sleeping hours
- Physical activity frequency
- Daily screen time

#### 🧠 Psychological & Environmental Factors
- Social support
- Financial concerns
- Living conditions

### Dataset Processing

The collected dataset is processed before being used for machine learning prediction.

The general workflow includes:

1. Loading and inspecting the dataset.
2. Identifying missing or inconsistent values.
3. Cleaning and preparing the dataset.
4. Processing relevant input features.
5. Preparing data for model training and evaluation.
6. Training the Logistic Regression classification model.
7. Using the trained model to predict student stress categories.

---

## ⚙️ System Workflow

The application follows a structured workflow that connects student questionnaire responses with machine learning predictions and personalized recommendations.

1. **User Registration & Login:** Students create an account and authenticate using JWT.
2. **Stress Assessment:** Authenticated students complete the stress assessment questionnaire.
3. **Data Processing:** The submitted responses are processed and prepared as model input.
4. **Stress Prediction:** The trained Logistic Regression model predicts the student's stress category.
5. **Recommendation Generation:** The system selects relevant recommendations based on the predicted category.
6. **Result Presentation:** Prediction results and recommendations are displayed through the Streamlit dashboard.
7. **Assessment Storage:** Assessment records and prediction results are stored in MongoDB for future reference.

---

## 🏗️ Application Architecture

The application is organized into different layers to separate user interaction, backend processing, machine learning prediction, and data storage.

```text
             ┌──────────────────────────┐
             │       Student/User       │
             └────────────┬─────────────┘
                          │
                          ▼
             ┌──────────────────────────┐
             │     Streamlit Frontend   │
             │                          │
             │  Questionnaire           │
             │  Dashboard               │
             │  Prediction Results      │
             │  Recommendations         │
             └────────────┬─────────────┘
                          │
                          ▼
             ┌──────────────────────────┐
             │       FastAPI Backend    │
             │                          │
             │  REST API Endpoints      │
             │  Authentication (JWT)    │
             │  Application Logic       │
             └────────────┬─────────────┘
                          │
                ┌─────────┴─────────┐
                │                   │
                ▼                   ▼
    ┌─────────────────────┐  ┌─────────────────────┐
    │  Machine Learning   │  │      MongoDB        │
    │                     │  │                     │
    │  Data Processing    │  │  User Records       │
    │  Logistic Regression│  │  Assessment History │
    │  Stress Prediction  │  │  Prediction Results │
    └─────────────────────┘  └─────────────────────┘
```

---

## 📂 Installation & Setup

Follow these steps to set up and run the project locally.

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or higher
- Pip (Python Package Manager)
- Virtual Environment
- MongoDB
- Git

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

### 3. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

If your project contains a `requirements.txt` file, install the required packages:

```bash
pip install -r requirements.txt
```

Alternatively, install the main dependencies individually:

```bash
pip install streamlit fastapi uvicorn scikit-learn pandas numpy tensorflow pymongo python-jose passlib
```

### 5. Configure MongoDB

Make sure your MongoDB service is running and configure the database connection according to your project configuration.

### 6. Run the FastAPI Backend

Start the FastAPI application using Uvicorn.

```bash
uvicorn main:app --reload
```

> Replace `main:app` with your actual FastAPI application module and instance if they have different names.

Once the backend is running, access the interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

### 7. Run the Streamlit Frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run app.py
```

> Replace `app.py` with your actual Streamlit entry-point filename if it is different.

The application will be available at:

```text
http://localhost:8501
```

---

## 🎯 Project Objectives

The primary objective of this project is to develop a machine learning-based system that helps students assess their stress levels through academic, behavioral, lifestyle, and psychological indicators.

The project focuses on applying machine learning classification techniques to real-world student survey data and transforming prediction results into meaningful recommendations.

It also demonstrates the practical integration of machine learning models with a full-stack application, including REST API development, user authentication, database management, and interactive data visualization.

---

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- Developing machine learning classification models using Scikit-Learn.
- Understanding and implementing Logistic Regression for multi-class classification.
- Performing data cleaning and preprocessing using Pandas and NumPy.
- Working with student survey datasets and multiple input features.
- Building RESTful APIs using FastAPI.
- Developing interactive dashboards using Streamlit.
- Implementing JWT-based authentication and authorization.
- Integrating MongoDB with a Python application.
- Connecting machine learning predictions with a full-stack web application.
- Generating category-based recommendations from model predictions.

---

## 🔮 Future Enhancements

Potential improvements that can extend the functionality of the system include:

- **Advanced Machine Learning Models:** Experimenting with additional classification algorithms to compare predictive performance.
- **Improved Model Evaluation:** Adding more detailed evaluation metrics and confusion matrix visualizations.
- **Historical Trend Analysis:** Providing visual comparisons of previous assessment results.
- **Enhanced Dashboard:** Introducing additional charts and insights into student stress-related factors.
- **Recommendation Improvements:** Expanding the recommendation system with more contextual and evidence-based guidance.
- **Model Monitoring:** Tracking model performance and identifying changes in prediction patterns.

---

## ⚠️ Disclaimer

This project is developed for **educational and research purposes**. Its predictions are based on survey responses and machine learning classification and should not be considered a medical diagnosis.

The recommendations are intended for general informational purposes and do not replace professional medical or psychological advice. Students experiencing significant or persistent stress should seek guidance from qualified healthcare professionals.

---

## 👨‍💻 Author

**Developed as a machine learning and full-stack development project** to explore the practical application of machine learning, data science, backend API development, authentication, and database integration in student well-being assessment.

