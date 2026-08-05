<p align="center">
  <img src="assets/github_banner.png" alt="Netflix Content Analysis Banner" width="100%">
</p>

<h1 align="center"># 🎬 Netflix Content Analysis: End-to-End Data Analytics Project using Python & Power BI</h1>

<p align="center">
  <strong>A Professional Exploratory Data Analysis (EDA) Project</strong><br>
  Built using <b>Python</b>, <b>Pandas</b>, <b>NumPy</b>, and <b>Matplotlib</b><br>
  to uncover business insights from Netflix's global content catalog.
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-success?style=for-the-badge)

</p>

---

## 🌟 Project Highlights

| Feature | Description |
|---------|-------------|
| 📊 Dataset Size | **8,807 Netflix Titles** |
| 🎬 Content Types | **Movies & TV Shows** |
| 🌍 Countries | **748** |
| 🎭 Genres | **514** |
| 📈 Visualizations | **14 Professional Charts** |
| 🛠️ Tech Stack | **Python, Pandas, NumPy, Matplotlib** |
| 💼 Focus | **Exploratory Data Analysis & Business Insights** |

---
## 📑 Table of Contents

- [📖 Project Overview](#-project-overview)
- [💼 Business Problem](#-business-problem)
- [🎯 Project Objectives](#-project-objectives)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Repository Structure](#-repository-structure)
- [🔄 Project Workflow](#-project-workflow)
- [📋 Dataset Features](#-dataset-features)
- [📈 Analysis Performed](#-analysis-performed)
- [📊 Key Visualizations](#-key-visualizations)
- [💡 Business Insights](#-business-insights)
- [🧠 Skills Demonstrated](#-skills-demonstrated)
- [🚀 Getting Started](#-getting-started)
- [🔮 Future Improvements](#-future-improvements)
- [📜 License](#-license)
- [👨‍💻 Author](#-author)

---

## 📖 Project Overview

This project presents an end-to-end data analytics solution built using the Netflix Movies and TV Shows dataset. The objective is to transform raw streaming data into meaningful business insights through data cleaning, exploratory data analysis (EDA), feature engineering, and interactive business intelligence dashboards.

The project combines Python for data preprocessing and analysis with Power BI for interactive dashboard development. The final solution enables users to explore Netflix's content library through dynamic visualizations, uncover trends in content distribution, and derive actionable insights related to genres, ratings, production countries, release patterns, and content duration.

The project demonstrates the complete analytics workflow—from raw data to executive-level reporting—making it suitable as a portfolio project for Data Analyst, Business Analyst, and Business Intelligence roles.
---
## 📊 Dashboard Preview

The Power BI dashboard consists of two interactive pages designed to provide executive-level insights and detailed content analysis of Netflix's global content catalog.

![Netflix Content Analysis Dashboard](dashboard/dashboard_preview.png)

## 📖 Business Problem

Streaming platforms generate massive volumes of content-related data that can be leveraged to understand catalog composition, audience targeting, and content distribution strategies. However, raw datasets alone do not provide meaningful business insights without proper analysis and visualization.

This project aims to analyze Netflix's global content catalog by answering key business questions such as:

- How has Netflix's content library grown over time?
- Which countries contribute the most content?
- What are the most popular genres?
- Which audience ratings dominate the platform?
- How are Movies and TV Shows distributed?
- What trends exist in release years, durations, and TV show seasons?

The insights generated through this analysis can support strategic decisions related to content acquisition, regional expansion, audience segmentation, and content planning.
---

# 🎯 Project Objectives

This project aims to:

- Clean and preprocess the Netflix dataset.
- Handle missing and inconsistent values.
- Perform feature engineering for enhanced analysis.
- Explore trends across Movies and TV Shows.
- Analyze content distribution by country and genre.
- Study audience ratings and release patterns.
- Generate meaningful business insights through data visualization.
- Demonstrate a professional end-to-end data analytics workflow.

---

# 📊 Project Metrics

| Metric          |     Value |
| --------------- | --------: |
| Total Titles    |     8,807 |
| Movies          |     6,131 |
| TV Shows        |     2,676 |
| Dataset Columns |        12 |
| Countries       |       748 |
| Genres          |       514 |
| Time Period     | 1925–2021 |

---

# 🛠️ Technology Stack

| Category                | Tools                           |
| ----------------------- | ------------------------------- |
| Programming Language    | Python                          |
| Data Manipulation       | Pandas                          |
| Numerical Computing     | NumPy                           |
| Visualization           | Matplotlib                      |
| Development Environment | Google Colab / Jupyter Notebook |
| Version Control         | Git & GitHub                    |

---

# 📂 Repository Structure

```text
Netflix-Content-Analysis/
│
├── data/
│   ├── netflix_titles.csv
│   └── netflix_titles_cleaned.csv
│
├── notebooks/
│   └── Netflix_Content_Analysis.ipynb
│
├── images/
│   ├── 01_movies_vs_tvshows.png
│   ├── 02_content_added_by_year.png
│   ├── 03_top_countries.png
│   ├── ...
│
├── exports/
│   └── project_summary.csv
│
├── report/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[Raw Dataset] --> B[Dataset Inspection]
    B --> C[Data Cleaning]
    C --> D[Feature Engineering]
    D --> E[Exploratory Data Analysis]
    E --> F[Advanced Analytics]
    F --> G[Business Insights]
```

---

# 📋 Dataset Features

The dataset contains the following information:

* Show ID
* Content Type
* Title
* Director
* Cast
* Country
* Date Added
* Release Year
* Rating
* Duration
* Genre
* Description

---

# 📈 Analysis Performed

## Data Preparation

* Dataset Inspection
* Missing Value Analysis
* Duplicate Record Check
* Data Type Conversion
* Feature Engineering

## Exploratory Data Analysis

* Movies vs TV Shows
* Content Added by Year
* Top Producing Countries
* Content Ratings
* Genre Distribution
* Release Decades
* Movie Duration Analysis
* TV Show Seasons
* Top Directors
* Top Actors
* Monthly Content Additions
* Content Age Analysis

## Advanced Analytics

* Content Growth Trends
* Country vs Content Type
* Ratings by Content Type
* Genre Comparison (USA vs India)
* Duration Statistics
* Correlation Analysis

---
## 📈 Power BI Dashboard

### Executive Overview

![Executive Overview](dashboard/executive_overview.png)

### Content Insights

![Content Insights](dashboard/content_insights.png)
---

# 📊 Key Visualizations

The following visualizations summarize the most important findings from the exploratory data analysis.

---


## 1️⃣ Movies vs TV Shows

<p align="center">
  <img src="images/01_movies_vs_tvshows.png" alt="Movies vs TV Shows" width="800"/>
</p>

**Insight:** Movies constitute the majority of Netflix's content library, significantly outnumbering TV Shows.

---

## 2️⃣ Content Added by Year

<p align="center">
  <img src="images/02_content_added_by_year.png" alt="Content Added by Year" width="800"/>
</p>

**Insight:** Netflix experienced rapid content growth after 2015, reflecting its aggressive global expansion strategy.

---

## 3️⃣ Top Producing Countries

<p align="center">
  <img src="images/03_top_countries.png" alt="Top Producing Countries" width="800"/>
</p>

**Insight:** The United States contributes the highest number of titles, followed by India and the United Kingdom.

---

## 4️⃣ Genre Comparison (USA vs India)

<p align="center">
  <img src="images/14_genre_comparison_usa_india.png" alt="Genre Comparison USA vs India" width="800"/>
</p>

**Insight:** While Drama dominates both countries, the distribution of genres differs considerably, highlighting regional content preferences.

> Replace the code blocks above with actual Markdown image links after confirming the images display correctly in your repository.

---

# 💼 Business Insights & Recommendations

Based on the exploratory analysis, the following business observations can be made:

### 📌 Content Strategy

- Movies remain Netflix's primary content offering.
- Continued investment in high-quality original films can maintain audience engagement.

### 📌 Regional Expansion

- The United States remains the dominant contributor.
- Increasing investments in India and other emerging markets could strengthen global subscriber growth.

### 📌 Audience Targeting

- TV-MA is the most common content rating.
- Expanding family-friendly and children's content could broaden audience reach.

### 📌 Genre Diversity

- Drama remains the strongest performing genre.
- Maintaining genre diversity helps attract different audience segments across regions.

### 📌 Content Lifecycle

- Most content has been released during the last decade.
- Regular content refreshes appear to be a key part of Netflix's strategy.


# 💡 Key Insights

* Movies account for the majority of Netflix's content library.
* Netflix expanded its catalog rapidly after 2015.
* The United States is the largest contributor of content.
* India is among the leading content-producing countries.
* Drama and International Movies are highly represented genres.
* TV-MA is the most common audience rating.
* Most movies have a runtime between 80 and 120 minutes.
* Single-season TV Shows dominate the catalog.

---

# 🧠 Skills Demonstrated

### Programming

- Python
- Pandas
- NumPy

### Data Analytics

- Data Cleaning
- Data Wrangling
- Feature Engineering
- Exploratory Data Analysis
- Data Interpretation

### Visualization

- Matplotlib
- Statistical Charts
- Business Storytelling

### Professional Practices

- Git
- GitHub
- Project Documentation
- Repository Organization

---

# 🚀 Getting Started

## Clone the Repository

```bash
git clone https://github.com/SHREYASHRAW/Netflix-Content-Analysis.git
```

## Navigate to the Project

```bash
cd Netflix-Content-Analysis
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/Netflix_Content_Analysis.ipynb
```

Run all cells to reproduce the complete analysis.

---

# 📌 Project Outcomes

Through this project, the following objectives were successfully achieved:

- ✅ Cleaned and preprocessed the Netflix dataset.
- ✅ Performed feature engineering for deeper analysis.
- ✅ Built 14 professional data visualizations.
- ✅ Identified trends in content production and growth.
- ✅ Analyzed content distribution across countries and genres.
- ✅ Generated business-oriented insights from real-world data.
- ✅ Organized the project following GitHub best practices.

---

# 🔮 Future Improvements

This project can be extended with additional analytics and interactive features:

- 📊 Interactive Power BI Dashboard
- 🌐 Streamlit Web Application
- 🤖 Netflix Recommendation System
- 📈 Predictive Analytics using Machine Learning
- 🎯 Interactive Business Dashboard
- ☁️ Cloud Deployment for Public Access

---

# 📜 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Shreyash Rawate**

If you found this repository useful, consider giving it a ⭐ to support the project.
