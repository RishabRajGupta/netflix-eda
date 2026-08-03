Netflix Content Intelligence Dashboard

A full-stack data analytics system that turns the Netflix dataset into a powerful content intelligence engine.
This project exposes Netflix insights through a Flask API and visualizes them using a React frontend.

It answers business-level questions such as:

What genres are growing or declining?

Which countries are most family-friendly?

Which ratings have the longest content lifecycle?

Which directors have the widest global reach?

Where are Netflix’s biggest content gaps?

Tech Stack
Backend

Python

Flask

Pandas

Seaborn / Matplotlib / Plotly

Scikit-learn

Frontend

React (Create React App)

Chart-based visualizations

Dataset

Netflix Movies & TV Shows dataset (netflix_data.csv)

System Architecture
React Frontend  →  Flask API  →  Netflix Dataset (CSV via Pandas)


The backend processes and analyzes the dataset and exposes analytics APIs that the frontend consumes to render dashboards and charts.

Features

The backend provides advanced Netflix intelligence through APIs such as:

Content Summary

Titles per Year (Movies vs TV Shows)

Genre Trends over Time

Top Genres

Country × Genre Heatmap

Family-Friendly Content Penetration

Content Release Timing

Genre vs Rating Matrix

Director Global Reach

Content Lifecycle Lag

Sweet-Spot Discovery (Genre × Rating × Duration)

Talent Impact (Directors)

Content ROI by Rating

Regional Content Authority

Content Gap Arbitrage

Genre / Rating / Country Trends

These are the same types of insights used by real streaming platforms to decide what content to buy, make, or license.

How to Run Locally
1. Clone the repository
git clone https://github.com/RishabRajGupta/netflix-eda.git
cd netflix_eda

2. Start the Backend (Flask API)
cd backend
pip install -r requirements.txt
python app.py


The backend will run at:

http://localhost:5000


Test it:

http://localhost:5000/api/summary

3. Start the Frontend (React App)

Open a new terminal:

cd frontend
npm install
npm start


Open:

http://localhost:3000


The React dashboard will connect to the Flask API and display Netflix insights.

Who This Project Is For

This project demonstrates:

Data engineering with Pandas

API design with Flask

Real-world exploratory data analysis

Product-level analytics for streaming platforms

Full-stack integration (React + Python)

It is designed to showcase how data science meets real business decisions.
