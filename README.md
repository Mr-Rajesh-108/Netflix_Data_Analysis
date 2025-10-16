🎬 Netflix Data Analyst Project
-------------------------------

- **Author:** Rajesh Chaurasiya  
- **Course:** MCA Data Science & AI  
- **Mentor:** Mr. Ankit Soni  
- **Dataset:** Netflix Titles Dataset (8,807 records)

---

### 🧭 Overview

This project explores Netflix’s vast catalog of movies and TV shows to extract **data-driven insights** about content production, genres, ratings, and audience patterns.It answers **20 analytical questions** through **data cleaning, visualization, and storytelling** using Python libraries like Pandas, Matplotlib, and Seaborn.

### 🧩 Objectives

*   Understand the balance of **Movies vs TV Shows**
    
*   Analyze **trending genres** and **top content-producing countries**
    
*   Identify **top directors, actors**, and **region-specific genres**
    
*   Study **release trends**, **ratings**, and **content durations**
    
*   Provide **business insights** for Netflix’s content strategy
    

### ⚙️ Tech Stack

| Category | Tools |
|-----------|--------|
| **Language** | Python |
| **Libraries** | pandas, numpy, matplotlib, seaborn, collections |
| **IDE** | Jupyter Notebook |
| **Visualization** | Matplotlib, Seaborn |
| **Dataset** | Netflix Titles Dataset (CSV) |

---

### 📂 Project Structure
```
📁 Netflix-Data-Analysis
│
├── 📄 README.md                  # Project documentation
├── 📘 Rajesh_Netflix_Project.pdf # Final project report (with visuals)
├── 💻 netfilx_data_analysis.ipynb # Jupyter Notebook (full analysis)
├── 📊 netflix.csv                # Dataset (must be in same folder)
└── 📁 outputs/                   # Charts and results (optional)

```
---

### 🪜 Step-by-Step Implementation

#### **1️⃣ Import Libraries**

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from collections import Counter
```

#### **2️⃣ Load Dataset**
```
df = pd.read_csv("netflix.csv")
print(df.shape)
df.head()

```
#### **3️⃣ Data Cleaning**

*   Convert date\_added to datetime
*   Handle missing values in director, cast, country, rating
*   Remove duplicates
*   Standardize text columns (listed\_in, title)
    
```
df['date_added'] = pd.to_datetime(df['date_added'], errors='coerce')
df.drop_duplicates(inplace=True)
```

#### **4️⃣ Exploratory Data Analysis**

Key visualizations:

*   Movies vs TV Shows
    
*   Top Countries by Production
    
*   Top Genres
    
*   Yearly Content Growth
    
*   Rating Distribution
    

Example:
```
sns.countplot(x='type', data=df, palette='pastel')
plt.title("Movies vs TV Shows on Netflix")
plt.show() 
```
---

#### **5️⃣ Question-Based Insights**

Each of the **20 questions** analyzes a specific business problem:

**Question Key Insight**

1. **Ratio of Movies vs TV Shows:** Movies dominate (2.29:1)  
2. **Most Popular Genres:** Dramas & International Movies  
3. **Peak Release Year:** 2018 (1147 titles)  
4. **Top Content-Producing Countries:** 🇺🇸 US, 🇮🇳 India, 🇬🇧 UK  
5. **Yearly Trend:** Rise till 2018, stable later  
6. **Top Content Ratings:** TV-MA & TV-14 dominate  
7. **Countries with Mature Content:** US, India, UK  
8. **Genre Comparison (Movies vs Shows):** Crime & Drama dominate shows  
9. **U.S. vs Global Genre Pattern:** US → Domestic Dramas, Others → International  
10. **Trending Genres (Last 3 Years):** International content leads  
11. **Top Directors:** Rajiv Chilaka, Jan Suter  
12. **Top Actors:** Anupam Kher, Shah Rukh Khan  
13. **Director–Genre Pairs:** Rajiv Chilaka → Kids, Jan Suter → Comedy  
14. **Missing Metadata:** 7–8% missing cast  
15. **Average Movie Duration:** ~100 minutes  
16. **Most Common Seasons:** 1 Season  
17. **Duration Trend:** Slight decline → concise films  
18. **Months of Maximum Releases:** July, April, December  
19. **Genre Variation by Year:** Shift to international & drama  
20. **Country per Genre:** US → Most, Japan → Anime, India → International Movies


### 🧠 Business Insights Summary

*   **Content mix:** Netflix has twice as many movies as TV shows.
    
*   **Regional strategy:** India & Asia are rapidly growing markets.
    
*   **Genre trend:** International Dramas & Documentaries lead in global appeal.
    
*   **Seasonality:** Major releases during **July, April & December**.
    
*   **Talent pattern:** Bollywood stars dominate frequent appearances.
    
*   **Duration optimization:** 100-min movies perform consistently.

---

### 🪄 How to Run Locally

### 1️⃣ Clone Repository
```
git clone https://github.com/Mr-Rajesh-108/Netflix_Data_Analysis.git
cd Netflix-Data-Analysis
```
### 2️⃣ Create Virtual Environment (Optional)
```
python -m venv venv
source venv/bin/activate    # macOS/Linux
.\venv\Scripts\activate     # Windows
```

### 3️⃣ Install Dependencies
```
pip install -r requirements.txt

```
Example `requirements.txt`:
```text
pandas
numpy
matplotlib
seaborn
jupyterlab

```
### 4️⃣ Run the Notebook
```
jupyter notebook netfilx_data_analysis.ipynb

```
---

### 📊 Visual Outputs

All visualizations are auto-generated within the notebook:

*   Movies vs TV Shows Pie Chart
    
*   Top 10 Countries Bar Plot
    
*   Content Growth Line Chart
    
*   Ratings Bar Chart
    
*   Genre Trends Area Plot
    
*   Month-wise Additions Bar Plot
    

### 🧱 Possible Enhancements

*   Build **Power BI / Tableau Dashboard** for dynamic exploration
    
*   Predict trending genres using **ML models**
    
*   Create a **Streamlit web app** to interact with the analysis
    
*   Integrate IMDb data for richer insights
    
---


### 🧑‍💻 Author

**Rajesh Chaurasiya 🎓**  
**MCA – Data Science & AI**  
**📍 Lucknow, India**  
**💼 Aspiring Data Analyst** | Python | Pandas | Power BI | SQL

---

### 🏁 Conclusion

This Netflix Data Analyst Project provides a full data journey — from cleaning to storytelling — to reveal **how Netflix builds and diversifies its global catalog**.The insights help understand **content investment**, **regional preferences**, and **audience patterns** in the OTT industry.