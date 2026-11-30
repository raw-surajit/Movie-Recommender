# 🎬 End-to-End Movie Recommendation System

![Python](https://img.shields.io/badge/Python-3.11.9-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111.0-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-TF--IDF-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Render](https://img.shields.io/badge/Render-Backend-46E3B7?style=for-the-badge&logo=render&logoColor=black)

A full-stack content-based movie recommendation web application built with **NLP (TF-IDF & Cosine Similarity)**, a **FastAPI** backend, a **Streamlit** frontend, and real-time movie metadata from the **TMDB API**.

---

## 🌐 Live Demo

- **Frontend (Streamlit):** [Launch App](https://<your-streamlit-app-url>)
- **Backend API (Render):** [https://movie-recommender-dbve.onrender.com](https://movie-recommender-dbve.onrender.com)
- **API Documentation (Swagger UI):** [https://movie-recommender-dbve.onrender.com/docs](https://movie-recommender-dbve.onrender.com/docs)

> **Note:** The backend is hosted on Render's free tier and may take 30–60 seconds to wake up on the first request after inactivity.

---

## ✨ Features

- **Curated Home Feed:** Browse **Trending**, **Popular**, **Top Rated**, **Upcoming**, and **Now Playing** movies fetched live from TMDB.
- **Keyword Search:** Search across movies with instant grid results and poster previews.
- **Content-Based Recommendations:** Recommends similar movies from a 45,000+ movie dataset using **TF-IDF Vectorization** and **Cosine Similarity**.
- **Genre-Based Discovery:** Displays additional genre-matched recommendations alongside model predictions on every movie detail page.
- **Decoupled Architecture:** FastAPI serves model inference and TMDB aggregation via validated Pydantic schemas, while Streamlit handles the interactive UI.

---

## 🧠 How the Recommendation Engine Works

1. **Data Cleaning & Feature Engineering:** Processed `movies_metadata.csv` (~45,000 movies), removed duplicates and missing titles, parsed JSON-formatted genres, and combined `overview`, `genres`, and `tagline` into a unified `tags` feature.
2. **NLP Preprocessing:** Applied lowercasing, punctuation removal (Regex), tokenization, English stopword removal, and WordNet lemmatization using **NLTK**.
3. **Vectorization:** Converted processed text into a sparse matrix (`45,447 × 50,000`) using `TfidfVectorizer` with unigrams and bigrams (`ngram_range=(1, 2)`).
4. **Similarity Scoring:** Computed pairwise **Cosine Similarity** scores at query time to retrieve the top matching titles.
5. **Serialization:** Exported `df.pkl`, `indices.pkl`, `tfidf.pkl`, and `tfidf_matrix.pkl` for fast startup in FastAPI.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Machine Learning / NLP** | Python, Pandas, NumPy, NLTK, Scikit-Learn (TF-IDF, Cosine Similarity) |
| **Backend API** | FastAPI, Uvicorn, Pydantic, HTTPX, Python-Dotenv |
| **Frontend UI** | Streamlit, Requests |
| **External API** | The Movie Database (TMDB) API |
| **Deployment** | Render (FastAPI Backend), Streamlit Community Cloud (Frontend) |

---

## 📂 Project Structure

```text
Movie-Recommender/
├── main.py                # FastAPI backend, endpoints & TMDB integration
├── app.py                 # Streamlit frontend UI
├── requirements.txt       # Python dependencies
├── .python-version        # Pinned Python 3.11.9 for deployment
├── df.pkl                 # Preprocessed movie metadata DataFrame
├── indices.pkl            # Title-to-index lookup series
├── tfidf.pkl              # Fitted TF-IDF vectorizer
├── tfidf_matrix.pkl       # Sparse TF-IDF feature matrix
├── movies_metadata.csv    # Raw TMDB dataset
└── .gitignore
```

---

## 🚀 Run Locally

### 1. Clone the Repository
```bash
git clone https://github.com/raw-surajit/Movie-Recommender.git
cd Movie-Recommender
```

### 2. Create and Activate a Virtual Environment (Python 3.11)

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory and add your [TMDB API Key](https://www.themoviedb.org/settings/api):
```env
TMDB_API_KEY=your_tmdb_api_key_here
```

### 5. Start the Backend and Frontend

**Terminal 1 — FastAPI Backend:**
```bash
uvicorn main:app --reload
```

**Terminal 2 — Streamlit Frontend:**
```bash
streamlit run app.py
```

---

## 📡 Key API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check for the backend service |
| `GET` | `/home` | Fetches categorized movie feeds (trending, popular, top rated, etc.) |
| `GET` | `/tmdb/search` | Searches movies by keyword via TMDB |
| `GET` | `/movie/id/{tmdb_id}` | Returns full metadata and poster/backdrop URLs for a movie |
| `GET` | `/recommend/tfidf` | Returns content-based TF-IDF recommendations for a given title |
| `GET` | `/movie/search` | Returns a bundled response with details, TF-IDF matches, and genre recommendations |

---

## 👨‍💻 Author

**Surajit Roy**  
GitHub: [@raw-surajit](https://github.com/raw-surajit)