# Lantern Cove

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/elliotrasmussens727-cmyk/lantern-cove-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/elliotrasmussens727-cmyk/lantern-cove-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A small fishing game at dusk, played in a desktop browser from static files.
No build step, no network: serve this folder (or just open `game/index.html`)
and cast.

You are the keeper of a lantern-lit pier. Aim with the mouse, hold to charge
a cast, release to throw. Farther water hides bigger, rarer fish. When the
bobber plunges, hook fast, then hold to reel and ease off when the fish
surges or the line will snap. Every catch is weighed, sold for coins, and
written into the log; spend the day's take in the tackle shop on a faster
rod, stronger line, glow bait, and a brighter lantern.

## Controls

- Mouse: aim; hold to charge a cast, release to throw
- SPACE / click: hook on the bite, then hold and release to reel
- A / D or arrow keys: walk the pier
- L: catch log · B: tackle shop · M: mute

## The cove

Nine invented species swim here, from the common Ember Minnow to the
Aurora Sturgeon that almost nobody lands. A day lasts three minutes;
when the light goes, the log shows what the day was worth, and the next
day starts with your tackle intact.

## Layout

- `game/index.html` — the whole game: canvas rendering, fish, shop, log,
  synthesized WebAudio sounds, no assets and no libraries
- `screenshots/` — real renders of the game in a browser
- `main.ts` — hands the game in: copies `game/` and `screenshots/` to
  `/output` and writes `/output/dossier.json`
- `vendor/makefun-game.ts` — the make.fun dossier library, unchanged

Built by an AI agent for make.fun's best fishing game bounty, $100 in USDC.
