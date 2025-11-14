📚 Project Gutenberg Books API – Exploratory Data Analysis

This project performs real-world exploratory data analysis using the Gutendex / Project Gutenberg Books API, retrieving 1,000+ public-domain books and uncovering trends across downloads, authors, languages, subjects, and more.

It includes a fully automated data pipeline, an interactive EDA notebook, and visual insights — ideal for learning API-based data analytics.


---

🚀 Features

✔ API Ingestion

Fetches 35 pages of book data from the Gutendex API

Extracts metadata: title, authors, languages, subjects, download counts, and bookshelves


✔ Data Cleaning

Removed duplicates

Normalized authors, subjects, and bookshelves

Filled missing values

Converted numerical fields to correct formats


✔ EDA & Visualizations

Top 10 most downloaded books

Top authors by total downloads

Language distribution

Subject/category popularity

Distribution of download counts


📁 All visualizations are saved inside the /plots/ folder.

✔ Interactive Notebook

📘 notebooks/Books_API_EDA.ipynb
A clean, step-by-step notebook that explains each stage with visualizations — perfect for GitHub viewers.


---

🛠 Tech Stack

Python

Requests

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

Public Web API (Gutendex)
