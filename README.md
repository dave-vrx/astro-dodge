# Astro Dodge

Steer your ship through an endless asteroid field. Survive as long as you can with three shields.

A small, responsive browser game built with plain HTML, CSS and JavaScript. No account or install is needed to play.

## Play

Open [https://dave-vrx.github.io/astro-dodge/](https://dave-vrx.github.io/astro-dodge/) after GitHub Pages finishes its first deployment.

## Leaderboard

Scores are sent to the free, anonymous MantleDB JSON API from the browser. The database namespace is public and unclaimed so no signup or key is needed. That also means score submissions are not verified and can be altered by anyone; this is a casual arcade leaderboard, not an anti-cheat system. The client keeps a local fallback if the online service is unavailable. The service documents request and storage limits, so this is intended for small hobby traffic.

## Deploy

The included GitHub Actions workflow publishes the repository root to GitHub Pages on each push to main. In repository settings, set Pages source to **GitHub Actions** if it is not selected automatically.

## Controls

Arrow keys or A / D to steer.
