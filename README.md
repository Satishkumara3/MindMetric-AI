# Mansik-Santulan-Score
# MindMetric AI — Student Mental Health Score Prediction

**An ML-powered web application that estimates a student's mental health score based on social media usage, lifestyle habits, academic routine, sleep, and perceived stress.**

[![Live Frontend](https://mindmetric-hl18.onrender.com)
[![Backend API](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge)](https://mindmetric-ai-d73g.onrender.com)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/ML-Scikit--learn-F7931E?style=for-the-badge\&logo=scikitlearn\&logoColor=white)](https://scikit-learn.org/)

## 🚀 Live Demo

* **Frontend:** https://mindmetric-ai-1-34s7.onrender.com
* **Backend API:** https://mindmetric-ai-d73g.onrender.com
* **API Documentation:** https://mindmetric-ai-d73g.onrender.com/docs

Open the frontend, enter the required information, and submit the form to receive a predicted mental health score.

## 📌 Overview

MindMetric AI is a machine learning project designed to explore the relationship between students' digital habits, lifestyle patterns, academic routines, and predicted mental health scores.

The application collects relevant user inputs through an interactive web interface and sends them to a FastAPI backend. A trained machine learning model processes the input features and returns a predicted score on a 0–10 scale.

The project demonstrates an end-to-end machine learning workflow, including model integration, API development, frontend-backend communication, and cloud deployment.

> **Disclaimer:** This application is intended for educational and informational purposes only. Its prediction is not a medical diagnosis or a clinically validated mental health assessment.

## ✨ Features

* **Mental Health Score Prediction:** Generates a predicted score using a trained machine learning model.
* **Lifestyle Analysis Inputs:** Considers sleep duration, physical activity, study hours, and perceived stress.
* **Social Media Usage Inputs:** Includes daily screen time, phone unlock frequency, most-used platform, and purpose of use.
* **Student Profile:** Accepts age, gender, country, and academic level.
* **Interactive Web Interface:** Provides a structured form and visual score display.
* **REST API:** Uses FastAPI to handle prediction requests and return structured JSON responses.
* **Input Validation:** Validates input fields and restricts invalid values using Pydantic.
* **Cloud Deployment:** Separates the frontend and backend into independently hosted services.

## 🛠️ Tech Stack

| Category             | Technologies                                          |
| -------------------- | ----------------------------------------------------- |
| Programming Language | Python, JavaScript                                    |
| Machine Learning     | Scikit-learn                                          |
| Data Processing      | Pandas, NumPy                                         |
| Backend              | FastAPI, Pydantic                                     |
| Model Serialization  | Joblib                                                |
| Frontend             | HTML5, CSS3, JavaScript                               |
| API Communication    | REST API, JSON                                        |
| Deployment           | Render                                                |
| Dataset              | Student Social Media and Mental Health Impact dataset |

## 🧠 Machine Learning Workflow

The application follows this workflow:

1. **Data Preparation:** Uses student social media and mental health-related data for model development.
2. **Feature Processing:** Handles demographic, academic, digital usage, lifestyle, and stress-related features.
3. **Model Training:** Uses a trained machine learning model saved as a serialized `.pkl` file.
4. **Model Integration:** Loads the trained model into the FastAPI application using Joblib.
5. **Prediction:** Receives user inputs, prepares the feature data, and generates a predicted score.
6. **Response Generation:** Returns the prediction as a JSON response.
7. **Visualization:** Displays the predicted score through the frontend interface.

## 📊 Input Features

The model accepts the following information:

| Feature             | Description                                   |
| ------------------- | --------------------------------------------- |
| Age                 | Student's age                                 |
| Gender              | Male or Female                                |
| Country             | Country of residence                          |
| Academic Level      | High School, Undergraduate, or Graduate       |
| Most-Used Platform  | Primary social media or messaging platform    |
| Purpose of Use      | Networking, Education, Entertainment, or News |
| Average Daily Usage | Average daily social media usage in hours     |
| Daily Unlocks       | Number of daily phone unlocks                 |
| Study Hours         | Daily study duration                          |
| Physical Activity   | Daily physical activity duration              |
| Sleep Hours         | Sleep duration per night                      |
| Stress Level        | Low, Medium, High, or Very High               |

## 🏗️ System Architecture

```text
          User
           |
           v
  Frontend Web Application
     HTML / CSS / JavaScript
           |
           | HTTP POST /predict
           | JSON Input
           v
       FastAPI Backend
           |
           v
   Input Validation
        Pydantic
           |
           v
  Trained ML Model (.pkl)
           |
           v
   Predicted Score (0–10)
           |
           v
     JSON Response
           |
           v
  Frontend Score Visualization
```

## 🔌 API Endpoint

**Prediction endpoint**

`POST /predict`

Example request:

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 4.5,
  "daily_unlocks": 60,
  "study_hours": 5,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 7,
  "stress_level": "Medium"
}
```

Example response structure:

```json
{
  "predicted_mental_health_score": 6.85
}
```

*The response value above is illustrative, not an actual prediction from the deployed model.*

Explore the interactive API documentation here:

https://mindmetric-ai-d73g.onrender.com/docs

## 💻 Run Locally

### Prerequisites

* Python 3.9 or later
* Git
* A modern web browser

### 1. Clone the repository

```bash
git clone https://github.com/Satishkumara3/Mental-Health-Score.git
cd Mental-Health-Score
```

Replace the repository URL above if your GitHub repository uses a different name.

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On macOS or Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the backend

Make sure `main.py`, `Mental_Health_Model.pkl`, and `requirements.txt` are in the expected project directory.

```bash
uvicorn main:app --reload
```

The backend will be available at:

`http://127.0.0.1:8000`

Open the API documentation:

`http://127.0.0.1:8000/docs`

### 5. Run the frontend

Open `index.html` in your browser, or serve the project directory using a local static web server.

**Note:** If the frontend is configured to call the deployed backend, update its API URL to `http://127.0.0.1:8000` when testing against your local backend.

## 📁 Project Structure

```text
Mental-Health-Score/
│
├── main.py
├── Mental_Health_Model.pkl
├── ML_Project.ipynb
├── ML Project.html
├── Student Social Media And Mental Health Impact.csv
├── index.html
├── style.css
├── script.js
├── requirements.txt
└── README.md
```

## 🌐 Deployment

The project is deployed on Render using separate frontend and backend services.

* **Frontend service:** Hosts the HTML, CSS, and JavaScript application.
* **Backend service:** Hosts the FastAPI application and trained machine learning model.
* **Communication:** The frontend sends user inputs to the backend through HTTP requests and receives the prediction as JSON.

## 🎯 Learning Outcomes

* Applied machine learning concepts to a real-world-style student wellness use case.
* Integrated a serialized machine learning model into a REST API.
* Developed frontend-backend communication using JSON.
* Implemented request validation using Pydantic.
* Deployed a full-stack machine learning application to the cloud.
* Gained practical experience in connecting a trained model with a user-facing application.

## 🔮 Future Improvements

* Add model evaluation metrics such as MAE and R² to document predictive performance.
* Improve explainability by showing which input features influence predictions.
* Add automated testing for API endpoints and input validation.
* Implement more detailed data visualizations and model monitoring.
* Evaluate the model on independent data before making stronger claims about its reliability.

## 👨‍💻 Author

**Satish Kumar**

* GitHub: [@Satishkumara3](https://github.com/Satishkumara3)
* LinkedIn: [satish2356](https://linkedin.com/in/satish2356)

---

⭐ If you find this project interesting, consider starring the repository.

**Note:** MindMetric AI is an educational machine learning project, not a substitute for professional mental health support.
