# Game Data and Updates

Unsealed has **no server**: everything runs on your computer. Its data comes from two public sources:

- **[MTGJSON](https://mtgjson.com/)**: every set, its cards, and the configuration of its boosters (sheets, weights, variants) — the source of the pull rates.
- **[Scryfall](https://scryfall.com/)**: card images, daily market prices, set symbols, card texts and printings.

## The data pack

Twice a day, an automated job on GitHub builds the game's data and publishes it as a **ready-made pack** (a few MB) on the repository's *data* release.

When the game starts, it checks in the background whether its data needs a refresh: no data yet, a set missing, the list of sets or booster kinds changed, or data **older than 24 hours**. If so:

1. it downloads the published pack, if it suits this version of the game and is newer than what you have;
2. if the published pack is **the one you already have** (your data is a day old, but the next pack is not out yet), it simply keeps playing on it and looks again every hour: nothing is rebuilt on your computer;
3. only when no usable pack can be had does it **build the data itself**: it downloads MTGJSON's full card file (~180 MB, kept 7 days) and Scryfall's card list, selects the sets, **validates every booster configuration by simulation**, and writes the data. That takes several minutes, at a lower priority so the game stays smooth.

You keep playing on the previous data while it updates; a golden band at the top shows the progress. When it ends, the game reloads its data.

Offline, the game plays on the data it has, and says so without blocking you.

## Booster validation

Before a booster enters the game, tens of thousands of boosters are simulated and the observed rate of every card is compared with the expected one. Expected rates are computed exactly, even on sheets where cards have different weights and no card can appear twice (old sets printed on sheets where a card could take 1 to 5 places; Set boosters' wildcard slot, with weights from 1 to 55). A kind of booster that fails is left out; the set stays offered with its other kinds.

## Card images

Images are downloaded from Scryfall's servers and **kept on disk** (up to 1.5 GB, the oldest removed first), so cards seen once show offline. The images of the boosters in your reserve are **downloaded ahead** in the background, so openings show their cards at once. For lists where cards are shown small (collection grids, binders, set arts), the game makes **smaller copies** of the images and uses them only when they are as sharp as the original on your screen: it takes far less memory, with the same look.

## Light on your computer

The game is made to stay light while you are not playing:
- every animation **pauses** while the window is minimized, out of focus, or left alone for a minute, and starts again at your first move;
- the **music stops** while the window is minimized or out of focus, and fades back in when you return;
- the 3D opening only draws when something moves;
- on Windows, a minimized game gives memory back to the system.

## Game versions

New versions of the game are announced on the home screen (*Install and restart*). Game data is independent of versions: prices and new sets arrive without updating the game. A new version may change the list of booster kinds; until a game is updated, it may then build its data itself once.
