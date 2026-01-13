# Learning Analytics: Student Tracking & Dropout Detection

This project implements a **Learning Analytics** approach designed to monitor student progress and identify early warning signs of academic dropout. It transforms raw educational data—such as grades, platform activity, and attendance—into actionable insights for educators.

## 🎯 Project Goals
* **Early Detection**: Identify at-risk students before their academic difficulties become irreversible.
* **Decision Support**: Provide clear, interpretable indicators to help educators make informed pedagogical decisions.
* **Performance Analysis**: Track academic performance and digital engagement over time.
* **Tailored Interventions**: Suggest specific actions (e.g., tutoring, recovery plans) based on calculated risk profiles.

## 🛠️ Tech Stack
* **Language**: Python 
* **Data Analysis**: `pandas` (data manipulation) and `NumPy` (numerical calculations) 
* **Statistics**: `SciPy` (Pearson correlation analysis) 
* **Visualization**: `Matplotlib` 
* **Dashboard**: `Streamlit` 

## 📊 Methodology
The project follows a structured data science workflow:
1.  **Data Cleaning**: Preparing student datasets (grades, attendance, connection times).
2.  **Descriptive Analysis**: Calculating averages and identifying trends.
3.  **Statistical Correlation**: Using the Pearson coefficient to understand the relationship between engagement (e.g., connection time) and academic success.
4.  **Risk Scoring**: Aggregating signals (low grades, high absences, low engagement) into a multi-dimensional risk score.
5.  **Interactive Dashboard**: Restituting findings via a Streamlit interface for pedagogical managers.

## 🚀 Key Features
* **Key Performance Indicators (KPIs)**: High-level overview of student health.
* **Longitudinal Tracking**: Visualizing the evolution of grades over the semester.
* **Student Profiling**: Automatic classification into "Low Risk," "Under Surveillance," or "At Risk" categories.
* **Decision Tables**: Filterable lists of students with recommended pedagogical actions.

## ⚖️ Ethics & Limits
* **Complementary Tool**: The system is designed to support, not replace, human pedagogical judgment.
* **Anti-Stigmatization**: Indicators are used to provide support rather than to permanently label students.
* **Data Context**: Acknowledges that correlation does not imply causation.

---
**Authors**: Youssef Douyry & Ayoub Yafouze 
**Institution**: ENSET Mohammedia, Université Hassan II de Casablanca 
**Module**: Python Programming Techniques 
