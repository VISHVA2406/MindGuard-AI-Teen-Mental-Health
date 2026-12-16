# MindGuard-AI-Teen-Mental-Health
AI-Based Teen Mental Health Risk Assessment System using Python and Machine Learning.
# 🧠 MindGuard – AI-Based Teen Mental Health Risk Assessment System

### Alcott Systems | Internship Project – Task 2

MindGuard is an educational Machine Learning project that demonstrates data analysis, data visualization, classification, and a Flask-based dashboard using Python.

> **Disclaimer:** This project uses synthetic data for educational purposes only. It is not a clinically validated mental health assessment or diagnostic system.

---

## 📌 Project Overview

The main objective of MindGuard is to demonstrate how machine learning techniques can be used to classify artificially generated data into three categories:

- Low
- Moderate
- High

The project includes dataset generation, data preprocessing, exploratory data analysis, machine learning model training, model evaluation, and web dashboard development.

## 🎯 Project Objectives

- Generate a synthetic dataset of 500 records.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Create 10 different data visualizations.
- Train a Random Forest Classifier.
- Evaluate model performance.
- Develop a Flask-based web dashboard.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Google Colab | Development environment |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Random Forest | Classification algorithm |
| Flask | Web application |
| Joblib | Model saving |

## 📂 Project Structure

```text
MindGuard-AI-Teen-Mental-Health/
│
├── MindGuard_Project.ipynb
├── MindGuard_Dataset.csv
├── MindGuard_Model.pkl
├── app.py
├── requirements.txt
│
├── templates/
│   └── index.html
│
├── graph_01_age_distribution.png
├── graph_02_sleep_distribution.png
├── graph_03_screen_time.png
├── graph_04_academic_stress.png
├── graph_05_risk_distribution.png
├── graph_06_correlation_heatmap.png
├── graph_07_social_support.png
├── graph_08_physical_activity.png
├── graph_09_confusion_matrix.png
└── graph_10_feature_importance.png
```

## 📊 Dataset Information

The project uses a synthetically generated dataset containing:

- Total Records: 500
- Total Columns: 8
- Input Features: 7
- Target Variable: Risk_Level

### Dataset Features

| Feature | Description |
|---|---|
| Age | Generated age values |
| Sleep_Hours | Generated sleep duration |
| Screen_Time | Generated screen duration |
| Academic_Stress | Synthetic academic stress score |
| Social_Support | Synthetic social support score |
| Mood_Score | Synthetic mood score |
| Physical_Activity | Generated activity values |
| Risk_Level | Artificial classification label |

## 🤖 Machine Learning Model

**Algorithm:** Random Forest Classifier

Model Configuration:
- Number of Estimators: 100
- Training Data: 80%
- Testing Data: 20%
- Random State: 42

### Model Performance

**Recorded Accuracy: 90%**

The model is evaluated using:
- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score
- Classification Report

The reported performance applies only to the synthetic dataset and does not indicate real-world predictive ability.

## 📈 Data Visualizations

The project includes 10 graphs:

1. Age Distribution
2. Sleep Hours Distribution
3. Screen Time Analysis
4. Academic Stress Analysis
5. Synthetic Risk Level Distribution
6. Correlation Heatmap
7. Social Support Analysis
8. Physical Activity Analysis
9. Confusion Matrix
10. Feature Importance

## 🌐 Flask Web Application

A Flask dashboard is developed to display:

- Project Overview
- Total Dataset Records
- Machine Learning Model
- Dataset Columns
- Dataset Preview
- Data Visualization Graphs

### Run the Application

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the Flask application:

```bash
python app.py
```

Open this address in your browser:

```text
http://127.0.0.1:5000/
```

Make sure the dataset, model, graph images, and templates folder are in the correct locations.

## 🚀 Project Workflow

1. Import Python Libraries
2. Generate Synthetic Dataset
3. Export Dataset to CSV
4. Explore Dataset Information
5. Check Missing Values
6. Perform Data Cleaning
7. Perform Exploratory Data Analysis
8. Generate Visualizations
9. Split Training and Testing Data
10. Train Random Forest Model
11. Predict and Evaluate Results
12. Save Trained Model
13. Develop Flask Application
14. Run Web Dashboard

## 🔮 Future Enhancements

- Improve model evaluation and validation.
- Add more interactive dashboard features.
- Compare multiple machine learning algorithms.
- Improve application design and usability.
- Conduct appropriate independent validation before any real-world health-related use.

## 👨‍💻 Author

**Name:** Your Name  
**Organization:** Alcott Systems  
**Project:** Internship Task 2  
**Project Title:** MindGuard – AI-Based Teen Mental Health Risk Assessment System

---

## 📜 Acknowledgement

I sincerely thank Alcott Systems for providing me with the opportunity to work on this internship project.

This project helped me improve my practical knowledge of Python, Data Science, Machine Learning, Data Visualization, and Flask Application Development.

---

⭐ Thank you for visiting my project repository!

**MindGuard – Educational Machine Learning Project**
