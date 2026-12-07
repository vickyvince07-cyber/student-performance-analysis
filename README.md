# Student Performance Analysis – Data Cleaning & Visualization Using Python

## Project Overview
This project analyzes student performance using Python. It focuses on cleaning student data, exploring academic patterns, and visualizing relationships between different student-related factors and final grades.

## Objectives
- Understand and explore student performance data.
- Identify and handle missing and duplicate values.
- Perform data cleaning and preprocessing.
- Analyze student grades, age, study time, and absences.
- Visualize patterns using charts and graphs.
- Explore correlations between numerical variables.

## Dataset
- **Dataset:** Portuguese Student Performance Dataset
- **File:** `student-por.csv`
- **Records:** 649 students
- **Features:** 33 columns

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## Project Structure
```text
Student_Performance_Analysis/
├── dataset/
│   └── student-por.csv
├── output/
│   ├── charts/
│   ├── cleaned_student_data.csv
│   ├── grade_correlation.csv
│   ├── analysis_findings.txt
│   └── final_project_report.txt
├── Student_Performance_Analysis.ipynb
└── README.md
```

## Project Workflow
1. Project setup and environment configuration.
2. Dataset loading and inspection.
3. Data exploration and quality checking.
4. Data cleaning and preprocessing.
5. Exploratory Data Analysis (EDA).
6. Correlation analysis.
7. Key findings and insights.
8. Dashboard creation and report generation.

## Visualizations
The project includes:
- Student gender distribution.
- Student age distribution.
- Final grade distribution.
- Study time vs average final grade.
- Student absences vs final grades.
- Grade comparison across G1, G2, and G3.
- Correlation heatmap.
- Final performance dashboard.

## How to Run the Project

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter ipykernel
```

4. Open `Student_Performance_Analysis.ipynb`.
5. Select a Python kernel.
6. Run the notebook cells from top to bottom.

## Conclusion
This project demonstrates how Python can be used for data cleaning, exploratory analysis, correlation analysis, and visualization. It helps identify patterns in student academic performance and understand relationships between different variables.

**Note:** Correlation indicates association and does not necessarily imply causation.

## Project Dashboard

![Student Performance Dashboard](output/charts/student_performance_dashboard.png)