# 🎳⚽🦖🥊🎿🤸⛸️🍩👁️ המשחקייה של ב׳3 (The Marker Games)

The game roster is at `/` (index.html), with original artwork and links to every game.

Nine games designed by kids, drawn with markers, and brought to life. Every
game is a page of the same little kit: cel-shaded "marker on paper" rendering, one
keyboard or a touch pad, one or two players, and a headless test that drives it.

| Game | Page | The kid's rule |
|---|---|---|
| 🎳 **כדור באולינג בורח** (Bowling Escape) | `/bowling.html` | The world only moves when the ball moves. Every strike is worth ten, the crowd of monsters keeps growing the longer you roll, and the lane twists and turns forever. |
| ⚽ **פנדלים בנגיחה** (Header Penalties) | `/pendel.html` | Read the keeper's lean, head the lob into the corner he isn't. Five kicks a round; two players can take turns as keeper. |
| 🦖 **דינו במבוך** (Dino Maze) | `/dino.html` | Eat fifteen little dinos in an endless maze, dodge the dragon's flame, find the exit before the dragons get angry. |
| 🥊 **חתול ביער** (Punch Game) | `/punch.html` | Stretch-punch the whole forest, dash out of trouble, survive wave after wave. A second cat can join. |
| 🎿 **רוקרוק בשלג** (Kelpie Downhill) | `/ski.html` | Our real dog, as a 3D model, skis an endless mountain that gets harder zone by zone: follow the groomed lane through the gates (a streak multiplies them), grab the bones, jump the fallen logs, launch off kickers and spin. Three bones, and a golden one now and then. |
| 🤸 **קופצים מעל הרעים** (Jump Over the Bad Guys) | `/jump.html` | Pick one of three box characters, walk both ways and jump over the bad guys who want to eat you — flipping feet, head, feet, head. Climb the green towers; the cute one double-jumps, the scary one slams down with a roar, the regular one glides on its wing. Once in a while the monster king stomps in and blocks the way: dodge his hands, then climb his sleeping hand and arm and bounce off his head to get over him. A 2D canvas game, not three.js. |
| ⛸️ **מרדף על הקרח** (Ice Chase) | `/ice.html` | Skate away from the man with the lasso. Dodge the loop and the X-heart for 60 seconds. Grab a plus heart near the man to heal, or swap your ice gun for a flamethrower for ten seconds. |
| 🍩 **הטבח הזריז** (Rushing Cook) | `/cook.html` | Serve donuts while an alien burger chases the cat that swallowed your recipe. Stop the burger 20 times to win. You have 20 lives. Customers wait while you're home, but the burger can visit there too. |
| 👁️ **העיניים המפלצתיות** (Monster Eyes) | `/eyes.html` | Pick one of two box monsters and fight the monster eyes in the forest. An eye aims a dashed line at you, locks it into a red stripe, then fires its laser. Number 1 is really strong: her horns ram an eye so hard it flies off like a billiard ball and sends the eyes it hits flying too. Number 2 hypnotizes: a hypnotized eye changes sides and shoots its friends. A laser stops at the first eye in its way. Collect the gold glitter for a super. Five waves, a giant eye at the end, then a harder round. A 2D canvas game, not three.js. |

The drawings the games were built from are in [`drawings/`](drawings/README.md); the
one-page design sheets ("verb sheets") are in [`design/`](design/README.md).

## Run it

```bash
npm install
npm run dev
```

`npm run build` builds all pages into `dist/`. `npm run build:artifacts` builds each game
as a single self-contained HTML fragment in `artifacts/`, ready to publish (cross-links
then point at the published artifact URLs in `games.json`). `npm test` runs the headless
balance checks in Chrome.

`npm run test:site` checks the production roster, every game entry point, return
links and asset references after a build. The roster content lives in each game's
`lobby` field in `games.json` and is rendered to static HTML by Vite.

## Controls

