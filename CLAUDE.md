# Typing Game: guide for AI edits

A typing game in the browser. Alien ships fire letters; the player types each one before it lands. React, Three.js (through React Three Fiber) and Vite. No server, no environment variables.

## Where things are

- `src/App.tsx`: the whole game. State, entities, the frame loop, keyboard input and the screens.
- `src/ui/ui.css`: the start screen, the HUD and the game-over screen.
- `index.html`: the title, description, share image and structured data. `public/`: favicon, robots, sitemap and share image.

## How it works

- **Game state is the mutable `game` object, not React state**, so that sixty frames a second do not mean sixty renders. Change it, then call `triggerUpdate`.
- `game.phase` is `menu`, `playing` or `gameover`. `resetGame()` starts a run: a new field in `game` must be reset there too.
- **Difficulty is a few small functions** near the top: `CHAR_POOLS` and `getPool` (which letters), `getFireRate`, `getMaxLetters`, `getShipCount`, `WAVE_ACTIVE_DURATION` and `WAVE_BREAK_DURATION`. Tune the game there.
- Letters are case sensitive. The nearest matching letter is the one hit.
- It needs a keyboard. There are no touch controls.

## After an edit

- `npm run build` checks types and builds. Play a run to the game-over screen.
- Text on the start and game-over screens must fit a phone: sizes use `clamp()`.
- The address in `index.html`, `public/robots.txt` and `public/sitemap.xml` is the demo's. Replace it with the owner's.
- Deploying is in `docs/deploy.md`.
