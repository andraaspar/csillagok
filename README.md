# Csillagok

Galaxy conquest game.

## Platform

- GitHub Pages
- Offline playable
- IndexedDB saves

## Stars

- Seeded random placement
- Disc-shaped galaxy
- Constant density
- Minimum spacing

## Hyperlanes

- Minimum spanning tree

## Empires

- Human or AI
- Homes farthest apart along lanes
- Start with home only

## Pressure

- Owned star: +1 per round
- Turns: most pressure first
- Moves on own turn

## Orders

- Per star, standing
- Fixed amounts to neighbours
- Rest to one neighbour, or held
- Short: filled a point at a time
- Cleared on capture

## Flow

- Carries through own stars
- Loses 10% per lane, compounding
- Fractions kept
- Stops when held
- Stops at foreign star: attack
- Stops on looping back

## Clash

- At round end
- Owner defends with held pressure
- Star holding none: defends with all it generated and channelled this round, as arrived
- Strictly strongest side wins
- Winner keeps lead over runner-up
- Attackers don't combine

## End

- No stars: eliminated
- Last empire wins
