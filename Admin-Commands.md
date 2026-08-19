# Admin Commands

All of `/auction` requires the **`controlserver`** privilege, except `/auction where`, which every
player may run.

The same corrective actions are available in the window's **Admin** tab for accounts that have the
privilege.

## Looking

| Command | What it does |
|---|---|
| `/auction stats` | Totals for lots, buy offers, uncollected items and money the house is holding, plus the market's figures. |
| `/auction list [seller]` | Active lots, optionally only one seller's. Cut off after 30 lines with a count of the rest. |
| `/auction orders` | Standing buy offers. |
| `/auction pending [playeruid]` | What the house is holding for players and whether any of it is undeliverable. Entries whose item cannot be rebuilt - a mod that is no longer installed - are marked `BROKEN`. |
| `/auction audit` | Checks the house account against what the house *should* be holding. See [Economy & House Account](Economy-and-House-Account). |
| `/auction where` | Where the auction house is and how far away. Any player may run this. |

## Correcting

| Command | What it does |
|---|---|
| `/auction cancel <id>` | Withdraws a lot. The item goes back to the seller, any standing bid back to the bidder. Works on lots that already have bids, which a seller withdrawing their own lot cannot do. |
| `/auction cancelorder <id>` | Withdraws a buy offer and returns the money held for it. |
| `/auction droppending <playeruid> <index>` | Drops one waiting entry, by the index `/auction pending` printed. For `BROKEN` entries: an item whose mod is gone cannot be handed over however long it waits, and the player only ever sees "inventory full". |

Ids come from `/auction list`, `/auction orders` and the Admin tab.

## Rules

| Command | What it does |
|---|---|
| `/auction access [mode]` | Shows or sets where trading is allowed: `anywhere`, `zone`, `block`, `zoneorblock`. Applied at once, written to the config, and pushed to every client. |
| `/auction zone [radius]` | Moves the trading zone to where you stand, optionally setting the radius. |

See [Access Control](Access-Control).

## The market catalogue

| Command | What it does |
|---|---|
| `/auction reloadmarket` | Reads `ModConfig/canauction-market.json` again after you have edited it. Prices already moved by trade are unaffected. |

See [Market Catalog](Market-Catalog).

## Saving

| Command | What it does |
|---|---|
| `/auction save` | Writes the auction house and the market out to the save game right now. |

Normally unnecessary: with the default `SaveMode: Immediate` every action writes as it happens, and
the world save flushes as well. It matters on a server running `Deferred`.
