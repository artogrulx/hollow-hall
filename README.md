# HOLLOW HALL

A single-file, first-person 3D horror game in pure WebGL (no libraries, no downloaded assets). Every texture is baked on your graphics card and every body is sculpted in code when the page loads. It plays on computers and phones. Find every key in a huge procedural maze and reach the door.

**Monsters:** Weepers (move only when unseen) · Hunters (hear you run, lunge) · Lurkers (advance while your light is off) · Crawlers (fast stop-go skitterers) · the Hanged (asleep on the ceiling). Each has its own jumpscare, positional audio, and scripted scares keep you on edge.

**Controls**
- Keyboard/mouse: WASD, mouse look (click to lock), Shift run, Space hold breath, F flashlight
- Controller (standard mapping): sticks, R2 run, L2 hold breath, X/R1 light, Start pause. Rumble via the Gamepad API.
- DualSense adaptive triggers + lightbar: click "Connect DualSense" (WebHID, Chrome/Edge; USB or Bluetooth). R2 gets heavier as stamina drains, L2 tightens as monsters close in. Experimental: untested on real hardware.
- Microphone (optional): your voice and breath are noise that monsters hear. Processed locally, never recorded or sent anywhere.
- 5.1 surround: pick "5.1 surround" in Sound (your OS must expose a 5.1 output; the game warns and falls back to stereo otherwise). Monsters are panned across front/center/rear speakers with their own positions, the Hunter's growl feeds the subwoofer, and "Test 5.1 speakers" walks through each channel.
- Speakers/audio: pick the output device (speakers, headphones, the DualSense speaker), switch between 3D spatial (HRTF) headphone sound and plain stereo for speakers, and set volume. If a DualSense is plugged in over USB its speaker is auto-detected and plays heartbeats, stingers and scares in your hands.
- Live panel on the start screen: shows the latest release, its changelog (built from commit messages) and recent versions. It re-checks the server every 2 minutes (using ETags, so it is cheap), has a "Check now" button, and applies new game data live on the menu or on your next run. If a new build of the game itself is deployed, the menu shows a countdown and reloads automatically; it never interrupts a run.
- Download buttons on the start screen: "Download vX (.zip)" always links to the newest release, and "Save offline copy (.html)" saves a single file that plays without the server.
- Real-time flashlight shadows (shadow mapping): props, beams and monsters block the beam and cast moving shadows. High uses a 1024 map, Medium 512, Low turns shadows off.
- Every release now also attaches the standalone game as `hollow-hall-vX.Y.Z.html` next to the zip.
- Co-op multiplayer (up to 4, peer-to-peer over WebRTC, no game server): on the start screen open Multiplayer, one player picks "Host a game" and sends the invite code, friends pick "Join a game", paste it and send the reply code back, then the host presses Start game. Everyone shares the maze, keys and monsters; monsters hunt whoever is closest; caught players spectate; the team wins if anyone escapes. Uses a public STUN server (stun.l.google.com) to find a path between players; very strict networks may not connect.
- In-game text chat for co-op: press T or Enter during a multiplayer game (or type in the lobby) to talk to your team. Messages fade after a few seconds.
- Frozen monsters (a Weeper you are watching, a Crawler between bursts, a Lurker while your light is on) are harmless and solid: you bump into them instead of dying.
- Visual overhaul (v6): smooth organic models (ellipsoid, cylinder and cone meshes) for every monster, teammate, key, battery, barrel, pipe, lamp, bone and skull; candles with flickering real light; distance fog, light shafts from the flashlight and film-style colour grading; a proper hand and flashlight.
- Bottles (v6.1): press G (gamepad B/Circle, touch THROW) to throw a bottle. Hunters and Crawlers that are not chasing you walk over to investigate the crash, so you can steer them away. You start with 4 and gain one per key. Near misses count as close calls, and the end screen shows a score and a rank (S to C).
- Lockers and open rooms (v6.2): about a dozen lockers line the walls. Press E (gamepad Triangle/Y, touch HIDE) next to one to climb in: monsters cannot see or hear you, but a Hunter or Crawler that lingers right outside for a few seconds will find you. Mazes now also contain large open rooms.
- The Hanged (v7): a pale thing hanging upside down from the ceiling on a chain. It stays still until you walk under it making any noise. Hold your breath (Space) to slip past, or throw a bottle to lure it. Once it drops it hunts like a Hunter.
- Flares (v7): find them around the maze and press R (gamepad L1, touch FLARE) to light one. Weepers within a few metres stay frozen and Lurkers will not cross the light. They burn for 30 seconds.
- Mimic lockers (v7): about one locker in ten is a trap. Opening it calls the nearest Hunter or Crawler to the door.
- Render upgrade (v7): edge anti-aliasing (FXAA), ambient occlusion from the maze layout (corners and wall edges are properly shaded).
- New renderer (v8): baked brick, plaster, tin, wood, metal, stone and skin materials with physically based lighting, a flashlight with a real beam pattern, soft shadows, light bouncing off nearby walls, puddles, ground mist and HDR bloom. All five monsters, your hands and your teammates are new sculpted models. The hall itself is beside the start menu.
- Fairer ambushes (v8): the Hanged and mimic lockers now take a moment to recover before they can move or catch you. Mimic lockers show claw marks and fresh blood. A bottle now really does draw the Hanged down and away.
- Phones and tablets (v8): the left thumb gets a stick that appears where you touch (push past the ring to run), the right thumb looks around, and LIGHT, BREATH, THROW, FLARE and HIDE are buttons. Also vibration, pause, chat, full screen in landscape where the browser allows it, and a lighter graphics preset. On an iPhone use Share, Add to Home Screen for full screen. Tested in an emulated phone browser, not yet on real phones.
- Menus (v8.1): the start, pause and end screens are now one frosted-glass window in the style of Windows 11, with Home, How to play, Multiplayer and Settings pages, switches, sliders and a choice of accent color. On an upright phone the side menu moves to the bottom. The pause screen can quit a run. With a controller: d-pad moves, A or Cross selects, left and right change a value, the shoulder buttons switch page.
- Graphics: High/Medium/Low presets plus automatic resolution scaling that drops pixels when the frame rate sags and restores them when it recovers.
- Difficulty: Easy / Normal / Nightmare (monster speed, hearing, battery drain, scare frequency). Your best escape time is saved on this device.
- Atmosphere: cave reverb on all one-shot sounds, random drips, creaks and whispers, and a faint chime that quickens as you near a key.

## How the repo is used

- **Hosting / rendering:** Render serves the game as a static site, built from this repo via `render.yaml` and redeployed on every push to `main`.
- **Live data:** on load the game calls the GitHub API (`/releases/latest`) and reads the JSON block in the latest Release's notes (difficulty, news, messages, version). If that fails it falls back to `data/game-data.json`.
- **Releases:** edit `data/game-data.json`, commit, then push to `main`:

  ```bash
  # bump "version" in data/game-data.json, then:
  git commit -am "Release 1.1.0" && git push origin main
  ```

  `.github/workflows/release.yml` creates the Release, embeds the data, attaches a zip, and Render redeploys on the push. Players get the new data on their next page load, no game rebuild required.
