# 🎬 Movie Recommendation System

A **Content-Based Movie Recommendation System** built using Python and Machine Learning techniques. The system recommends movies similar to a movie selected by the user based on movie features and similarity between them.

## 📌 Project Overview

The objective of this project is to build a movie recommendation system that can suggest movies based on the similarity of their features.

The project covers the complete workflow, including data loading, data cleaning, exploratory analysis, feature engineering, text processing, similarity calculation, and generating movie recommendations.

## 🚀 Features

* Movie dataset preprocessing and cleaning
* Feature selection and feature engineering
* Handling and transforming movie metadata
* Text feature processing
* Similarity calculation between movies
* Content-based movie recommendations

## 🛠️ Technologies & Libraries

* **Python**
* **Pandas** – Data manipulation and preprocessing
* **NumPy** – Numerical operations
* **Scikit-learn** – Machine Learning and similarity calculation
* **AST** – Processing structured string data
* **Jupyter Notebook / Google Colab** – Development and experimentation

## 🧠 How It Works

The recommendation system follows these steps:

### 1. Data Loading

The movie dataset is loaded from `movies_metadata.csv` using Pandas.

### 2. Data Cleaning & Preprocessing

The dataset is cleaned and prepared for further processing. Relevant movie information is selected and transformed into a suitable format for the recommendation system.

### 3. Feature Engineering

Important movie features are combined to create a representation of each movie.

### 4. Feature Vectorization

The processed textual features are converted into numerical vectors using Machine Learning techniques.

### 5. Similarity Calculation

Similarity between movies is calculated using their feature vectors.

### 6. Movie Recommendation

When a movie is selected, the system identifies movies with the highest similarity scores and recommends them to the user.

## 📂 Project Structure

```text
Movie-Recommendation/
│
├── Movie_Recommendation.ipynb
├── movies_metadata.csv
└── README.md
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project directory

```bash
cd Movie-Recommendation
```

### 3. Install the required libraries

```bash
pip install pandas numpy scikit-learn jupyter
```

### 4. Open the Jupyter Notebook

```bash
jupyter notebook
```

Open `Movie_Recommendation.ipynb` and run the cells sequentially.

## 📚 Key Concepts

This project demonstrates practical implementation of:

* Data Cleaning
* Data Preprocessing
* Exploratory Data Analysis
* Feature Engineering
* Text Processing
* Feature Vectorization
* Similarity Measurement
* Content-Based Recommendation Systems

## 🔮 Future Improvements

* Develop a web interface for the recommendation system
* Add movie posters and additional movie information
* Deploy the recommendation system online
* Improve recommendation accuracy
* Implement collaborative filtering
* Build a hybrid recommendation system

## 👨‍💻 Author

**Aman Dhiman**

This project was developed as part of my Machine Learning learning and practice journey.
