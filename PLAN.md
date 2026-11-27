# Ohmscape: Project Plan

**Updated:** 26 November 2026 (revised after the fork and repos were set up)
**Name:** Ohmscape (*ohm* + *landscape*: electronics living in a world)
**Tagline idea:** *See your circuit live in the world.*
**Type:** Public, open-source hobby / portfolio project, built with AI coding help

---

## 1. The idea in one paragraph

Online circuit tools (Wokwi, Cirkit Designer, Velxio, Tinkercad) let you **build** an Arduino project. **Ohmscape** is different. They don't let you see it **being used**. This project adds a **virtual world** around the device: a room with a person who walks around, light that changes through the day, and humidity that rises and falls. The sensors read from the world, and the device's outputs change the world. The room is filled with **interactive objects** (a person, a kettle, a window, a light switch) that you can poke, drag, or script, and you watch in **real time** whether your project does its job, e.g. "Does my smart room turn the light on when someone walks in at night?" or "Does the fan kick in when the kettle steams up the room?"

---

## 2. Decisions already made

| Decision | Why |
|---|---|
| **Build on top of Velxio** (fork it) | Velxio already has the circuit editor, parts, Arduino simulation, and code compiling. We only build the new part: the world. |
| **Project is public, licensed AGPL** | Velxio is dual-licensed: AGPLv3 (free) or a paid commercial license for closed-source use. We use the AGPL option, so our code must be public too. That's fine; this is a portfolio project. Keep Velxio's `COMMERCIAL_LICENSE.md` as-is; it describes Velxio's terms, not ours. |
| **Two repos** | [`JMT-24/Ohmscape`](https://github.com/JMT-24/Ohmscape) is the code (the Velxio fork). [`JMT-24/Ohmscape-Plan`](https://github.com/JMT-24/Ohmscape-Plan) holds this plan. See section 9. |
| **No AI features in the first version** | Focus. The new idea is the world, not AI. AI can be added later (e.g., an MCP server). |
| **2D world first, 3D later** | A flat room seen from above gives most of the value for a fraction of the work. |
| **Arduino Uno first** | Simplest and best-supported board. Other boards later. |
| **Real time only, no time-lapse** (decided 27 Nov 2026) | The Arduino emulator tops out at about 1.5× real time on this PC (measured; see `docs/ARCHITECTURE_NOTES.md` section 7). Faking a faster clock would make timing wrong, and making the emulator faster is a big job with no budget. Instead, the world uses **interactive objects** that act in real seconds. |
| **Simple rules, not real physics** | "Fan on → humidity drops a bit each second" is enough. No airflow or heat-spread math. |
| **Name: Ohmscape** | Checked on 26 Nov 2026: no software product or trademark found with this name. Only two art projects and a UK company dissolved in 2018. (Basic web check, not legal advice.) |

---

## 3. What "environment simulation" means here

### The two-way loop (the core idea)

```text
        ┌────────────── WORLD ──────────────┐
        │  room, person, sun, humidity, ... │
        └───────┬───────────────────▲───────┘
   sensors read │                   │ outputs change
   the world    ▼                   │ the world
        ┌───────────────────────────┴───────┐
        │   DEVICE (Arduino + parts + code) │
        └───────────────────────────────────┘
```

- **World → device:** a person walks in front of the motion sensor (PIR), so it triggers. The sun goes down, so the light sensor reading drops.
- **Device → world:** the fan turns on, so room humidity goes down. The lamp turns on, so the room gets brighter.
- **Interactive objects:** the user (or a simple script) makes things happen: drag the person, switch on the kettle, open the window, set the time of day.

### Example demo ("smart room")
- At night, when a person walks into the room, the lamp turns on.
- When humidity goes above 70%, the fan turns on until the room dries out.
- The person can be dragged around, or follow a scripted path.

---

## 4. How it fits into Velxio

### In simple words
Velxio already knows how to run Arduino code and make parts (LEDs, sensors) react. We add a **world engine** next to it, plus two small connectors:
- a **sensor bridge** that tells each sensor what the world looks like, and
- an **output bridge** that tells the world what the device's outputs are doing.

### Diagram

```text
 ┌────────────────────┐   sensor bridge    ┌─────────────────────────┐
 │                    │ ─────────────────► │  Velxio                 │
 │   World engine     │                    │  - Arduino simulation   │
 │   (new code)       │ ◄───────────────── │  - part behaviors       │
 │                    │   output bridge    │  - circuit editor       │
 └─────────┬──────────┘                    └─────────────────────────┘
           │
           ▼
 ┌────────────────────┐
 │  World view (new)  │  2D canvas: room, person, lamp, fan, sensors
 └────────────────────┘
```

### Where to plug in (to verify in the code)
Velxio's docs mention a **`PartSimulationRegistry`**, where parts have "simulation behaviors" that connect the part graphics to the Arduino simulation. **Confirmed it exists:** `frontend/src/simulation/parts/PartSimulationRegistry.ts`. It's used by `simulation/parts/ActiveParts.ts`, `components/simulator/SimulatorCanvas.tsx`, and others. That is probably where the sensor bridge and output bridge connect. **Still to do: read how it works** (see section 10).

### Keep our code separate
Put all new code in its own folder/module (e.g., `frontend/src/environment/`) and change Velxio's own files as little as possible. That makes it easier to pull in Velxio's future updates.

---

## 5. The world model (simple version)

### The room
- A rectangle with a size in meters (e.g., 5 m × 4 m).
- **Room-wide values** (one number each for the whole room in v1):
  - `temperatureC`
  - `humidityPercent`
  - `lightLux` (from the sun + lamps)
- Outside conditions that the room slowly drifts toward (outside temperature and humidity, and sunlight based on time of day).

### Objects in the room
| Object | What it does |
|---|---|
| **Person** | Has a position. Can be dragged, or follow a path of points with timings. |
| **Window** | Lets sunlight in; links the room to outside humidity/temperature. |
| **Lamp** (device output) | Adds light when on. |
| **Fan** (device output) | Lowers humidity (and a little temperature) when on. |
| **Humidity source** (e.g., kettle, shower) | Raises humidity when active. Can be scheduled. |
| **Sensors** (device parts) | Have a position and a direction in the room. |
| **Time of day** (a control, not a clock) | A slider or presets (morning / noon / evening / night) that set the sunlight. It does not tick forward on its own. |

### Behavioural objects
Each object has a small **behaviour**: what it does by itself, and how you can interact with it.
- **Interact:** click to toggle (kettle on/off, window open/closed), drag to move (person).
- **Behave:** simple rules in real seconds, e.g. "kettle on → humidity rises for 60 s, then it switches itself off", or "person walks a path of points, 1 m per second".
- **React to the device:** lamp and fan follow the Arduino's output pins.

New objects should be easy to add: one file per object type, following the same small pattern.

### Simple update rules (run every "tick", e.g., 10 times per second)
Each tick, values change a little:

```text
humidity += (humidity sources) − (fan effect if fan on) + (drift toward outside humidity)
light     = (sunlight by time of day through window) + (lamps that are on)
```

The exact numbers are tuning values in a config file, not real physics. **Tune them so changes show up in seconds, not hours.** A real room takes ages to dry out; ours should react within about 10–60 s so a demo is watchable in real time.

### Sensor rules
| Sensor | Reads from the world |
|---|---|
| **PIR (motion)** | HIGH if the person is inside its cone (range + angle) and moving; stays HIGH for a hold time |
| **DHT22 (temp/humidity)** | Room temperature and humidity, plus small random noise |
| **Photoresistor / LDR (light)** | Room light level, turned into an analog voltage |
| **HC-SR04 (distance)** *(later)* | Distance to the nearest object straight ahead of it |

### Output rules
| Output | Changes the world |
|---|---|
| LED / lamp | Adds light |
| Fan (motor or relay) | Lowers humidity |
| Buzzer | Shows a "sound" icon in the room (and maybe makes the person react later) |
| Servo *(later)* | Opens/closes a door or window |

---

## 6. Time: real time only

- The world and the Arduino both run at **normal speed**. One real second = one world second = one Arduino second, so `delay()` and `millis()` stay correct.
- The world can be **paused and resumed** together with the simulation (Velxio's Run/Stop).
- **Time of day is a setting, not a clock.** You set "21:00" and the room is dark; it doesn't tick forward.

### Why no time-lapse (tested in Phase 0)
The emulator runs at only about **1.3–1.7× real time** on this PC (measured; see `docs/ARCHITECTURE_NOTES.md` section 7). Speeding up only the world would make the Arduino's timers wrong. Making the emulator faster (for example, skipping the waiting inside `delay()`, as some game emulators do) is possible but a big job. **Parked** under "Later ideas".

---

## 7. MVP (first version) scope

### In
- Arduino Uno
- Sensors: PIR, DHT22, photoresistor
- Outputs: LED/lamp, fan, buzzer
- One 2D room with a window and outside conditions
- A person: draggable, plus a simple scripted path
- Behavioural objects: kettle (humidity source), window (open/closed), time-of-day control
- World pauses/resumes with the simulation (real time only)
- The "smart room" demo project, ready to open

### Out (for now)
- 3D view
- AI features
- Accounts, tutorials, lessons
- Component damage / "burnt LED" modeling
- Multiple rooms, outdoor scenes
- Other boards (ESP32, Pico); Velxio supports them, but stay focused

---

## 8. Roadmap

Sizes are rough guesses for part-time solo work with AI coding help: **S** = a few days, **M** = 1–3 weeks.

**Status (27 Nov 2026):** Phase 0 is done (apart from two optional bits). **Next: Phase 1.**

### Phase 0: Get to know Velxio (S) ✅
- Use velxio.dev and build a small PIR + LED project. *(optional, user)*
- ✅ Fork the repo on GitHub and run it locally (manual setup, section 10).
- Make a tiny visible change. *(optional, folds into Phase 1)*
- ✅ Map the codebase: where parts are defined, where part behaviors live, how sensor values are set.
- ✅ Test how fast the Arduino emulation can run: about 1.3–1.7×, so we chose real time only (section 6).
- ✅ Write findings to `docs/ARCHITECTURE_NOTES.md`.

**Can I do this?**
- [ ] Use Git and GitHub (clone, branch, commit, push)
- [ ] Run a project with Docker
- [ ] Read an unfamiliar codebase with AI help

### Phase 1: Sensor bridge with a slider (S)
- Make one sensor (DHT22 humidity) read its value from our own code instead of a fixed setting.
- Control that value with a simple slider. This proves the plug-in point works.
- Steps:
  1. Create `frontend/src/environment/`.
  2. `bridges/sensorBridge.ts`: on Run, send our humidity value to every `dht22` via `dispatchSensorUpdate` (notes section 4).
  3. A minimal World panel with one slider, added next to the Serial Monitor in `EditorPage.tsx`. This is the only Velxio edit.
  4. Test: a DHT22 sketch prints humidity on the Serial Monitor, and it follows our slider.

**Can I do this?**
- [ ] Basic React (components, state)
- [ ] Following data through someone else's code

### Phase 2: The 2D room + person + PIR (M)
- A 2D canvas next to (or below) the circuit editor: room, window, draggable person.
- Place the PIR in the room with a visible cone.
- PIR triggers when the person is inside the cone.

**Can I do this?**
- [ ] Drawing on an HTML canvas or SVG
- [ ] Mouse drag handling
- [ ] Simple geometry (distance, angle between two points)

### Phase 3: Close the loop (M)
- World engine with tick updates: humidity, light, outside drift.
- First behavioural objects: kettle (click → humidity rises), window (open/closed), time-of-day control.
- Output bridge: lamp and fan states change the world.
- DHT22 and photoresistor read from the world.
- 🎯 **Milestone: the smart room demo works end to end.**

**Can I do this?**
- [ ] A game-style update loop (`requestAnimationFrame` or timers)
- [ ] Keeping state in sync between two systems

### Phase 4: More objects + scenarios (S–M)
- More behavioural objects (e.g., light switch, door, shower).
- Scenario files (JSON) in real seconds: "time of day 21:00; person walks in after 5 s; kettle on after 20 s; …".
- Save/load the world together with the project.

**Can I do this?**
- [ ] Reading/writing JSON files
- [ ] Timers and simple event scripts

### Phase 5: Polish + share (S)
- README with the Ohmscape name/logo, screenshots/GIF, credit to Velxio, and a clear "how to run."
- Record a 1-minute demo video.
- Share it (Arduino communities, Reddit r/arduino, Facebook maker groups) and open an issue on Velxio to tell its creator.

### Later ideas (after the MVP)
- 3D view: assets made in Blender, exported as **glTF**, shown with **three.js / react-three-fiber**.
- More sensors/outputs: ultrasonic, servo door, soil moisture + plant, gas/smoke.
- Scenario library: smart room, plant waterer, parking sensor, burglar alarm.
- Guided challenges: "keep the room under 70% humidity while the kettle runs."
- **Time-lapse (parked):** skip the waiting inside the Arduino's `delay()` so the device can run faster than real time, the way some game emulators (Dolphin, mGBA) skip idle loops. Only worth it if someone wants a big technical challenge; see `docs/ARCHITECTURE_NOTES.md` section 7.
- AI via an MCP server (users bring their own AI).
- Contribute the environment feature back to Velxio itself.

---

## 9. Open-source housekeeping

- Keep Velxio's `LICENSE` file (AGPL). Our project uses the same license.
- README must say: "Ohmscape is built on [Velxio](https://github.com/davidmonterocrespo24/velxio)."
- Change the app's visible name/title to Ohmscape, but **keep Velxio's copyright notices** in the code and license.
- **Mark every Velxio file we change** (AGPL section 5 asks for a "prominent notice" of changes and a date). Add one comment line at the top, e.g. `// Modified by Ohmscape, 2026-11: added World panel`. Our own new files in `frontend/src/environment/` don't need this.
- Pushing to our fork is fine and doesn't affect Velxio. No commercial license is needed, because we stay open source under AGPL.
- Do our work on the **`environment`** branch, not directly on `master`.

### Repo setup (done 26 Nov 2026)

| Thing | Where |
|---|---|
| Code (the Velxio fork) | https://github.com/JMT-24/Ohmscape, cloned into `C:\JMT MOVING\Codes\Ohmscape` |
| This plan | https://github.com/JMT-24/Ohmscape-Plan |
| Git remote `origin` | our fork (`JMT-24/Ohmscape`) |
| Git remote `upstream` | Velxio (`davidmonterocrespo24/velxio`), used to pull in its updates |
| Main branch | `master` (Velxio's name for it, not `main`). Keep it matching upstream. |
| Work branch | `environment`, made from `master`. Exists locally, not pushed yet. |

**About `PLAN.md`:** the file sits in the code folder so Claude Code can read it. Git is told to ignore it there (it's listed in `.git/info/exclude`), so it never ends up in the fork. After editing the plan, copy it to the Ohmscape-Plan repo and commit it there, or it isn't saved anywhere.

**Pulling in Velxio's updates later:**
```bash
git fetch upstream
git checkout master && git merge upstream/master && git push
git checkout environment && git merge master
```

---

## 10. First session checklist (for Claude Code)

- [x] Fork Velxio on GitHub as `JMT-24/Ohmscape` and connect it to this folder
- [x] Add the `upstream` remote and create the `environment` branch (section 9)
- [ ] Read Velxio's own `CLAUDE.md` (in the repo root) and its `docs/` folder first. They describe its conventions.
- [x] Follow the README's "Self-Hosting" section and run it locally; confirm a sample Arduino project runs (done 27 Nov 2026)
  - Used **Option C (manual setup)**: Arduino Uno runs in the browser, and the frontend reloads as soon as code changes. Installed: `arduino-cli` 1.6.0 (`winget install ArduinoSA.CLI`) + `arduino:avr` core 1.8.8. Python 3.14 and Node 24 work fine.
  - The `third-party/` folders listed in `.gitmodules` are **not needed**. The README says they're reference-only, and the libraries come from npm.
  - **How to run it** (two terminals; stop each with `Ctrl + C`):
    ```powershell
    # Terminal 1: backend (http://localhost:8001)
    cd "C:\JMT MOVING\Codes\Ohmscape\backend"
    .\venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8001

    # Terminal 2: frontend (http://localhost:5173)
    cd "C:\JMT MOVING\Codes\Ohmscape\frontend"
    npm run dev
    ```
  - Gotchas we hit:
    - `[WinError 2]` when compiling means the terminal can't find `arduino-cli`. Restart VS Code fully, or reload PATH in that terminal.
    - `EBUSY` during `npm install` means Windows had a file locked; just run it again.
- [x] Explore the codebase and write `docs/ARCHITECTURE_NOTES.md` covering (draft written 27 Nov 2026):
  - [x] Folder structure (frontend / backend) and what each part does
  - [x] How a part (e.g., PIR, DHT22, LED) is defined
  - [x] Where part behaviors live (`PartSimulationRegistry`, confirmed)
  - [x] How a sensor's value reaches the Arduino code (`SensorUpdateRegistry.dispatchSensorUpdate`)
  - [x] How an output pin change (e.g., LED on) is detected (`PinManager.onPinChange` / `onPwmChange`)
  - [x] How the simulation loop runs and how fast it can go (**measured about 1.3 to 1.7× max**, see notes section 7)
- [x] Propose exactly where the `environment/` module should plug in (notes section 8)
- [x] Time decision: **real time only**, no time-lapse (27 Nov 2026)
- [ ] **User reviews the notes** and decides: lamp/fan bound to Arduino pins for v1?
- [ ] Do **not** start building features until the notes are reviewed

---

## 11. Notes for Claude Code

- **The user is learning.** Explain things in simple words. Technical terms are OK, but say what they mean the first time.
- **Explain before big changes.** Before editing Velxio's core files, explain what will change and why, and ask first.
- **Keep new code isolated** in its own module so upstream updates stay easy to merge.
- **No AI features** in the MVP.
- **Small steps.** Get one thing working and visible before moving to the next.
- **Verify, don't assume.** Velxio's code may differ from this plan's guesses. Check the actual code and update the plan if needed.
- **Two sets of instructions.** Velxio's `CLAUDE.md` covers how Velxio's code works. This plan covers what Ohmscape builds. If they conflict, ask the user.
- **Plan changes go to Ohmscape-Plan.** `PLAN.md` isn't tracked in the code repo (section 9). After changing it, remind the user to commit it in the plan repo.

---

## 12. Simple glossary

| Term | Meaning |
|---|---|
| **Fork** | Your own copy of someone else's project on GitHub |
| **Upstream** | The original project you forked from |
| **AGPL** | A license that says: if you build on this code, your code must be public too |
| **PIR sensor** | Motion sensor that detects body heat moving |
| **DHT22** | Temperature + humidity sensor |
| **Photoresistor / LDR** | Light sensor whose resistance changes with light |
| **Tick** | One small step of the world update loop |
| **Emulator** | Software that pretends to be the Arduino's chip and runs real Arduino code |
| **Scenario** | A saved script of world events (who walks where, when the kettle turns on) |
| **Behavioural object** | Something in the room with its own simple behaviour that you can interact with (kettle, window, person) |
| **glTF** | A standard 3D model file format for the web |
| **MCP server** | A way to let AI assistants control an app through defined tools |
| **Remote** | A named link from your local folder to a repo on GitHub (`origin`, `upstream`) |
| **Branch** | A separate line of work in git, so changes don't touch `master` until you merge them |

---

## 13. Name housekeeping (user to-do)

- [ ] Open github.com/ohmscape. If it's a 404, create a GitHub organization named `ohmscape` to reserve it (optional).
- [ ] Check and buy a domain if wanted: ohmscape.dev / ohmscape.io / ohmscape.app (Namecheap, Porkbun, etc.)
- [ ] Optional: reserve the name on socials you'd use to share demos (X, Reddit, YouTube)

---

**North star:** *Don't just build the device. Watch it live in the world and see whether it does its job.* That's **Ohmscape**.
