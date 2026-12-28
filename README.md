# Megishow

A movie discovery app that lets you browse popular films and search the TMDB catalog as you type.

**Live demo:** https://megishow.netlify.app

## Overview

Megishow is a single-page React app built with Vite and styled with Tailwind CSS 4. On load it shows the most popular movies, and a search box narrows the list to titles matching your query. Movie data and posters come from The Movie Database (TMDB) API.

## Features

- Popular movies list on load (TMDB discover endpoint sorted by popularity)
- Movie search by title, with a 500 ms debounce so requests are not sent on every keystroke
- Movie cards showing poster, title, rating, original language and release year
- Fallback poster image and "N/A" values when data is missing
- Loading spinner and error message states

## Tech stack

- [React 18](https://react.dev/)
- [Vite 6](https://vite.dev/)
- [Tailwind CSS 4](https://tailwindcss.com/) via `@tailwindcss/vite`
- [react-use](https://github.com/streamich/react-use) (`useDebounce`)
- ESLint 9 with React, React Hooks and React Refresh plugins
- [TMDB API](https://developer.themoviedb.org/) for movie data

## Getting started

### Prerequisites

- Node.js and npm
- A TMDB API read access token

### Install

```bash
npm install
```

### Environment variables

Create a `.env` file in the project root with:

```
VITE_API_KEY=
VITE_BASE_URL=
```

- `VITE_API_KEY`: your TMDB API read access token, sent as a Bearer token
- `VITE_BASE_URL`: the TMDB API base URL

### Run

```bash
npm run dev
```

### Build

```bash
npm run build
npm run preview   # serve the production build locally
```

### Lint

```bash
npm run lint
```

## Project structure

```
.
├── public/             Static images (hero, logo, icons, fallback poster)
├── src/
│   ├── components/
│   │   ├── MovieCard.jsx
│   │   ├── Search.jsx
│   │   └── Spinner.jsx
│   ├── App.jsx         Data fetching, debounce and page layout
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── vite.config.js
├── eslint.config.js
└── package.json
```

## Deployment

The app is deployed on Netlify at https://megishow.netlify.app. Set `VITE_API_KEY` and `VITE_BASE_URL` in the Netlify site environment variables. Build command: `npm run build`, publish directory: `dist`.

Note: Vite embeds `VITE_` variables into the client bundle, so the token is visible to anyone using the site.
