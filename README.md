# My Top 10 Favourite Foods

A personal website ranking my top 10 favourite meals, with recipes, descriptions and photos (`files/`) for each dish. Built as a single-page static site.

## Tech

Plain HTML/CSS with photos, served by nginx in Docker.

## Run anywhere with Docker

```bash
docker compose up --build
# then open http://localhost:8093  (set APP_PORT in the environment to change the host port)
```

## Run without Docker

Open `index.html` in a browser (or serve the folder with any static file server, e.g. `python3 -m http.server`).

