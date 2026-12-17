# Typing Game

[![Typing Game](public/screenshot.jpg)](https://typing-game.gallop.software)

Alien ships fire letters at you, and the only way to stop them is to type. A 3D arcade game for the browser that begins on the home row and ends in a hurry.

**Demo:** [typing-game.gallop.software](https://typing-game.gallop.software)  
**Repository:** [github.com/gallop-software/typing-game](https://github.com/gallop-software/typing-game)  
**Category:** 3D Typing Game  
**Type:** Game  
**Stack:** React, Three.js  
**Style:** Dark, Playful  
**Industry:** Education, Entertainment  
**License:** MIT

## Why Typing Game

Typing practice is dull until something is flying at your face. Each ship fires a letter, the letter comes straight at you, and the right key blows it up. Miss ten and it is over.

It is also a real lesson. The first waves use only the home row. The rest of the alphabet comes next, then capitals, and every few waves there are more ships firing faster.

> Learn the keys before the aliens do.

## How it plays

- **Type to fire**: the right key destroys the nearest matching letter
- **Case counts**: a small a and a capital A are different targets
- **Ten shields**: every letter that gets through costs one
- **Combos**: each hit in a row is worth more than the last
- **Waves**: twelve seconds of fire, a short breath, then a harder wave
- **A planet to bring down**: every tenth hit damages the enemy's planet, and ten of those destroy it
- **Your result**: score, best combo, words a minute, time and letters hit

## Features

- **A finished game**: start screen, play, game over and play again, ready to put online
- **Real 3D**: ships, lasers, explosions and a ringed planet, drawn in code with no models to buy
- **Difficulty in one place**: the letters, the speed and the number of ships are a few short lines
- **Built to be found**: title, description, share picture and structured data on the page
- **Made for AI**: notes in the project tell Gallop where each part of the game is
- **Nothing to run**: no server, no database and no accounts

It is played on a keyboard, so it suits computers and tablets with one attached. It has no touch controls.

## Make it yours with AI

Open the project in [Gallop](https://gallop.software) and say what you want. Start here:

```prompt
Turn this into a game for my second grade class. Use short words in place of single
letters, make it slower, and replace the aliens with friendly balloons.
```

```prompt
Add sound: a laser when I hit a letter, a thud when a shield goes, and quiet music
on the start screen. Add a button to turn it off.
```

```prompt
Remember the best ten scores on this computer and show them on the game over screen.
```

```prompt
Show an on-screen keyboard on phones and tablets so it can be played by touch.
```

## Get started

1. [Download Gallop](https://gallop.software/download), free for Mac and Windows
2. Open **Actions**, choose **Typing Game** and use the template
3. Start it, play a round, then tell Gallop what to change

When you are ready, ask Gallop to put it online. It is a set of plain files with no keys to set up. [The deployment guide](docs/deploy.md) covers every step.

## Technologies

### Frontend (Runtime)

A current, widely used stack, so any developer or AI can pick it up.

- **React** `19` - the screens and the score
- **Three.js** `0.183` - the 3D
- **React Three Fiber** `9.5` with Drei `10.7` - Three.js written as React
- **TypeScript** `5.9` - safer changes
- **Vite** `8` - the build

### Hosting

- **Cloudflare Workers** static assets, or any host for plain files

## License

MIT. Use it for your own project or for a client. See [LICENSE](LICENSE).

Made by [Gallop](https://gallop.software) and [Chris Baldelomar](https://github.com/webplantmedia).
