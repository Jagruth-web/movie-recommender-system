# 🎬 MovieFlix — Netflix-Style Movie Recommender (Streamlit + ML)

A full, self-contained movie recommendation web app built with **Streamlit**,
styled like Netflix, with:

- 🔐 **Login / Sign Up** (SQLite-based user accounts)
- 🧠 **ML-based recommendations** — TF-IDF + cosine similarity over genres,
  plot, cast, director and keywords to find movies with a **similar genre
  or story**
- 🎞️ **Hero banner** for every movie with backdrop image + an embedded,
  playable **YouTube trailer**
- ⭐ **Ratings** (TMDB rating shown automatically + your own personal rating,
  saved per user)
- 📺 **OTT platform availability** ("Available on Netflix / Prime Video /
  Hulu ...") via TMDB's watch-provider data
- 📑 Genre rows on the home page, just like Netflix's "Browse" experience
- ❤️ Personal watchlist saved per user

---

## 1. Project structure

```
movie_recommender/
├── app.py                  # Main Streamlit app (UI + routing)
├── database.py             # SQLite: users, ratings, watchlist
├── recommender.py           # ML recommendation engine (TF-IDF + cosine similarity)
├── tmdb_api.py             # TMDB API wrapper (posters, trailers, ratings, OTT)
├── build_dataset.py         # Script that generated data/movies.csv
├── data/
│   └── movies.csv          # ~128 movies with genres/overview/cast/keywords
├── requirements.txt
├── .streamlit/
│   ├── config.toml          # Netflix-style dark theme
│   └── secrets.toml.example # Template for your TMDB API key
└── README.md
```

---

## 2. Setup

### Step 1 — Install Python dependencies

```bash
cd movie_recommender
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Step 2 — Get a free TMDB API key (recommended)

The ML recommendations work **out of the box** with no API key, using
the local dataset. But to get **posters, trailers, live ratings, and OTT
availability**, you need a free key from The Movie Database:

1. Create a free account at https://www.themoviedb.org/
2. Go to **Settings → API → Create → Developer**, fill the short form
3. Copy your **API Key (v3 auth)**

Then create the secrets file:

```bash
cp .streamlit/secrets.toml.example .streamlit/secrets.toml
```

Open `.streamlit/secrets.toml` and paste your key:

```toml
TMDB_API_KEY = "your_real_key_here"
```

> Without this key, the app will still run — search and "More Like This"
> recommendations work — but posters/trailers/ratings/OTT badges will show
> placeholders.

### Step 3 — Run the app

```bash
streamlit run app.py
```

Open the URL Streamlit prints (usually http://localhost:8501).

---

## 3. How to use it

1. **Sign Up** for an account on the first screen (stored locally in
   `users.db`, a SQLite file created automatically).
2. **Log In**.
3. On the **Home** tab, browse movies organized into genre rows (Action,
   Comedy, Drama, Sci-Fi, etc.) — click **View** on any poster.
4. On the **Search** tab, type a movie title. You'll get:
   - A hero banner with backdrop, overview, TMDB rating, and OTT platforms
   - A "▶ Play Trailer" toggle that embeds the YouTube trailer right there
   - A star-rating control to save **your** rating
   - An "Add to Watchlist" button
   - A **"More Like This"** row — movies with similar genre/story, computed
     by the ML model
5. The **Watchlist** tab shows everything you've saved, plus a list of your
   personal ratings.

---

## 4. How the ML recommendation engine works (`recommender.py`)

For each movie, a combined "tags" string is built from:

```
genres (x3) + keywords (x2) + director (x2) + cast (x2) + overview
```

This text is converted into vectors using **TF-IDF**
(`TfidfVectorizer` from scikit-learn), and **cosine similarity** is
computed between every pair of movies. When you search for a movie, the
app returns the movies with the highest similarity score — i.e. movies
that share genres, themes, cast/crew, or plot elements.

This is a classic **content-based filtering** approach. You can swap it
later for **collaborative filtering** (using the ratings stored in
`database.py`'s `ratings` table) if you want recommendations based on
"users who liked this also liked...".

---

## 5. Extending the project

- **Bigger dataset**: Replace `data/movies.csv` with a larger dataset (e.g.
  the TMDB 5000 Movies dataset from Kaggle) — just keep the columns
  `title, genres, overview, director, cast, keywords`.
- **Better security**: Passwords are hashed with SHA-256 + a static salt for
  simplicity. For production, switch to `bcrypt` or `argon2` with a random
  per-user salt (e.g. via the `passlib` library).
- **Collaborative filtering**: Use the `ratings` table (per-user ratings) to
  build a user-item matrix and apply matrix factorization (e.g. `surprise`
  or `implicit` libraries) for "users like you also enjoyed..." style
  recommendations.
- **Region-specific OTT**: `tmdb_api.get_watch_providers()` accepts a
  `region` code (default `"US"`). Change it (e.g. `"IN"`, `"GB"`) to show
  OTT platforms relevant to your country.
- **Deploy**: Push this folder to GitHub and deploy free on
  [Streamlit Community Cloud](https://streamlit.io/cloud) — just add your
  `TMDB_API_KEY` under the app's "Secrets" settings.

---

## 6. Notes & limits

- This is a learning/demo project, not production-hardened. Don't reuse
  the SQLite password hashing scheme for a real-world product with
  sensitive data.
- TMDB API has rate limits on the free tier; results are cached for 1 hour
  (`@st.cache_data(ttl=3600)`) to avoid hitting them during normal use.
- The OTT availability data comes from TMDB's JustWatch-sourced
  `watch/providers` endpoint and may not be 100% complete or accurate for
  every region.

Enjoy building on top of this — you have full access to every file,
modify anything you like! 🍿
