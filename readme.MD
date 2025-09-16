# 🍽️ Restaurant Recommendation System (Content-Based Filtering)

This project implements a **restaurant recommendation system** using **content-based filtering**.  
The goal is to recommend similar restaurants based on their attributes, such as cuisines, ratings, cost, votes, and location.  

---

## 📂 Dataset
- The dataset comes from a **university project**.  
- It contains restaurant information such as:
  - Name & location  
  - Type of cuisine(s)  
  - Ratings & number of votes  
  - Approximate cost for two people  
  - Other restaurant details  

---

## ⚙️ Data Preprocessing
- Cleaned missing values (imputation or dropping where appropriate)  
- Encoded cuisines using **Bag of Words**  
- Did **not** standardize numerical columns (ratings, cost, votes) because their ranges were already comparable (e.g., rating 1–5, cost in similar ranges).  

---

## 🧠 Models
Two **content-based filtering models** were implemented:

1. **Cuisine-Based Model**  
   - Uses a **Bag of Words (BOW)** representation of cuisines  
   - Applies **cosine similarity** to recommend restaurants with similar cuisines  

2. **General Features Model**  
   - Uses cuisines, rating, location, and cost as indicators  
   - Applies **cosine similarity** to recommend restaurants based on overall similarity  

---

## 🛠️ Tech Stack / Dependencies
This project was developed in **Python** using the following libraries:

- **pandas**  
- **seaborn**  
- **matplotlib**  
- **scikit-learn**  

---

## 📊 Results
- **Cuisine-based model** provides recommendations focusing on cuisine similarity  
- **General feature-based model** provides broader recommendations by considering both cuisines and general restaurant attributes  

---

## 📌 How to Run
1. Open the Jupyter Notebook file (`.ipynb`)  
2. Run all cells sequentially to generate recommendations  
3. Change the target restaurant in the notebook to test different recommendations  

---

## 👨‍🎓 Credits
- Dataset from a **university project**  
- Project developed for learning purposes in **recommendation systems**  