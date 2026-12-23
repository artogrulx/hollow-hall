# HOLLOW HALL

A single-file, first-person 3D horror game in pure WebGL (no libraries, no assets). Find every key in a huge procedural maze and reach the door.

**Monsters:** Weepers (move only when unseen) · Hunters (hear you run, lunge) · Lurkers (advance while your light is off) · Crawlers (fast stop-go skitterers). Each has its own jumpscare, positional audio, and scripted scares keep you on edge.

**Controls**
- Keyboard/mouse: WASD, mouse look (click to lock), Shift run, Space hold breath, F flashlight
- Controller (standard mapping): sticks, R2 run, L2 hold breath, X/R1 light, Start pause. Rumble via the Gamepad API.
- DualSense adaptive triggers + lightbar: click "Connect DualSense" (WebHID, Chrome/Edge; USB or Bluetooth). R2 gets heavier as stamina drains, L2 tightens as monsters close in. Experimental: untested on real hardware.
- Microphone (optional): your voice and breath are noise that monsters hear. Processed locally, never recorded or sent anywhere.
- Speakers/audio: pick the output device (speakers, headphones, the DualSense speaker), switch between 3D spatial (HRTF) headphone sound and plain stereo for speakers, and set volume. If a DualSense is plugged in over USB its speaker is auto-detected and plays heartbeats, stingers and scares in your hands.
- Touch: virtual stick, drag to look, on-screen buttons.

## How the repo is used

- **Hosting / rendering:** Render serves the game as a static site, built from this repo via `render.yaml` and redeployed on every push to `main`.
- **Live data:** on load the game calls the GitHub API (`/releases/latest`) and reads the JSON block in the latest Release's notes (difficulty, news, messages, version). If that fails it falls back to `data/game-data.json`.
- **Releases:** edit `data/game-data.json`, commit, then push to `main`:

  ```bash
  # bump "version" in data/game-data.json, then:
  git commit -am "Release 1.1.0" && git push origin main
  ```

  `.github/workflows/release.yml` creates the Release, embeds the data, attaches a zip, and Render redeploys on the push. Players get the new data on their next page load, no game rebuild required.
