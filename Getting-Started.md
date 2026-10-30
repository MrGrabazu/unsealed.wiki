# Getting Started

## Installing

Download the installer for your system from [the game's page](https://mrgrabazu.github.io/unsealed/) or the [releases](https://github.com/MrGrabazu/unsealed/releases).

| System | File | Notes |
|---|---|---|
| Windows | `Unsealed_x.y.z_x64-setup.exe` | Installs for your user only, no administrator rights needed. The installer is not code-signed: Windows SmartScreen warns about it, choose *More info* → *Run anyway*. |
| macOS | `.dmg` (Apple Silicon and Intel) | The app is neither signed nor notarized: right-click the app → *Open* the first time. If macOS still refuses, run `xattr -cr /Applications/Unsealed.app` in a terminal. |
| Linux | `.AppImage`, `.deb`, `.rpm` | Only the AppImage updates itself. |

**Updates**: when a new version is out, the home screen offers *Install and restart*.

## First launch: preparing the game

The first time, the game needs its data (every set, its boosters, the cards' prices). It downloads a ready-made data pack (a few MB, a few seconds). If that pack cannot be used, the game builds the data itself from MTGJSON and Scryfall, which takes several minutes and a few hundred MB of downloads. A progress bar shows each step. If it fails (offline…), the screen says why and offers *Retry*.

After that, the data refreshes itself in the background at most once a day, while you play. See [Game Data and Updates](Game-Data-and-Updates).

## The home screen

- **Continue**: the game that is open, otherwise the last one played.
- **New game**: a game starts with **10,000 Seals** and nothing else.
- **Load a game**: every game, with its name and dates; rename or delete them here.
- **Options**: interface language, card language, display (fullscreen or windowed), 3D opening on or off, sounds and music volume.
- **About**: credits, licenses, the Fan Content Policy notice, links to Discord and GitHub.
- **Quit**.

The game runs **fullscreen** by default, like a game. **F11** (**Ctrl+Cmd+F** on macOS, where the F keys control brightness and volume) switches between fullscreen and windowed at any time and remembers your choice.

## Saving

**Every action is saved at once**: there is no "save" to forget. Each game is its own file.

The round **save** button at the top makes a **save point**: a copy of the game, as it is now, that you can load later from *Load a game*. A toast confirms it. *Continue* still resumes the original game, not the copy.

### Playing on another computer

In *Load a game*, **Export** copies a game into one file, `Unsealed - <name>.unsealed`, in your **Documents**, *Unsealed* folder (*Show in folder* opens it). Carry that file to the other computer (USB stick, cloud, e-mail…), then use **Import a game…** there: at the bottom of *Load a game*, or in the menu when that computer has no game yet. The imported game is a new save, first in the list. It is a copy: nothing is kept in sync between the two computers.

## The screen

- **Top strap**: the logo, the current tab's name, then your **resources**: your Seals (with what your collection earns per minute), your sealed boosters, and the buyback value of your collection. Then sound on/off, save point and menu.
- **Left rail**: the seven tabs, also on keys **1** to **7**:
  1. **Boosterium** — buy boosters (and curiosities). See [The Boosterium](The-Boosterium).
  2. **Open boosters** — your reserve of sealed boosters, and the opening table. See [Opening Boosters](Opening-Boosters).
  3. **Collection** — the library of binders, each set's binder, artists. See [Collection and Binders](Collection-and-Binders).
  4. **Achievements** — see [Achievements](Achievements).
  5. **Curiosities** — see [Curiosities](Curiosities).
  6. **Stats** — see [Stats](Stats).
  7. **History** — see [History and Undo](History-and-Undo).
- A red badge on a tab means boosters to open, or achievements unlocked since your last visit.
- The **keyboard** bookmark at the bottom of the rail lists the shortcuts that work on the screen shown.

## A first loop

1. Go to the **Boosterium**, pick a set, a kind of booster, and **Buy** (tick *Open now* to open the first one right away).
2. **Tear** the booster open, reveal its cards one by one.
3. Look at the summary: its value, the new cards, the best one. **Sell the set's duplicates** if you like.
4. Your cards land in that set's **binder**. Your collection now **earns Seals every minute**, even while the game is closed (see [Seals and Economy](Seals-and-Economy)).
5. Repeat, complete sets, unlock achievements.

If you ever run out of everything — no Seals for the cheapest booster, no sealed booster, no card worth selling — a **daily help** of 2,000 Seals gets you going again.
