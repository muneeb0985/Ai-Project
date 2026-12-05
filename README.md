<div align="center">

# 🧠 AI Student Stress Prediction & Medical Recommendation System

An end-to-end machine learning and full-stack web application designed to assess, predict, and help manage student stress levels. The system analyzes behavioral, academic, and psychological survey responses collected from **1,000+ students**, classifies stress levels using a trained **Logistic Regression model**, and provides personalized medical, psychological, and lifestyle recommendations.

</div>

---

## 🚀 Key Features

- **Student Stress Assessment:** A comprehensive questionnaire that evaluates academic workload, sleeping habits, social interactions, physical activity, and other factors that may influence student stress.

- **Multi-Class Stress Classification:** Uses a trained **Logistic Regression** model to classify students into four different stress categories:
  - 🟢 **Normal**
  - 🟡 **Low Stress**
  - 🟠 **Moderate Stress**
  - 🔴 **High Stress**

- **Personalized Recommendations:** Provides targeted medical, psychological, and lifestyle recommendations based on the predicted stress category.

- **Secure User Authentication:** Implements a signup and login system using **JSON Web Tokens (JWT)** to support secure authentication and user authorization.

- **Interactive Web Dashboard:** Provides a clean and responsive interface for completing stress assessments, viewing prediction results, and tracking previous assessments.

---

## 🛠️ Technology Stack

### Frontend
- **Streamlit:** Provides an interactive, Python-based web interface for student questionnaires, prediction results, data visualizations, and personalized recommendation dashboards.

### Backend & API
- **Python:** Core programming language used for application logic, data processing, and backend development.
- **FastAPI:** A high-performance web framework used to build RESTful API endpoints and handle communication between the frontend and backend.
- **TensorFlow / Keras:** Used for supplementary data preprocessing and feature extraction workflows.
- **JWT (JSON Web Tokens):** Handles secure authentication, session management, and authorization.

### Machine Learning & Data Science
- **Scikit-Learn:** Implements the Logistic Regression classification model, along with data preprocessing and model evaluation.
- **Pandas:** Handles dataset manipulation, data cleaning, and exploratory data analysis.
- **NumPy:** Supports numerical computations and data processing operations.

### Database
- **MongoDB:** Stores user registration and login records, along with assessment history and previous prediction results.

---

## 📊 Dataset Overview

The project uses a dataset containing survey responses from **1,000+ students**, covering several factors that may contribute to academic and personal stress.

### Data Categories

- **Academic Factors:**
  - Daily study hours
  - Assignment workload
  - Examination pressure
  - Perceived academic performance

- **Lifestyle Factors:**
  - Average sleeping hours
  - Physical activity frequency
  - Daily screen time

- **Psychological & Environmental Factors:**
  - Social support
  - Financial concerns
  - Living conditions

These features are processed and used by the machine learning model to predict the student's stress category.

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10 or higher
- Pip
- Virtual Environment
- MongoDB

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/ai-student-stress-prediction.git
cd ai-student-stress-prediction
