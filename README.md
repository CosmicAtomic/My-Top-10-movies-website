# My Top 10 Movies Website

A Flask web app that lets you curate and rank your personal top 10 movies list. Search for any movie using The Movie Database (TMDB) API, add it to your list, rate it, and write a review.

## Features

- Search for movies by title using the TMDB API
- Add movies with auto-filled details (poster, description, release year)
- Rate and review each movie
- Automatic ranking based on your ratings
- Delete movies from your list
- Clean, responsive UI powered by Bootstrap 5

## Tech Stack

- **Backend:** Python, Flask
- **Database:** SQLite via Flask-SQLAlchemy
- **Forms:** Flask-WTF, WTForms
- **Styling:** Bootstrap 5 (bootstrap-flask)
- **API:** [The Movie Database (TMDB)](https://www.themoviedb.org/)

## Getting Started

### Prerequisites

- Python 3.x
- A TMDB API account — get a free access token at [themoviedb.org](https://www.themoviedb.org/)

### Installation

1. Clone the repository:
   ```
   git clone https://github.com/CosmicAtomic/My-Top-10-movies-website.git
   cd My-Top-10-movies-website
   ```

2. Create and activate a virtual environment:
   ```
   python -m venv venv
   source venv/Scripts/activate  # Windows
   source venv/bin/activate       # Mac/Linux
   ```

3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the project root:
   ```
   MOVIEDB_ACCESS_TOKEN=your_tmdb_access_token_here
   secret_key=your_flask_secret_key_here
   ```

5. Run the app:
   ```
   python main.py
   ```

6. Open your browser and go to `http://127.0.0.1:5000`

## Usage

- Click **Add Movie** to search for a film
- Select the correct movie from the search results
- Rate it and write a review
- Your list is automatically re-ranked based on ratings
- Use the edit or delete buttons to manage your list
