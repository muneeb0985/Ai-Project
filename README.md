# 🧠 AI Student Stress Prediction & Recommendation System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
</p>

<p align="center">
  <strong>An end-to-end machine learning application for student stress classification and personalized well-being recommendations.</strong>
</p>

---

## 📌 Overview

The **AI Student Stress Prediction & Recommendation System** is a machine learning-based application designed to analyze different factors associated with student stress and provide meaningful insights through an interactive assessment platform.

The system collects student information through a structured questionnaire covering academic workload, sleeping habits, physical activity, screen time, social support, financial concerns, and other lifestyle factors.

Using a **Logistic Regression classification model** trained on a dataset containing **1,000+ student records**, the application classifies questionnaire responses into four predefined stress categories:

- Normal
- Low Stress
- Moderate Stress
- High Stress

Based on the predicted category, the system provides general lifestyle and well-being recommendations to help students understand potential stress indicators and develop healthier daily habits.

The application combines machine learning, backend API development, authentication, database management, and interactive visualization into one integrated platform.

### Key Highlights

- Machine learning-based multi-class stress classification.
- Structured student assessment questionnaire.
- Category-based well-being recommendations.
- REST API development using FastAPI.
- JWT-based authentication.
- MongoDB integration for assessment records.
- Interactive dashboard using Streamlit.

---

## 📑 Table of Contents

- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Dataset and Input Features](#-dataset-and-input-features)
- [Technology Stack](#️-technology-stack)
- [System Workflow](#-system-workflow)
- [Application Architecture](#️-application-architecture)
- [Machine Learning Approach](#-machine-learning-approach)
- [Recommendation System](#-recommendation-system)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#-running-the-application)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Limitations and Disclaimer](#️-limitations-and-disclaimer)
- [About the Project](#-about-the-project)

---

## 🎯 Problem Statement

Students experience different forms of stress due to academic pressure, examination preparation, financial difficulties, lifestyle habits, personal challenges, and social conditions.

Identifying these factors and understanding their relationship with student stress can be difficult without a structured assessment process.

This project addresses this problem by developing a machine learning-based platform that analyzes student questionnaire responses and classifies them into predefined stress categories.

The system aims to:

1. Collect information about academic, lifestyle, and psychological factors.
2. Process questionnaire responses using data preprocessing techniques.
3. Apply a trained machine learning model to classify stress categories.
4. Display understandable prediction results.
5. Provide general recommendations based on the predicted category.
6. Maintain assessment history for future reference.

The main objective is to demonstrate how machine learning can be integrated into a practical application to support student well-being.

---

## 🎯 Project Objectives

The primary objectives of this project include:

- Develop a supervised machine learning model for student stress classification.
- Implement a multi-class classification approach using Logistic Regression.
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

- **Structured Questionnaire:** Collects information about academic pressure, lifestyle, and personal circumstances.
- **Multiple Input Factors:** Considers different aspects of student life.
- **Input Processing:** Prepares questionnaire responses in the format required by the trained machine learning model.

### 2. Machine Learning-Based Prediction

- **Logistic Regression:** Uses a supervised classification algorithm implemented with Scikit-learn.
- **Multi-Class Classification:** Predicts one of four predefined stress categories.
- **Prediction Results:** Displays the predicted category in an understandable format.
- **Model Evaluation:** Supports evaluation through classification metrics.

### 3. Recommendation System

- **Category-Based Suggestions:** Provides recommendations according to the predicted stress category.
- **Lifestyle Guidance:** Includes general suggestions related to sleeping habits, physical activity, and daily routines.
- **Well-Being Support:** Provides informational suggestions related to stress management.
- **Actionable Information:** Helps students understand possible areas where lifestyle improvements may be useful.

### 4. Authentication and User Management

- User registration and account creation.
- Secure login using JWT authentication.
- Token-based authorization for protected functionality.
- Assessment history associated with user records.

### 5. Interactive Dashboard

- User-friendly Streamlit interface.
- Questionnaire-based assessment.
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

1. **Data Loading:** Load the student dataset for analysis.
2. **Data Inspection:** Examine the dataset and understand its structure.
3. **Data Cleaning:** Identify missing, inconsistent, and invalid values.
4. **Feature Preparation:** Prepare input features for machine learning.
5. **Target Separation:** Separate input variables from the target stress categories.
6. **Train-Test Split:** Divide the dataset into training and testing sets.
7. **Model Training:** Train the Logistic Regression classifier.
8. **Model Evaluation:** Evaluate the model using classification metrics.
9. **Model Saving:** Save the trained model for application integration.

> **Dataset Note:** The feature categories described above represent the project's conceptual input groups. Actual dataset columns and preprocessing operations should be documented according to the implemented dataset.

---

## 🛠️ Technology Stack

The project uses Python-based technologies to develop the machine learning model, backend services, frontend interface, and database integration.

| Category | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Main development language |
| Frontend | Streamlit | Interactive questionnaire and dashboard |
| Backend | FastAPI | REST API development |
| Machine Learning | Scikit-learn | Logistic Regression and model evaluation |
| Data Processing | Pandas | Dataset loading and manipulation |
| Numerical Computing | NumPy | Numerical operations |
| Database | MongoDB | User records and assessment history |
| Authentication | JWT | Authentication and authorization |

---

## ⚙️ System Workflow

The application follows a structured workflow, beginning with user authentication and ending with prediction results and assessment storage.

### End-to-End Workflow

```text
                    STUDENT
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
                Input Processing
                       |
                       v
             Logistic Regression Model
                       |
                       v
              Stress Classification
                       |
                       v
             Recommendation Selection
                       |
                       v
               Display Results
                       |
                       v
              Save Assessment Record
                       |
                       v
                    MongoDB
```

### Workflow Explanation

**Step 1: User Authentication**

The student creates an account or logs in using the authentication system. JWT tokens are used to support access to protected functionality.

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

## 🏗️ Application Architecture

The application follows a modular architecture that separates frontend functionality, backend services, machine learning operations, authentication, and database management.

### Architecture Diagram

```text
                   ┌───────────────────────┐
                   │                       │
                   │     Student/User      │
                   │                       │
                   └───────────┬───────────┘
                               |
                               v
                   ┌───────────────────────┐
                   │                       │
                   │  Streamlit Frontend   │
                   │                       │
                   │  - Questionnaire     │
                   │  - Dashboard         │
                   │  - Prediction Results│
                   │  - Recommendations   │
                   │                       │
                   └───────────┬───────────┘
                               |
                               v
                   ┌───────────────────────┐
                   │                       │
                   │    FastAPI Backend    │
                   │                       │
                   │  - REST APIs          │
                   │  - Authentication    │
                   │  - Request Handling  │
                   │  - Application Logic │
                   │                       │
                   └───────────┬───────────┘
                               |
                  ┌────────────┴────────────┐
                  |                         |
                  v                         v
        ┌─────────────────────┐   ┌─────────────────────┐
        │                     │   │                     │
        │  Machine Learning   │   │      MongoDB        │
        │                     │   │                     │
        │  - Preprocessing    │   │  - User Records     │
        │  - Logistic Reg.    │   │  - Assessments      │
        │  - Classification   │   │  - Prediction Data  │
        │                     │   │                     │
        └─────────────────────┘   └─────────────────────┘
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

## 🤖 Machine Learning Approach

The project uses **Logistic Regression**, a supervised machine learning algorithm, to classify student questionnaire responses into four predefined categories.

### Why Logistic Regression?

Logistic Regression is a classification algorithm that estimates the probability of an input belonging to a particular class.

It is suitable for demonstrating multi-class classification problems where the objective is to assign input records to predefined categories.

In this project, the algorithm analyzes questionnaire-related features and predicts the corresponding stress category.

### Prediction Categories

| Class | Category | Description |
|---|---|---|
| 1 | Normal | Responses classified within the normal category. |
| 2 | Low Stress | Responses classified within the low-stress category. |
| 3 | Moderate Stress | Responses classified within the moderate-stress category. |
| 4 | High Stress | Responses classified within the high-stress category. |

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
              Target Separation
                    |
                    v
               Train-Test Split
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
              Model Saving
                    |
                    v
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

> **Important:** Actual accuracy, precision, recall, and F1-score values should be added after evaluating the model on a held-out test dataset. No performance values are assumed in this README.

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

### Folder Description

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

**Security Reminder:**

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

FastAPI automatically provides interactive API documentation through Swagger UI.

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
- **Feature Importance and Explainability:** Provide insights into the factors influencing model predictions using suitable explainability methods.
- **Model Monitoring:** Monitor prediction patterns and evaluate model performance over time.

### Application Improvements

- **Historical Trend Analysis:** Visualize changes across previous student assessments.
- **Enhanced Dashboard:** Introduce additional visualizations and statistical summaries.
- **Improved Recommendations:** Expand recommendation categories using reliable informational sources.
- **User Experience:** Improve questionnaire navigation and result presentation.
- **Assessment Comparison:** Allow users to compare their previous assessment results.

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

<p align="center">
  <strong>Built with Python, Machine Learning, FastAPI, Streamlit, and MongoDB.</strong>
  <br><br>
  <em>Using machine learning to explore student stress indicators and support better well-being awareness.</em>
</p>