- **One player:** arrows or WASD to move · **Space** = the action (shoot / head / punch) ·
  **Shift** = dash (punch game) · Enter or Space starts and restarts.
- **Rushing Cook:** arrows move, E makes or serves a donut, K fires, Q turns, Space shows the recipe, A goes home and B returns. Tap the scene or the actions on the page. Press Esc to pause. Switch English and Hebrew with the bookmark.
- **Monster Eyes:** arrows or WASD move, Space attacks (hold it to keep attacking), Shift dashes through a laser. A mouse click attacks towards the pointer. Esc or P pauses.
- **Two players** (penalties, punch): player 1 = arrows + Enter + right Shift, player 2 =
  WASD + Space + left Shift.
- **Touch:** drag on the left half of the screen to move, tap the buttons on the right.
- 🔊 in the corner mutes everything, and remembers.

## How it's built

- `games.json` — the one list of games: page, title, colour, published artifact URL. The
  Vite config, the "more games" links on every intro card and the artifact build all read
  it, so adding a game touches one file plus its own page and source.
- `src/kit/` — the shared engine:
  - `app.js` renderer, scene, lights, marker outlines (three's `OutlineEffect`) and the
    frame loop; `?sim` in the URL stops the loop so tests can step it by hand
  - `toon.js` cached cel materials, per-material outline tints, blob shadows, hull
    outlines for instanced props, hand-drawn textures, wobble
  - `input.js` one- or two-player keyboard maps, edge-triggered actions, touch pad
  - `hud.js` badges, the centre flash, overlays, manifest links, best scores, mute
  - `audio.js` beeps, noise bursts, a master mute and a tiny generative music box
  - `juice.js` hitstop, camera shake, floating score numbers, squash-and-stretch
- `src/characters/` — the punch game's fighters, each built from its drawing.
- `src/main.js`, `pendel.js`, `dino.js`, `punch.js` — one file per game; `src/track.js` is
  the bowling game's endless winding lane (straights and bends, lane coordinates, the
  brown edge-line ribbons).
- `src/jump.js` + `src/jump-art.js` — the jump game, a Canvas 2D side-scroller
  whose marker art (wobbly boxes, scribble fills, line boil, the pencil-scribble background) is
  drawn in code from the five `drawings/jump-game-*` pages; it uses the kit's HUD, input and audio
  but not `app.js`/three.js.
- `src/ice.js` + `src/ice-art.js` — the Canvas 2D ice chase. The rink follows marker strokes from
  `drawings/ice-chase.png`. See `design/ice.md` for the lasso timing and controls.
- `src/cook.js` + `src/cook/` — Rushing Cook's Canvas 2D notebook, room simulation and hand-drawn art. The game uses the shared audio kit, local fonts and the same simulation hook as the other games.
- `src/eyes.js` + `src/eyes-sim.js` + `src/eyes-art.js` — Monster Eyes, a Canvas 2D arena. The rules
  (waves, lasers, the ram's billiards, hypnosis, glitter) are a module with no DOM in it,
  `eyes-sim.js`: the page feeds it the controls and it hands back events, which `eyes.js` turns
  into sound, hitstop, shake and pen effects. `eyes-art.js` draws the page's own look in code —
  thin black pen, light green, gold glitter — from `drawings/eyes-monsters.webp`. See `design/eyes.md`.
- `src/ski.js` — the ski game; Babylon.js (`@babylonjs/core`) instead of three.js because the dog
  model (`src/assets/dog.glb`, see `design/ski.md`) was exported for Babylon, but it uses the kit's
  HUD, input, audio and `?sim` hook like every other page.
- `tests/` — Playwright specs that load each page with `?sim`, drive
  `window.__<game>.step(dt)` and assert the balance rules from the design sheets.

## Publish flow

`npm run build:artifacts -- <id>` writes `artifacts/<id>.html`; publish it with the
Artifact tool using the `artifact` URL from `games.json` to keep the same link.

🤖 Built with [Claude Code](https://claude.com/claude-code)
