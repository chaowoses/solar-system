# Orbit Lab

Orbit simulation for the "find G by linearizing T(R)" lab. One star (M = 500 kg), one planet (m = 0.001 kg), real Newtonian gravity. The whole page is the space field; every control is inside it. Static site on Firebase Hosting, no server.

## Setup: put it on Firebase (plain-English guide)

Firebase gives you a free web address (like `your-project.web.app`). Google's own domains are usually **not** blocked by school filters the way game sites are, but FCPS filters can change, so check the link on a school device before relying on it. Only use it in ways your school's rules allow.

### One-time setup

1. **Get the code onto your computer.** Either:
   - on the GitHub page for this project, click the green **Code** button, then **Download ZIP**, and unzip it somewhere you can find it (like your Documents folder), **or**
   - if you have Git, run `git clone <this repo's URL>`.

   You should end up with a folder that contains `package.json`, `firebase.json` and a `public` folder.
2. **Install Node.js** (the "LTS" download) from nodejs.org. Accept all defaults.
3. **Open a terminal inside that folder.** You don't need VS Code, any of these works:
   - **Windows:** open the folder in File Explorer, click the address bar, type `cmd`, press Enter.
   - **Mac:** right-click the folder in Finder and choose **New Terminal at Folder** (or open Terminal, type `cd `, drag the folder into the window, press Enter).
   - **Any editor:** use its built-in terminal (in VS Code: Terminal > New Terminal).

   Every command below must be run from this folder, or it won't work.
4. **Make a Firebase project.** Go to console.firebase.google.com, sign in with a **personal** Google account (school accounts often have Firebase turned off), click **Add project**, give it a name, and finish the wizard. Analytics can be off.
5. **Log in** from the terminal: `npx firebase-tools login` (a browser window opens; approve it).
6. **Link the folder to your project:** `npx firebase-tools use --add`, pick your project, and give it any nickname (e.g. `default`).

### Publish (and re-publish after any change)

```bash
npm run deploy
```

When it finishes it prints a **Hosting URL** ending in `.web.app`. That's the link to share.

The free Spark plan is enough.

## The lab flow

1. Drag the planet to a spot. Drag the blue velocity handle (or out from the planet) to give it a velocity. The arrow is measured against circular-orbit speed: about 90 px sideways is a circle, shorter is an ellipse that dips closer to the star, longer is a bigger ellipse. It can't be pulled past 1.2x circular speed, so a release always makes an orbit and never flies off forever. With **no** velocity it falls straight into the star and crashes.
2. Press **Play** (or Space). The **timer** (3 decimals) counts simulated seconds (s); the **Simulation Speed** slider (0.25x to 5x) slows it down or speeds it up. At 1.0x the timer is the wall clock, and at any other speed it still reads true simulated seconds, so a period measured at any speed is the same number.
3. Pause when the planet has completed a lap and read T off the timer.
4. The path it traced stays on screen while paused; **Reset** (or moving the planet) clears it. The **Tape measure** button shows a separate tool with a handle at each end; drag the handles (or the line, to move the whole thing) to measure the major axis. It doesn't snap to anything; zoom for precision. r = half of the major axis. If the planet crashes into the star, an explosion marks the collision point until Reset.
5. **Reset** (or move the planet) and repeat at other sizes. Plot T² vs r³; the slope is `4π² / (500 G)`.
6. Students report their **Set** letter (shown in the top-right corner); the instructor looks up the actual G in the key below to compare it to their graph's slope.

The **Timer** panel can be dragged by its header, resized from its bottom-right corner, and put back in its corner with the reset button that appears (or by double-clicking the header).

## Launch velocity

The arrow scales with the zoom (it is a fixed length in the simulation, 90 px at the default zoom for a circular orbit). While you are placing the planet, the launch speed is printed on it (`v = 344.3 m/s`, or `v = 0.0 m/s` under the planet before any arrow is pulled). Note that for a circular orbit `v = sqrt(G M / r)`, so students can back out G from a circular launch if they measure r with the tape.

## Units

Everything uses SI units: distance and position in **meters (m)**, mass in **kilograms (kg)**, time in **seconds (s)**, speed in **m/s**. The star is M = 500 kg and the planet is m = 0.001 kg. The scale bar and tape measure read in m, the launch speed `v` reads in m/s, and the timer reads in s. G is given in the instructor key below, in the same units, so `T² = 4π² r³ / (G M)` works out with no conversions.

## Instructor key

| Set | G |
| --- | --- |
| A | 22000 |
| B | 24000 |
| C | 25500 |
| D | 27500 |
| E | 30000 |
| F | 32500 |
| G | 35000 |
| H | 37500 |
| I | 40500 |
| J | 44000 |
| K | 47500 |
| L | 51000 |
| M | 55500 |
| N | 59500 |
| O | 64500 |
| P | 69500 |
| Q | 75000 |
| R | 81000 |
| S | 87500 |
| T | 94500 |
| U | 102000 |
| V | 110500 |
| W | 119000 |
| X | 128500 |
| Y | 139000 |
| Z | 150000 |

The values live in `public/js/constant.js` (`G_KEY`). There is no PIN, `.env` or build step.

## How the letter works

- On first load each browser draws a random letter A-Z; each letter is a fixed G (none within 10% of 10000).
- It is kept in `localStorage` **encrypted** (AES-GCM, with a non-extractable key held in IndexedDB), so a reload gives the same letter. Clearing site data or using a private window draws a new one.
- Honest limit: there is no server and the key ships in the page's JavaScript, so a determined student could read it with devtools.

## Physics

Two-body Newtonian gravity, leapfrog integration with a step proportional to the local dynamical time `sqrt(r³/GM)`, so close passes of eccentric orbits stay accurate. `npm test` checks that:

- a planet with no velocity crashes in the free-fall time,
- orbit periods match `T = 2π sqrt(a³/GM)` (a = semi-major axis) for circular and elliptical orbits across the whole range of G and r.

## Test it

```bash
npm test        # letter key, physics checks
npm run dev     # http://localhost:5000
```

Open a private window to act as a second student with a different letter.
