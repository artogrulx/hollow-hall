# HOLLOW HALL

A single-file HTML horror game. Find every key in a dark, shifting maze and reach the door — but **the thing in the halls only moves when you aren't looking at it.** Keep your light on it, and don't let the battery die.

Controls: WASD/arrows to move, mouse to aim the flashlight, F toggles the light. Headphones recommended (all audio is synthesised).

## How the repo is used

- **Hosting / rendering:** GitHub Pages serves `index.html` (workflow: `.github/workflows/pages.yml`).
- **Live data:** on load the game calls the GitHub API (`/releases/latest`) and reads the JSON block in the latest Release's notes (difficulty, news, messages, version). If that fails it falls back to `data/game-data.json`.
- **Releases:** edit `data/game-data.json`, commit, then push to `main`:

  ```bash
  # bump "version" in data/game-data.json, then:
  git commit -am "Release 1.1.0" && git push origin main
  ```

  `.github/workflows/release.yml` creates the Release, embeds the data, attaches a zip, and Pages redeploys. Players get the new data on their next page load, no game rebuild required.
