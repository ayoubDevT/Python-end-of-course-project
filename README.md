# Learning Analytics: Student Tracking & Dropout Detection

This project implements a **Learning Analytics** approach designed to monitor student progress and identify early warning signs of academic dropout. It transforms raw educational data—such as grades, platform activity, and attendance—into actionable insights for educators.

## 🎯 Project Goals
* **Early Detection**: Identify at-risk students before their academic difficulties become irreversible[cite: 3, 28].
* **Decision Support**: Provide clear, interpretable indicators to help educators make informed pedagogical decisions[cite: 3, 35].
* **Performance Analysis**: Track academic performance and digital engagement over time[cite: 3, 4].
* **Tailored Interventions**: Suggest specific actions (e.g., tutoring, recovery plans) based on calculated risk profiles[cite: 9, 81].

## 🛠️ Tech Stack
* **Language**: Python [cite: 5, 288]
* **Data Analysis**: `pandas` (data manipulation) and `NumPy` (numerical calculations) [cite: 5, 288]
* **Statistics**: `SciPy` (Pearson correlation analysis) [cite: 5, 288]
* **Visualization**: `Matplotlib` [cite: 5, 288]
* **Dashboard**: `Streamlit` [cite: 5, 288]

## 📊 Methodology
The project follows a structured data science workflow[cite: 7]:
1.  **Data Cleaning**: Preparing student datasets (grades, attendance, connection times)[cite: 7].
2.  **Descriptive Analysis**: Calculating averages and identifying trends[cite: 7].
3.  **Statistical Correlation**: Using the Pearson coefficient to understand the relationship between engagement (e.g., connection time) and academic success[cite: 7, 8].
4.  **Risk Scoring**: Aggregating signals (low grades, high absences, low engagement) into a multi-dimensional risk score[cite: 8, 90].
5.  **Interactive Dashboard**: Restituting findings via a Streamlit interface for pedagogical managers[cite: 9, 21].

## 🚀 Key Features
* **Key Performance Indicators (KPIs)**: High-level overview of student health[cite: 9].
* **Longitudinal Tracking**: Visualizing the evolution of grades over the semester[cite: 4, 9].
* **Student Profiling**: Automatic classification into "Low Risk," "Under Surveillance," or "At Risk" categories[cite: 8, 81].
* **Decision Tables**: Filterable lists of students with recommended pedagogical actions[cite: 9].

## ⚖️ Ethics & Limits
* **Complementary Tool**: The system is designed to support, not replace, human pedagogical judgment[cite: 10, 87].
* **Anti-Stigmatization**: Indicators are used to provide support rather than to permanently label students[cite: 10, 85].
* **Data Context**: Acknowledges that correlation does not imply causation[cite: 10, 82].

---
**Authors**: Youssef Douyry & Ayoub Yafouze [cite: 1, 191]
**Institution**: ENSET Mohammedia, Université Hassan II de Casablanca [cite: 1, 190]
**Module**: Python Programming Techniques [cite: 1, 191]
