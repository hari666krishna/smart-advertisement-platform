# 🚀 Smart Advertisement Platform

### AI-Powered Advertisement Recommendation System

A machine learning-based web application that helps businesses identify the most suitable advertising platform based on their product, target audience, geographical location, brand awareness, product price, and advertising budget.

The platform uses a trained **Random Forest Classification Model** to generate advertising platform recommendations through an interactive web interface.

---

## 📌 Project Overview

Choosing the right advertising platform is important for businesses to reach their target audience and utilize their marketing budgets effectively.

Smart Advertisement Platform aims to simplify this decision-making process using Machine Learning.

Users provide business and audience-related information, and the system processes these inputs to recommend a suitable advertising platform.

## ✨ Key Features

- 🤖 **AI-Powered Recommendations** – Uses a trained Random Forest model to predict suitable advertising platforms.
- 🎯 **Audience-Based Prediction** – Considers target age groups and geographical locations.
- 📊 **Budget Analysis** – Uses advertising budget and product price categories.
- 🏷️ **Product-Based Recommendations** – Considers product categories and brand awareness.
- 🌐 **Interactive Web Interface** – Provides a simple interface for entering business information.
- ⚡ **Real-Time Prediction** – Connects the frontend to a Flask backend through a REST API.
- 📦 **Pre-Trained ML Model** – Uses saved model and encoder files for predictions.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | HTML, CSS, JavaScript |
| Backend | Flask |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib |
| API Communication | REST API, JSON |
| Version Control | Git, GitHub |

## 🏗️ Project Structure

```text
smart-advertisement-platform/
│
├── assets/
│   └── readme_assets/
│
├── backend/
│   └── app.py
│
├── frontend/
│   ├── index.html
│   └── js/
│       └── script.js
│
├── model/
│   ├── feature_encoders.pkl
│   ├── random_forest_model.pkl
│   └── target_encoder.pkl
│
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/hari666krishna/smart-advertisement-platform.git
```

### 2. Navigate to the Project Directory

```bash
cd smart-advertisement-platform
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

```bash
pip install -r requirements.txt
pip install flask-cors
```

### 6. Start the Backend Server

Run this command from the project's root directory:

```bash
python backend/app.py
```

The Flask backend will start at:

```text
http://127.0.0.1:5000
```

### 7. Launch the Frontend

Open `frontend/index.html` using VS Code Live Server or another local static web server.

Make sure the Flask backend is running before requesting recommendations.

## 🔄 Application Workflow

1. User opens the Smart Advertisement Platform.
2. User enters product and business information.
3. Frontend collects the input values.
4. JavaScript sends the input data to the Flask `/predict` endpoint.
5. Backend preprocesses the input using saved feature encoders.
6. Random Forest model generates a prediction.
7. Target encoder converts the prediction into its original label.
8. Recommended advertising platform is displayed to the user.

## 🧠 Machine Learning Model

The application uses a **Random Forest Classifier** for advertisement platform recommendation.

The saved model components include:

- `random_forest_model.pkl` – Trained classification model.
- `feature_encoders.pkl` – Encoders used to transform input features.
- `target_encoder.pkl` – Encoder used to convert predicted labels back to their original values.

## 📡 API Endpoint

### POST `/predict`

Accepts business information in JSON format and returns a recommended advertising platform.

**Example request:**

```json
{
  "product_category": "Electronics",
  "target_geography": "India",
  "brand_awareness": "Low",
  "age": 24,
  "price": 5000,
  "budget": 50000
}
```

**Example response:**

```json
{
  "recommended_platform": "Recommended Platform"
}
```

*The response value above is illustrative.*

## 🔮 Future Enhancements

- Improve recommendation accuracy with larger and more diverse datasets.
- Add user authentication and personalized dashboards.
- Integrate campaign performance analytics.
- Provide multiple platform recommendations.
- Deploy the application to a cloud platform.
- Develop an advertisement budget optimization feature.

## 👨‍💻 Contributors

Developed as an academic project in collaboration with fellow team members.

**Repository Owner:** [Hari Krishna](https://github.com/hari666krishna)

---

⭐ If you find this project interesting, consider giving the repository a star!

**GitHub Repository:**  
https://github.com/hari666krishna/smart-advertisement-platform
