# Learning Analytics: Student Tracking & Dropout Detection

[cite_start]This project implements a **Learning Analytics** approach designed to monitor student progress and identify early warning signs of academic dropout. [cite_start]It transforms raw educational data—such as grades, platform activity, and attendance—into actionable insights for educators.

## 🎯 Project Goals
* [cite_start]**Early Detection**: Identify at-risk students before their academic difficulties become irreversible[cite: 3, 28].
* [cite_start]**Decision Support**: Provide clear, interpretable indicators to help educators make informed pedagogical decisions[cite: 3, 35].
* [cite_start]**Performance Analysis**: Track academic performance and digital engagement over time[cite: 3, 4].
* [cite_start]**Tailored Interventions**: Suggest specific actions (e.g., tutoring, recovery plans) based on calculated risk profiles[cite: 9, 81].

## 🛠️ Tech Stack
* [cite_start]**Language**: Python [cite: 5, 288]
* [cite_start]**Data Analysis**: `pandas` (data manipulation) and `NumPy` (numerical calculations) [cite: 5, 288]
* [cite_start]**Statistics**: `SciPy` (Pearson correlation analysis) [cite: 5, 288]
* [cite_start]**Visualization**: `Matplotlib` [cite: 5, 288]
* [cite_start]**Dashboard**: `Streamlit` [cite: 5, 288]

## 📊 Methodology
[cite_start]The project follows a structured data science workflow[cite: 7]:
1.  [cite_start]**Data Cleaning**: Preparing student datasets (grades, attendance, connection times)[cite: 7].
2.  [cite_start]**Descriptive Analysis**: Calculating averages and identifying trends[cite: 7].
3.  [cite_start]**Statistical Correlation**: Using the Pearson coefficient to understand the relationship between engagement (e.g., connection time) and academic success[cite: 7, 8].
4.  [cite_start]**Risk Scoring**: Aggregating signals (low grades, high absences, low engagement) into a multi-dimensional risk score[cite: 8, 90].
5.  [cite_start]**Interactive Dashboard**: Restituting findings via a Streamlit interface for pedagogical managers[cite: 9, 21].

## 🚀 Key Features
* [cite_start]**Key Performance Indicators (KPIs)**: High-level overview of student health[cite: 9].
* [cite_start]**Longitudinal Tracking**: Visualizing the evolution of grades over the semester[cite: 4, 9].
* [cite_start]**Student Profiling**: Automatic classification into "Low Risk," "Under Surveillance," or "At Risk" categories[cite: 8, 81].
* [cite_start]**Decision Tables**: Filterable lists of students with recommended pedagogical actions[cite: 9].

## ⚖️ Ethics & Limits
* [cite_start]**Complementary Tool**: The system is designed to support, not replace, human pedagogical judgment[cite: 10, 87].
* [cite_start]**Anti-Stigmatization**: Indicators are used to provide support rather than to permanently label students[cite: 10, 85].
* [cite_start]**Data Context**: Acknowledges that correlation does not imply causation[cite: 10, 82].

---
[cite_start]**Authors**: Youssef Douyry & Ayoub Yafouze [cite: 1, 191]
[cite_start]**Institution**: ENSET Mohammedia, Université Hassan II de Casablanca [cite: 1, 190]
[cite_start]**Module**: Python Programming Techniques [cite: 1, 191]
