# Web Server Log Analysis (Calgary HTTP Dataset)

## Overview
This project analyzes real-world web server logs from the Calgary HTTP dataset. The goal is to clean, process, and extract insights from raw log data using Python.

## 📂 Dataset
    Source: Calgary HTTP Dataset https://ita.ee.lbl.gov/html/contrib/Calgary-HTTP.html
    Format: .gz compressed log file
    Each entry represents an HTTP request

## ⚙️ Features Implemented
✔️ Loaded compressed .gz data using gzip
✔️ Implemented error handling for file operations
✔️ Parsed unstructured logs using regex
✔️ Handled missing and malformed data
✔️ Converted timestamps to datetime format
✔️ Extracted file extensions
✔️ Removed invalid log entries

## 📊 Analysis Performed

Total number of requests
Unique hosts count
Date-wise unique file requests
404 error analysis
Top requested URLs
File extension analysis
Bandwidth usage (July 1995)
Hourly traffic distribution
HTTP status code distribution

## 🛠️ Tech Stack
Python
Pandas
Regex
Google Colab / Jupyter Notebook

## 🚀 How to Run

Clone the repository

Install dependencies:

pip install -r requirements.txt
Open analysis.ipynb in Jupyter/Colab
Run all cells

## 📌 Key Learnings

Handling real-world messy log data
Data cleaning and preprocessing
Feature engineering for time-based analysis
Extracting insights from server logs