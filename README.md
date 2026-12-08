<<<<<<< HEAD
# Movie Search

A responsive movie discovery app built with React and Vite. Browse popular movies, search for a title using The Movie Database (TMDB) API, and save favorites in your browser.

## Features

- Browse popular movies
- Search movies by title
- View movie posters and release years
- Add or remove movies from favorites
- Keep favorites between visits using local storage

## Tech Stack

- React 19
- React Router
- Vite
- Oxlint
- The Movie Database (TMDB) API

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
cd frontend
npm install
npm run dev
```

Open the local URL shown by Vite, usually `http://localhost:5173`.

## Available Scripts

Run these commands from the `frontend` directory:

```bash
npm run dev      # Start the development server
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Run Oxlint
```

## Project Structure

```text
frontend/
├── src/
│   ├── components/   # Navigation and movie card components
│   ├── contexts/     # Shared favorites state
│   ├── css/          # Application styles
│   ├── pages/        # Home and favorites pages
│   └── services/     # TMDB API requests
├── public/           # Public assets
└── package.json
```

## API

The app uses TMDB's `/movie/popular` and `/search/movie` endpoints. API configuration is handled in `frontend/src/services/api.js`.

https://www.themoviedb.org/settings/api
=======
api: https://www.themoviedb.org/settings/api
>>>>>>> fb40018e693ed71327d0a8719bdde61130bc1526
