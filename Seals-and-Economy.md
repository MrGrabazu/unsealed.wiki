# Seals and Economy

## The Seals

The game's only currency is the **Seal** (shown with a golden seal-shaped coin). It is fictitious on purpose: **nothing in the game has any real value**, and nothing can be bought with or turned into real money.

Prices come from the real card market (US dollars, from Scryfall), at **1 Seal per cent**: a card worth $7.61 is worth **761 Seals**. Amounts are always whole Seals.

A new game starts with **10,000 Seals**.

## Where Seals come from

| Source | How much |
|---|---|
| Starting balance | 10,000 Seals, once |
| Selling cards | 80 % of their market price |
| Selling sealed boosters back | 80 % of the booster's current price |
| The collection's income | Every minute, a share of your collection's value (below) |
| Bets won | Stake × odds (see [Bets](Bets)) |
| Achievement rewards | Seals and/or free boosters (see [Achievements](Achievements)) |
| Daily help | 2,000 Seals, only when you are truly stuck |

## Buying boosters

A booster costs its **expected value**: the average market value of what it holds, computed from its real pull rates and the cards' current prices (at least 100 Seals). Prices follow the market, so they move a little with each price update; each product shows its price trend over its last 30 updates.

Like the real thing, **most boosters lose money**: the average booster gives back its price in market value, but only 80 % of it if you sell everything. The joy is in the big pulls.

## Selling cards

The Boosterium buys any card at **80 % of its current market price** (rounded down, but never less than 1 Seal for a card that has a price), in the finish you own (normal or foil). Some [Curiosities](Curiosities) raise that rate for some cards, never above 100 %.

Ways to sell:
- **One card**: its *Sell* button in the grid of a set, or under each card after an opening.
- **The whole booster** you just opened (during the opening, once every card is seen).
- **The duplicates** of a set (*Sell the set's duplicates*): keeps **one copy of each card**, the foil one if you have it, and sells everything else that has a buyback value. Available on a set's *Completion* panel, and on the summary of an opening or a batch. A window then lists what was sold, most valuable first.
- **Every duplicate you own** (*Sell all duplicates · amount*, in the Collection bar, on the library and on *All sets*, shown only when you have some): the same rule, across every binder at once, so you don't have to open each set to find where your duplicates are. Click twice to confirm.
- **Sell…** on a set: pick what to sell (all cards, commons, uncommons, rares, mythics, other rarities, tokens, art cards), with *Keep one copy of each card* ticked by default.

A sale without a window of its own (one card, a booster, a set's duplicates from a summary, a sealed booster) is confirmed by a toast at the bottom of the screen, like a purchase.

A sale can be **undone** for a while, at a cost (see [History and Undo](History-and-Undo)).

Every card can be sold: a card without any market price gets a small fallback price by rarity (see [Cards, Prices and Printings](Cards-Prices-and-Printings)).

## Selling sealed boosters

A sealed booster in your reserve sells back at **80 % of its current price**. Since prices move, a booster bought cheap may later sell for more than you paid: the reserve shows, for each booster, what you paid, what it would sell for, and the gain or loss.

## The collection's income

Your collection **earns Seals every minute**: a share of its **buyback value** (what the Boosterium would pay for all of it).

```
Seals per minute = 1,000 × (1 − e^(−0.001 × buyback value / 1,000))
```

- A small collection earns about **0.1 % of its value per minute**.
- The share shrinks as the collection grows, and the income **never reaches 1,000 Seals a minute**.

| Buyback value | Earned per minute |
|---|---|
| 10,000 Seals | ~10 |
| 100,000 Seals | ~95 |
| 500,000 Seals | ~393 |
| 1,000,000 Seals | ~632 |
| 3,000,000 Seals | ~950 |

Details:
- Only **real market prices** count: cards with an estimated or fallback price earn nothing.
- It is paid **once a minute**. In between, the balance keeps rising as the income comes in: a golden « +N » rises from it about each time a whole Seal is earned. The rate is shown next to your balance (« +16 / min »).
- Nothing is paid while the window is minimized; the payment made when you come back covers the time away.
- It **keeps earning while the game is closed**, up to **8 hours**. Coming back after at least 5 minutes away shows a small « Welcome back » with what was earned.
- While a booster is being revealed, the income keeps its previous value (otherwise the rate would give away a big pull).
- It never costs anything: the more valuable your collection, the more it earns. A reason to keep your best cards.

## The daily help

If you are **truly stuck** — not enough Seals for the cheapest booster, **no** sealed booster to open, and **no** card worth selling — you can claim **2,000 Seals once a day**. As long as you own a card worth selling, selling it is the way out.
