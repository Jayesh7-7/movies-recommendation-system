# 🎬 Movie Recommender System

A content-based movie recommendation app that suggests 5 similar movies with their posters.

## ✨ Features

- Select a movie from a dropdown.
- Get 5 similar movie recommendations.
- View movie posters fetched from the TMDB API.
- Interactive web interface built with Streamlit.

## ⚙️ How It Works

1. Merge the movies and credits datasets using the movie title.
2. Extract genres, keywords, the top 3 cast members, and director using `ast.literal_eval`.
3. Remove spaces from names so they are treated as single tokens.
4. Combine overview, genres, keywords, cast, and crew into one `tags` column.
5. Apply Porter stemming using NLTK.
6. Convert tags into vectors with `CountVectorizer` (`max_features=5000`, `stop_words='english'`).
7. Calculate cosine similarity between movie vectors.
8. Recommend the 5 most similar movies and fetch their posters using the TMDB API.

## 🛠️ Tech Stack

- Python
- Pandas and NumPy
- Scikit-learn
- NLTK
- Streamlit
- Requests
- TMDB API

## 📂 Project Structure

```text
movies-recommendation-system/
├── Movie_Recommendation_Python.ipynb
├── app.py
├── movie_list.pkl
├── vector.pkl
├── requirements.txt
└── README.md
```

## 🚀 Installation and Run

**1. Clone the repository**

```bash
git clone https://github.com/Jayesh7-7/movies-recommendation-system.git
cd movies-recommendation-system
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Configure your TMDB API key**

Add your TMDB API key in `app.py`. Keep the key private and do not upload it to GitHub.

**4. Start the app**

```bash
python -m streamlit run app.py
```

Open the local URL shown in the terminal, usually `http://localhost:8501`.

## 📊 Dataset

This project uses the **TMDB 5000 Movies Dataset**, containing approximately 5,000 movie records. Around 4,800 movies are used after preprocessing.

- `tmdb_5000_movies.csv`
- `tmdb_5000_credits.csv`

Dataset: [TMDB 5000 Movie Dataset on Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

## 🔮 Future Improvements

- Add movie search and more movie details.
- Build a hybrid recommendation system.
- Improve the user interface.
- Deploy the app online.
- Add recommendation explanations.

## 👨‍💻 Author

**Jayesh**

- GitHub: [@Jayesh7-7](https://github.com/Jayesh7-7)
- Project Repository: [movies-recommendation-system](https://github.com/Jayesh7-7/movies-recommendation-system)

---

If you find this project useful, consider giving it a ⭐ on GitHub!
