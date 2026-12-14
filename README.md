# MARVELVERSE

An unofficial, fan-made Marvel universe experience. Not affiliated with Marvel or Disney. Character and film properties belong to their respective owners. Hero, team, and cosmic artwork are original AI-generated imagery.

## Run locally

From this folder, run `python3 -m http.server 8000` and open http://localhost:8000. No build step or backend is required. Watchlist and quiz scores are stored in your browser's localStorage.

## Deploy on Render

Create a **Static Site**, connect your repository, leave the build command empty and set the publish directory to `.`. Deploy. The app uses hash-based navigation, so no rewrite rules are necessary.

## Content and artwork

Data and replaceable image paths are centralized at the top of `app.js`. Poster imagery is requested from TMDB's image CDN; a local original artwork fallback prevents broken image icons if the remote service is unavailable. The site does not use a paid API. The timeline is curated and approximate, and arena scores are fan estimates.

## Cinematic intro

The opening plays `assets/intro.mp4`, made from the user-supplied screen recording. If the browser blocks autoplay with sound, visitors press Play. They can always skip it, and replay it from the header or Settings. To change the intro, replace that file.
