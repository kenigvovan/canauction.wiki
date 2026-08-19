# Access Control

Where players may trade from. The **server** checks the rule on every operation, not only when the
window opens, so a window left open elsewhere still cannot trade. The client checks the same rule
locally as well, and leaves out buttons that would be refused.

## The four modes

| Mode | Config value | Trading allowed |
|---|---|---|
| Anywhere | `Anywhere` | From anywhere, by hotkey. |
| Trading zone | `InZone` | Within `ZoneRadius` of the configured point. |
| Stalls | `NearBlock` | Within `StallRadius` of an auction stall block. |
| Either | `ZoneOrBlock` | Within the zone or near a stall. |

Set it live:

```
/auction access                 # show the current rule
/auction access anywhere|zone|block|zoneorblock
```

Changing it takes effect at once, is written to the config, and is pushed to every connected client.
No restart is needed.

## The trading zone

Stand where the market is and run:

```
/auction zone          # zone centred on you, current radius
/auction zone 60       # ...and set the radius to 60
```

The zone is centred on where you are standing when the command runs, and the radius is left as it was
unless a number is given. Height is not part of the check: only horizontal distance from the centre
counts, so a cellar under the market square is inside the zone.

Setting a zone does not enforce it; `/auction access zone` does, and the command reminds you when the
mode is still `anywhere`.

## Auction stalls

`canauction:auctionstall`, crafted from five planks of one wood type around a book (3×2):

```
P P P
P B P
```

`B` is any `game:book-normal-*` - the craftable kind, two leather and eight parchment - so aged and
rotten lore books are not accepted.

Right-clicking one opens the auction house. In `NearBlock` and `ZoneOrBlock` modes, standing within
`StallRadius` (default 6) of a stall is what allows trading. The radius is measured from the middle
of the block, so it reaches the same distance on every side.

Stalls register themselves when their chunk loads and drop out when it unloads, so only stalls in
loaded world count.

Anyone can craft one by default. Setting `StallCraftable` to false in `canauction.json` switches the
recipe off, which leaves creative mode and `/giveblock` as the only sources - what a server running
its market from one place wants, since a player who can craft one can put a trading post wherever
they like. The recipe is switched off while assets load, so the change needs a restart.

> In `NearBlock` mode nobody can trade until a stall has been built. The server logs a notice at
> startup when that mode is set.

## Browsing and collecting

Two things are not held to the trading rule by default:

* **`BrowseAnywhere` (default true)** - browsing, searching and price hints work from anywhere, while
  listing, bidding, buying and filling offers still need the zone or a stall. With it off, the server
  refuses browsing requests from outside the allowed area too.
* **`CollectAnywhere` (default true)** - won, returned and undelivered goods can be collected from
  anywhere. With it off, collecting requires the same position as trading.

A refused *browsing* request gets no answer and no message: the open window polls every few seconds,
so the player is never told. A refused *trading* action is answered with a message saying which rule
stopped it, and where the position is known it gives the distance and compass direction to the zone.

## Telling players where to go

`/auction where` is available to every player (privilege `chat`) and answers with the same sentence a
refusal uses: the current mode, and the distance and direction to the zone.
