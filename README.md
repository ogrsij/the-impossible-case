# the-impossible-case

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/ogrsij/the-impossible-case/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/ogrsij/the-impossible-case/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

THE IMPOSSIBLE CASE — Spot the differences across 16 lavishly illustrated rooms, uncover hidden evidence, examine four suspects' testimonies and solve a 1927 manor mystery. Sixteen painted rooms in four acts draw each visit from a pool of 417 randomly dealt difference candidates, each a pixel transform of an object already painted in the scene, fitted to that object's own shape and colours. One story-critical clue per room is filed in the evidence archive with before/after crops and, for the decisive documents, an enlarged document the player can examine. Short deductions between acts separate fact from inference, and the case ends with the player's own accusation: culprit, method, motive and proof. A synchronized detective lens magnifies both plates at the same coordinates, COMPARE flips the right frame between the archived and current scenes, and an architectural manor plan tracks the investigation. Story, Casual and Endless modes, save and resume, fully offline.

Every difference is a clue. Every clue tells a lie.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Then serve the `game/` folder locally and open it in a browser — the game itself makes
no network requests, but browsers will not let a `file://` page read its own canvas pixels:

```sh
python3 -m http.server 8080 --directory game
# open http://localhost:8080
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=z2men2sp&utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
