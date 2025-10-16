# HR Analytics Dashboard 📊
Welcome to the HR Analytics Dashboard project repository!

This project features a comprehensive Human Resources (HR) Analytics Dashboard built using Power BI. The goal is to transform raw HR data into actionable insights, helping organizations make data-driven decisions regarding their workforce, including areas like employee performance, attrition, recruitment, and diversity.

# Key Features ✨
This dashboard provides a powerful visual overview of critical HR metrics:

Employee Attrition Analysis: Track voluntary and involuntary turnover rates and identify potential drivers (e.g., department, job role, or satisfaction levels).

Performance Metrics: Monitor key performance indicators (KPIs) like average performance ratings, distribution across departments, and correlation with tenure.

Recruitment & Hiring Insights: Analyze time-to-hire, source effectiveness, and hiring volume trends.

Workforce Demographics: Visualize diversity metrics, including gender, age, and department distribution.

Compensation & Benefits: Analyze salary distribution, bonus pay, and benefits enrollment data.

# Technology Stack 🛠️
The dashboard was developed using the following tools:

Power BI Desktop: Used for data connection, transformation (Power Query), data modeling, and visualization design.

DAX (Data Analysis Expressions): Used for creating custom measures and calculated columns for complex analytical metrics.

Source Data: HR analytics data from kaggle

# Getting Started 🚀
To view and interact with the dashboard, you will need Power BI Desktop.

# Prerequisites
Power BI Desktop (Free download from Microsoft)

# Installation and Setup
Clone the Repository:

Bash

git clone https://github.com/Bhuvanswar/hr-analytics-dashbord-.git
Open the Project File: Navigate to the cloned directory and open the main Power BI project file (e.g., HR_Analytics_Dashboard.pbix).

Refresh Data (if needed): If the source data is not embedded, you may need to update the data source settings in Power Query to point to your local data files.

# Dashboard Overview 🖼️
The dashboard provides an intuitive, interactive interface for exploring various HR domains.

Here is a snapshot of the primary dashboard view:
![Dashboard](Dashboard.png)

# Data Model 🗄️
(Optional: Briefly describe your data model if it's complex or a key feature.)

The project uses a Star Schema data model, connecting a central Fact Table (e.g., Employee Transactions) to several Dimension Tables (e.g., Employee, Department, Job Role) to ensure efficient data analysis and accurate metric calculation.

# Contributing 🤝
Contributions are welcome! If you have suggestions for new metrics, better visualizations, or improvements to the data model, please feel free to:

# Fork the repository.

Create a new branch (git checkout -b feature/AmazingFeature).

Commit your changes (git commit -m 'Add some AmazingFeature').

Push to the branch (git push origin feature/AmazingFeature).

Open a Pull Request.
