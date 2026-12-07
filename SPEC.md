# Csillagok: specification

_Csillagok_ means "stars" in Hungarian. It is a turn-based 2D galaxy conquest
game. Empires spread across a map of stars joined by hyperlanes by pushing
**pressure** along those lanes.

This document describes **what** the game is and does, not how it is built. A
program will be generated from it once it is complete enough. Anything not
written here is undecided. Questions still being explored are listed under
[Open questions](#open-questions), not as rules.

Status of each section:

| Section                                               | Status |
| ----------------------------------------------------- | ------ |
| [Platform](#1-platform)                               | Draft  |
| [Saved games](#2-saved-games)                         | Draft  |
| [Stars](#3-stars)                                     | Draft  |
| [Hyperlanes](#4-hyperlanes)                           | Draft  |
| [Empires and home stars](#5-empires-and-home-stars)   | Draft  |
| [Pressure](#6-pressure)                               | Draft  |
| [Not yet specified](#not-yet-specified)               | —      |

---

## 1. Platform

- **Browser game.** It runs entirely in a web browser on desktop and mobile.
  It needs no server, account or backend.
- **GitHub Pages.** It is served as static files from GitHub Pages at
  `https://andraaspar.github.io/csillagok/`. Because the site lives under the
  `/csillagok/` path, every URL the app uses (assets, routes, service worker
  scope) must work under that base path. Navigation inside the app must work
  without server-side rewrites, for example with hash URLs such as
  `#/game/<id>`.
- **Offline playable.** After the first visit the whole game works with no
  network connection, including starting new games and continuing saved ones.
  The app can be installed (PWA).
- **Updates.** A new version must not reload the page while a game is being
  played. The player is offered the update and chooses when to apply it.

## 2. Saved games

- Games are saved in the browser's **IndexedDB**, on the device. Nothing
  leaves the device.
- The game asks the browser for **persistent storage**, so that saves are not
  evicted when the device runs low on space. It asks when the first game is
  created, and it can also be asked from the settings. Whether it was granted
  is shown to the player.
- Saving is **automatic**: every change is saved shortly after it is made, and
  straight away when the tab is hidden or closed. There is no save button.
- A list of saved games shows each game's name, round, star count, empire
  count and when it was last played. It loads quickly even when the saved
  games are large. Games can be opened and deleted.
- Saved data carries a **version number**. When a new version of the game
  changes the saved data, older saves are upgraded when they are loaded and
  are never lost.

## 3. Stars

A new game has a **seed** (text), a **star count** _N_ from 10 to 400, and an
**empire count** (see [5](#5-empires-and-home-stars)). The same seed and
settings always produce the same map.

**Placement**

- The galaxy is a square with side _S_ = round(√_N_ × 100) units, so the
  density of stars stays about the same whatever the star count.
- Stars are placed at random inside a disc centred on the square, with radius
  _S_/2 − 20. Each point is equally likely: angle uniform in 0..2π, distance
  from the centre = √_u_ × radius, with _u_ uniform in 0..1.
- No two stars are closer than the minimum spacing of 0.6 × _S_/√_N_ (about 60
  units). A candidate that is too close to a star already placed is dropped
  and another is drawn. If 200 × _N_ attempts have been made and stars are
  still missing, the spacing is halved for the rest of the placement.
- Star coordinates are whole numbers.

**Properties**

- Each star has a **name**, unique within the galaxy.
- Each star has a **kind**, drawn with these weights: red 3, orange 2,
  yellow 2, white 1, blue 1. The kind only affects how the star looks. It has
  no effect on play.
- A star is **unclaimed** or **owned** by one empire.

## 4. Hyperlanes

Hyperlanes are straight, two-way links between pairs of stars. Pressure moves
only along hyperlanes. Two stars joined by a lane are **neighbours**.

**Rule:** the hyperlanes are the **minimum spanning tree** of the stars,
measured by straight-line distance. Ties between equal distances are broken by
the order in which the stars were placed, so the result is deterministic.

One way to build it:

1. Link every star to its nearest star, skipping links that already exist.
   This leaves several separate groups ("islands").
2. For every island, find the shortest link from one of its stars to a star
   outside it. Add all of those links, skipping any that would join two stars
   already in the same island. Repeat until only one island is left.

What follows from the rule:

- Every star can be reached from every other star.
- There are exactly _N_ − 1 lanes, and there are no loops. Between any two
  stars there is exactly one route.
- Every star is linked to its nearest star.
- No two lanes cross.

## 5. Empires and home stars

- A game has from 2 to 10 empires (never more than stars). Each empire has a
  name, a distinct colour and a home star. Exactly one empire is the
  **player's**; its name can be chosen when the game is created. The others
  are played by the computer.
- The **lane distance** between two stars is the sum of the lengths of the
  lanes on the route between them.
- **Home stars** are spread as far apart as possible: the two homes closest
  to each other by lane distance are as far apart as they can be. Among
  placements that are equally good by that measure, the next closest pair is
  as far apart as possible, and so on. A good approximation is acceptable on
  large maps, but it must be deterministic.
- Which empire gets which home is random (from the seed).
- At the start every empire owns only its home star, with 0 pressure. Every
  other star is unclaimed.

## 6. Pressure

There are no fleets or planets. Empires spread by pressure: a whole number
that sits on owned stars and is pushed along hyperlanes.

### 6.1 Rounds and turns

Play goes in **rounds**, starting with round 1. A round has three steps:

1. **Production.** Every owned star gains 1 pressure.
2. **Turns.** Every empire that owns at least one star takes one turn. The
   empire with the most pressure (the sum over its stars) goes first. Ties go
   in the order the empires were created. On its turn an empire may change its
   orders. Its pressure then moves at once (6.3). Empires later in the order
   see everything earlier empires sent.
3. **Clashes.** When every empire has had its turn, clashes are resolved at
   every star (6.4). Then the next round begins.

The game waits only for the player's turn. Computer turns, and the ends of
rounds, are played automatically until the player is to move again.

### 6.2 Orders

Each owned star has standing orders, which stay in force until changed:

- **Flows:** any number of fixed amounts, each sent into a neighbour.
- **Rest:** one neighbour that receives whatever the flows leave, or none, in
  which case the rest is **held** on the star.

Orders that do not point at a neighbour, and flows of 0 or less, are ignored.
When a star changes owner its orders are cleared, so the new owner holds
everything there until it gives orders.

**Splitting.** A star splits the pressure it has available like this:

- The flows are filled one point at a time, taking turns in the order they are
  listed, until each has its amount or nothing is left. When there is not
  enough, every flow gets about the same.
- Whatever is left goes to the rest neighbour, or is held.

_Example:_ 5 available, flows of 3 into A and 4 into B: A gets 3, B gets 2,
nothing is left.

### 6.3 Moving pressure (an empire's turn)

Pressure **carries through** an empire's own stars. What one of its stars
sends into another of its stars joins what that star splits, in the same
turn. Pressure can cross the whole empire in one turn.

- Each own star splits once per turn, after every own star that sends into it
  has split. The pressure it splits is what it had plus everything sent into
  it.
- If orders form a loop, the loop is broken: the star with the fewest senders
  still waiting goes first (on a tie, the first in the star list). Pressure
  that comes back to a star that has already split stops there.
- Pressure **stops**:
  - where it is held;
  - at an own star that has already split (loops);
  - at a star the empire does not own. That is an **attack** on the star, by
    this empire, of that amount.
- After the turn, each own star's pressure is what stopped on it. That is
  what defends it at the end of the round. Everything else has been sent out
  as attacks.

### 6.4 Clashes (end of round)

At every star, separately:

- **Defence** is the owner's pressure on the star. Unclaimed stars have none.
- **Attacks:** every other empire's pressure sent into the star this round,
  added up per empire.
- If the strongest attacker is **strictly stronger** than both the defence and
  every other attacker, it takes the star. The star's new pressure is the
  strongest attack minus the larger of the defence and the second strongest
  attack.
- Otherwise the star keeps its owner (or stays unclaimed). Its pressure
  becomes the defence minus the strongest attack, but not less than 0.
- All other attacking pressure is lost.

_Examples:_

| Defence      | Attacks    | Result                                                          |
| ------------ | ---------- | --------------------------------------------------------------- |
| 5            | A 7        | A takes it, 2 left                                              |
| 5            | A 7, B 6   | A takes it, 1 left                                              |
| 5            | A 5        | Owner keeps it, 0 left                                          |
| 5            | A 4, B 4   | Owner keeps it, 1 left (attackers do not add up against owner) |
| 0 unclaimed  | A 1        | A takes it, 1 left                                              |
| 0 unclaimed  | A 3, B 3   | Stays unclaimed                                                 |

### 6.5 End of the game

- An empire that owns no stars after the clashes is **eliminated**.
- The player **wins** when every other empire is eliminated, and **loses**
  when the player's empire is eliminated.
- After each round the player is told which stars changed hands and which
  empires were eliminated.

---

## Open questions

Things to explore before they become rules:

- **Map shape.** The lanes form a tree, so there is a single route between any
  two stars and every lane is a chokepoint. Should some extra lanes be added
  to make loops, for example the next shortest links that do not cross
  existing ones?
- **Star kinds.** Kinds are cosmetic. Should they affect production, defence
  or something else?
- **Production.** Every owned star gains exactly 1. Should it depend on the
  star, the empire's size, or the distance from home?
- **Several attackers.** Only the strongest attack reduces the defence, so
  attackers never combine against an owner. Is that wanted?
- **Turn order.** The strongest empire moves first, so weaker empires see its
  moves and can answer them. Is that the intended catch-up mechanic?
- **Information.** Everything is visible to everyone: all stars, all
  pressure, all orders and moves. Is there fog of war?
- **Backups.** Should games be exportable to a file and importable again,
  since browser storage can still be cleared?

## Not yet specified

- Computer opponents: how they choose their orders.
- Screens and controls: new game setup, the star map (pan, zoom), giving
  orders, turn and round feedback, settings.
- Look and sound.
