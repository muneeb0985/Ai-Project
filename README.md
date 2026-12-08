# 🧠 AI Student Stress Prediction & Recommendation System

::: {align="center"}
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**A machine learning-powered platform for student stress assessment and
general well-being recommendations.**

The system analyzes questionnaire responses related to academic
workload, lifestyle, behavior, and psychological factors. A Logistic
Regression classification model, trained using a dataset of **1,000+
student records**, predicts a stress category and presents relevant
informational recommendations through an interactive application.
:::

------------------------------------------------------------------------

## Table of Contents

-   [Overview](#overview)
-   [Problem Statement](#problem-statement)
-   [Project Objectives](#project-objectives)
-   [Key Features](#key-features)
-   [Dataset](#dataset)
-   [Technology Stack](#technology-stack)
-   [How It Works](#how-it-works)
-   [Application Architecture](#application-architecture)
-   [Machine Learning Approach](#machine-learning-approach)
-   [Project Structure](#project-structure)
-   [Installation and Setup](#installation-and-setup)
-   [Running the Application](#running-the-application)
-   [Learning Outcomes](#learning-outcomes)
-   [Future Improvements](#future-improvements)
-   [Disclaimer](#disclaimer)

------------------------------------------------------------------------

## Overview

The **AI Student Stress Prediction & Recommendation System** is an
end-to-end machine learning application designed to help students
understand their reported stress indicators through a structured
questionnaire.

Students provide information about factors such as:

-   Academic workload and examination pressure
-   Sleeping habits and daily routines
-   Physical activity and screen time
-   Social support and living conditions
-   Financial concerns and other relevant factors

The submitted responses are processed and passed to a trained **Logistic
Regression** model. The model predicts one of four configured stress
categories:

  Category             Meaning
  -------------------- ------------------------------------------------------
  🟢 Normal            Responses are classified within the normal category.
  🟡 Low Stress        Responses indicate a relatively low stress category.
  🟠 Moderate Stress   Responses indicate a moderate stress category.
  🔴 High Stress       Responses indicate a higher stress category.

After prediction, the application displays general health, psychological
well-being, and lifestyle recommendations associated with the predicted
category.

The project combines machine learning with application development by
integrating a Streamlit interface, FastAPI backend, JWT-based
authentication, and MongoDB storage.

## Problem Statement

Students may experience stress due to a combination of academic,
personal, social, and lifestyle factors. However, these factors can be
difficult to assess together without a structured process.

This project provides a questionnaire-based platform that analyzes
selected student responses, classifies them into a stress category using
a machine learning model, and presents general recommendations that may
help students consider healthier routines and appropriate support.

The system is an educational assessment aid; it is not intended to
diagnose or treat a medical or psychological condition.

## Project Objectives

The main objectives are to:

-   Apply supervised machine learning to student questionnaire data.
-   Build a multi-class classification model using Logistic Regression.
-   Process academic, lifestyle, behavioral, and psychological input
    features.
-   Present model predictions in a clear and understandable format.
-   Provide category-based informational recommendations.
-   Develop a full-stack application around a trained machine learning
    model.
-   Implement user authentication and individual assessment history.
-   Integrate the frontend, backend API, model, and database into one
    workflow.

## Key Features

### 1. Student Stress Assessment

-   **Structured questionnaire:** Collects responses about academic,
    lifestyle, behavioral, and psychological factors.
-   **Multi-factor input:** Considers several aspects of student life
    rather than relying on a single indicator.
-   **Input processing:** Prepares questionnaire responses in the format
    expected by the trained model.

### 2. Machine Learning Prediction

-   **Logistic Regression:** Uses a Scikit-learn classification model to
    predict a stress category.
-   **Multi-class classification:** Supports four configured output
    categories.
-   **Prediction display:** Presents the predicted category to the
    student.
-   **Model evaluation:** Supports evaluation of the trained model using
    appropriate classification metrics.

### 3. Recommendation System

-   **Category-based recommendations:** Selects suggestions according to
    the predicted stress category.
-   **Lifestyle guidance:** Provides general suggestions related to
    sleep, activity, and daily routines.
-   **Well-being guidance:** Presents general stress-management and
    psychological well-being suggestions.
-   **Health information:** Displays general informational guidance, not
    medical prescriptions or diagnoses.

### 4. Authentication and User Management

-   **User registration:** Allows students to create an account.
-   **Secure login:** Uses JSON Web Tokens (JWT) for authentication.
-   **Protected functionality:** Restricts authenticated features to
    authorized users.
-   **Assessment history:** Stores assessment records and prediction
    results for later review.

### 5. Interactive Dashboard

-   **Streamlit interface:** Provides the user-facing application.
-   **Prediction results:** Displays the predicted category and related
    recommendations.
-   **Assessment history:** Allows users to review previous assessments.
-   **Visual presentation:** Uses dashboard elements to make assessment
    information easier to understand.

------------------------------------------------------------------------

## Dataset

The project uses a dataset containing **1,000+ student records**. It
includes questionnaire-related features that represent different factors
potentially associated with student stress.

### Dataset Feature Categories

#### Academic Factors

-   Daily study hours
-   Assignment workload
-   Examination pressure
-   Perceived academic performance

#### Lifestyle Factors

-   Average sleeping hours
-   Physical activity frequency
-   Daily screen time

#### Psychological and Environmental Factors

-   Social support
-   Financial concerns
-   Living conditions

### Data Preparation Workflow

The dataset is prepared before model training. The general workflow
includes:

1.  Load and inspect the dataset.
2.  Identify missing, inconsistent, or invalid values.
3.  Clean and prepare the input features.
4.  Separate the input features from the target labels.
5.  Split the data into training and testing sets.
6.  Train the Logistic Regression classifier.
7.  Evaluate the model using suitable classification metrics.
8.  Save and integrate the trained model into the application.

> **Dataset note:** The feature names and preparation steps above
> describe the project at a high level. Update them if your final
> dataset uses different columns or preprocessing steps.

## Technology Stack

  -----------------------------------------------------------------------
  Area                    Technology              Purpose
  ----------------------- ----------------------- -----------------------
  Programming Language    Python                  Main language for
                                                  machine learning and
                                                  application
                                                  development.

  Frontend                Streamlit               Builds the
                                                  questionnaire,
                                                  dashboard, and
                                                  prediction interface.

  Backend                 FastAPI                 Provides REST API
                                                  endpoints and
                                                  application services.

  Machine Learning        Scikit-learn            Implements Logistic
                                                  Regression and model
                                                  evaluation.

  Data Processing         Pandas                  Supports data loading,
                                                  cleaning, and
                                                  manipulation.

  Numerical Computing     NumPy                   Supports numerical
                                                  operations and data
                                                  processing.

  Database                MongoDB                 Stores user information
                                                  and assessment history.

  Authentication          JWT                     Supports token-based
                                                  authentication and
                                                  authorization.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## How It Works

The application follows an end-to-end process from user authentication
to prediction and result storage.

``` text
                 Student
                    |
                    v
           Register / Log In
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

1.  **Registration and login:** A student creates an account or logs in.
    The application uses JWT-based authentication for protected
    operations.
2.  **Questionnaire completion:** The student submits responses about
    relevant academic, lifestyle, and personal factors.
3.  **Backend processing:** FastAPI receives the submitted data and
    prepares it for prediction.
4.  **Model prediction:** The trained Logistic Regression model predicts
    one of the configured stress categories.
5.  **Recommendation selection:** The application selects general
    recommendations associated with the predicted category.
6.  **Result display:** Streamlit presents the prediction and
    recommendations to the student.
7.  **Record storage:** The application stores the assessment and
    prediction result in MongoDB for future reference.

## Application Architecture

The system separates the user interface, backend services, machine
learning functionality, and database operations.

``` text
                   ┌──────────────────────┐
                   │      Student/User    │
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
       ┌────────────────────┐    ┌────────────────────┐
       │ Machine Learning   │    │      MongoDB       │
       │                    │    │                    │
       │ Input Processing   │    │ User Records       │
       │ Logistic Regression│    │ Assessment History │
       │ Stress Prediction  │    │ Prediction Records │
       └────────────────────┘    └────────────────────┘
```

### Component Responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Streamlit                           Collects user responses and
                                      displays predictions and
                                      recommendations.

  FastAPI                             Handles API requests and
                                      coordinates backend operations.

  JWT                                 Supports authentication and
                                      authorization.

  Machine Learning Model              Classifies questionnaire responses
                                      into a stress category.

  Recommendation Logic                Selects recommendations based on
                                      the predicted category.

  MongoDB                             Stores user records and assessment
                                      history.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Machine Learning Approach

The project uses **Logistic Regression**, a supervised machine learning
algorithm, for multi-class classification.

### Prediction Classes

The model is configured to predict one of four classes:

-   Normal
-   Low Stress
-   Moderate Stress
-   High Stress

### Model Development Workflow

1.  Load the student dataset.
2.  Identify input features and target labels.
3.  Clean and preprocess the data.
4.  Divide the dataset into training and testing sets.
5.  Train the Logistic Regression classifier.
6.  Generate predictions on the test data.
7.  Evaluate classification performance.
8.  Integrate the trained model into the backend application.

### Model Evaluation

Model performance should be assessed using more than accuracy alone.
Suitable classification metrics include:

-   **Accuracy:** Overall proportion of correct predictions.
-   **Precision:** How many predictions for a class were correct.
-   **Recall:** How many actual records in a class were identified
    correctly.
-   **F1-score:** A combined measure of precision and recall.
-   **Confusion matrix:** Shows correct and incorrect predictions for
    each class.

> Add your actual test-set results here when available. Avoid reporting
> performance values unless they have been measured on a held-out test
> set.

------------------------------------------------------------------------

## Project Structure

The exact file and folder names may differ depending on your
implementation. A possible structure is shown below:

``` text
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

This is an illustrative structure, not a claim about the repository's
current files. Adjust it to match the actual project before publishing.

------------------------------------------------------------------------

## Installation and Setup

Follow the steps below to run the project locally.

### Prerequisites

Make sure you have the following installed:

-   Python 3.10 or higher
-   pip
-   Git
-   MongoDB
-   A virtual environment tool (included with standard Python
    installations)

### 1. Clone the Repository

``` bash
git clone <repository-url>
```

### 2. Open the Project Directory

``` bash
cd <project-folder>
```

### 3. Create a Virtual Environment

``` bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows**

``` bash
venv\Scripts\activate
```

**Linux / macOS**

``` bash
source venv/bin/activate
```

### 5. Install Dependencies

If the repository includes a `requirements.txt` file:

``` bash
pip install -r requirements.txt
```

Otherwise, install the packages required by your implementation:

``` bash
pip install streamlit fastapi uvicorn scikit-learn pandas numpy pymongo python-jose passlib
```

> Install only the packages your project actually uses. Authentication
> libraries and their required extras may vary depending on your
> implementation.

### 6. Configure MongoDB

Make sure MongoDB is running and configure the database connection using
the settings expected by your application.

Do not commit database credentials, secret keys, or other sensitive
configuration values to a public repository.

### 7. Start the FastAPI Backend

Run the command from the directory containing your FastAPI application:

``` bash
uvicorn main:app --reload
```

If your application module or FastAPI instance has a different name,
replace `main:app` accordingly.

The API documentation is normally available at:

``` text
http://127.0.0.1:8000/docs
```

### 8. Start the Streamlit Frontend

Open a second terminal, activate the virtual environment, and run:

``` bash
streamlit run app.py
```

Replace `app.py` with your actual Streamlit entry-point filename if
necessary.

The Streamlit application is normally available at:

``` text
http://localhost:8501
```

------------------------------------------------------------------------

## Learning Outcomes

This project provided practical experience across machine learning and
full-stack application development.

### Machine Learning and Data Science

-   Building a supervised classification model using Scikit-learn.
-   Applying Logistic Regression to a multi-class classification
    problem.
-   Cleaning and preparing data with Pandas and NumPy.
-   Working with structured questionnaire data.
-   Training, testing, and evaluating a machine learning model.
-   Integrating a trained model into an application workflow.

### Backend Development

-   Building REST APIs using FastAPI.
-   Handling requests between frontend and backend components.
-   Implementing JWT-based authentication and authorization.
-   Separating API routes and application responsibilities.

### Database Management

-   Connecting a Python application to MongoDB.
-   Managing user records.
-   Storing assessment results and prediction history.

### Full-Stack Integration

-   Building an interactive interface with Streamlit.
-   Connecting frontend components to backend APIs.
-   Integrating machine learning predictions into a web application.
-   Presenting results and recommendations in a user-friendly format.

## Future Improvements

Potential improvements include:

-   **Model comparison:** Evaluate Logistic Regression against models
    such as Random Forest, Support Vector Machines, and Decision Trees.
-   **Hyperparameter tuning:** Search for suitable model parameters
    using a controlled validation process.
-   **Cross-validation:** Estimate model performance more reliably
    across different data splits.
-   **Explainable predictions:** Show which input factors contributed
    most to a prediction, where supported by the model and methodology.
-   **Historical trend analysis:** Visualize changes across a user's
    previous assessments.
-   **Enhanced dashboard:** Add clearer visual summaries and
    comparisons.
-   **Recommendation improvements:** Review and expand recommendations
    using reliable, evidence-based sources.
-   **Model monitoring:** Track prediction patterns and evaluate whether
    model performance changes over time.

------------------------------------------------------------------------

## Disclaimer

This project is developed for **educational and research purposes
only**.

The system generates predictions from questionnaire responses using a
machine learning classification model. These predictions are not medical
diagnoses and should not be treated as clinically validated assessments
of mental or physical health.

The recommendations are general informational suggestions. They do not
replace professional medical or psychological advice, diagnosis, or
treatment.

Anyone experiencing significant or persistent stress should consider
seeking support from a qualified healthcare or mental health
professional.

------------------------------------------------------------------------

## About

The **AI Student Stress Prediction & Recommendation System** brings
together machine learning, data processing, backend API development,
authentication, database integration, and interactive dashboard
development.

It demonstrates an end-to-end application workflow in which structured
student responses are processed by a trained classification model,
converted into understandable prediction results, and paired with
relevant informational recommendations.

::: {align="center"}
**Built with Python, Machine Learning, FastAPI, Streamlit, and
MongoDB.**

*Exploring how machine learning can support student well-being through
data-driven insights.*
:::
