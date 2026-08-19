# Configuration

Everything lives in `ModConfig/canauction.json`, written with defaults on first launch. Most settings
need a restart; the access mode and the trading zone can be changed live with
[commands](Admin-Commands), which rewrite the file for you.

Settings marked **→ client** are pushed to every connected client, so the window quotes the same
rules the server enforces.

## Fees, tax and prices

| Setting | Default | What it does |
|---|---|---|
| `ListingFeeBase` | `0.1` | Flat part of the fee for one lot. **→ client** |
| `ListingFeePerItem` | `0.05` | Added per item in the lot. **→ client** |
| `ListingFeeScalesWithDuration` | `true` | A longer lot costs proportionally more. With a flat fee there is no reason ever to pick a short duration, so everything is listed for the maximum and the book fills with week-old offers. **→ client** |
| `MinDurationFeeFactor` | `0.5` | Floor on that scaling, so an hour-long lot is not free. **→ client** |
| `SalesTaxPercent` | `5` | Taken off the seller's proceeds when a lot sells. **→ client** |
| `MinPrice` | `0.1` | Cheapest a lot may be listed for. |
| `MaxPrice` | `1000000` | Dearest. `0` removes the limit. |

## Auctions

| Setting | Default | What it does |
|---|---|---|
| `DefaultDurationHours` | `48` | Duration the sell form starts at, and the reference point for fee scaling. **→ client** |
| `MaxDurationHours` | `168` | Longest a lot may run. **→ client** |
| `MinBidIncrementPercent` | `5` | How much a new bid must beat the standing one by. A flat step is nonsense across two orders of magnitude. **→ client** |
| `MinBidIncrement` | `1` | Absolute floor on that step, so cheap lots still move. **→ client** |
| `AntiSnipeMinutes` | `5` | A bid this close to the end pushes the end back by the same amount. `0` is off. **→ client** |
| `MaxActiveListingsPerPlayer` | `20` | Lots one player may have up at once. **→ client** |
| `MaxListingsPerItemPerPlayer` | `5` | Lots *of the same item* per player. `0` removes the limit. **→ client** |
| `MaxActiveBuyOrdersPerPlayer` | `10` | Standing buy offers per player. Each holds its full sum in escrow, so this also caps how much money one player can tie up. |

## Access and browsing

See [Access Control](Access-Control) for what these mean in practice.

| Setting | Default | What it does |
|---|---|---|
| `AccessMode` | `Anywhere` | `Anywhere`, `InZone`, `NearBlock`, `ZoneOrBlock`. Change live with `/auction access`. **→ client** |
| `ZoneCenterX/Y/Z` | `0` | Middle of the trading zone. Set with `/auction zone here`. **→ client** |
| `ZoneRadius` | `50` | Radius of the zone. Only horizontal distance counts; height is not checked. **→ client** |
| `StallRadius` | `6` | How close a player must stand to an auction stall. **→ client** |
| `StallCraftable` | `true` | Whether the stall has a crafting recipe. With it off, the block can only come from creative mode or `/giveblock`. Applied while assets load, so a change needs a restart. |
| `BrowseAnywhere` | `true` | Browsing, searching and price hints from anywhere. Trading still requires the zone or a stall. |
| `CollectAnywhere` | `true` | Collecting won, returned and undelivered goods from anywhere. With it off, collecting requires the same position as trading. |

## Performance and saving

| Setting | Default | What it does |
|---|---|---|
| `PageSize` | `20` | Rows per page. **→ client** |
| `MinRequestIntervalMs` | `1200` | Shortest gap between two polling requests of the same kind from one player, in real milliseconds. Open windows poll every 7 s, so this only catches clients asking far faster. `0` turns it off. |
| `SaveMode` | `Immediate` | `Immediate` writes as soon as anything changes; `Deferred` writes a few seconds later by timer. Deferred is cheaper on a very large book at the price of losing the last few seconds of trading on a crash - which means paying for some lots twice. |

## Economy

| Setting | Default | What it does |
|---|---|---|
| `HouseAccountUid` | `""` | The account standing bids, buy-offer escrow, fees and tax are held in. Empty is the older behaviour: held money simply stops existing until it is handed back. See [Economy & House Account](Economy-and-House-Account). Ignored when caneconomy is holding coins - see below. |

## Coin economy

Used only when caneconomy runs in `REAL_MONEY` mode, where nothing smaller than one coin can change
hands. These settings then replace the fractional fee and the percentage bid step above; the rest of
the file is unaffected. See [Coin Economy](Coin-Economy).

No setting enables this. The mod reads caneconomy's smallest coin denomination and applies coin rules
when it is above zero.

| Setting | Default | What it does |
|---|---|---|
| `CoinBidSteps` | ladder, below | How much a raise must add, by how high the bidding already is. Replaces `MinBidIncrementPercent`. **→ client** |
| `CoinListingFeeBase` | `1` | What one lot costs to put up, before size and duration. Replaces `ListingFeeBase`. **→ client** |
| `CoinListingFeePerCharge` | `1` | Added for every `CoinListingFeeItemsPerCharge` items in the lot. Replaces `ListingFeePerItem`. **→ client** |
| `CoinListingFeeItemsPerCharge` | `16` | How many items one charge covers. `0` charges a flat fee per lot regardless of size. **→ client** |

`SalesTaxPercent` still applies, but is rounded **down**, so the house never takes more than the
stated percentage and small sales go untaxed. `MinPrice` is effectively raised to one coin.

```json
"CoinBidSteps": [
  { "UpToPrice": 10,   "Step": 1 },
  { "UpToPrice": 50,   "Step": 2 },
  { "UpToPrice": 100,  "Step": 5 },
  { "UpToPrice": 500,  "Step": 10 },
  { "UpToPrice": 1000, "Step": 25 },
  { "UpToPrice": 0,    "Step": 50 }
]
```

Bands are read in order; the first whose `UpToPrice` is above the standing bid wins. `UpToPrice: 0`
means "and everything above" and should come last. An empty or unreadable list falls back to
`MinBidIncrementPercent` rounded up to a whole coin.

## Market

All off or unused unless `MarketEnabled` is `true`. See [Market Catalog](Market-Catalog).

| Setting | Default | What it does |
|---|---|---|
| `MarketEnabled` | `false` | Whether the shop runs at all. |
| `MarketSpread` | `0.1` | Gap between what the market pays and what it charges, as a fraction of the midpoint. |
| `MarketVolatility` | `0.01` | Default price sensitivity for catalogue entries that do not set their own `step`. |
| `MarketDecayPerHour` | `0.99` | How much accumulated trade memory survives each game hour. `1` turns the drift off. |
| `MarketFloorMul` | `0.1` | Lowest a price may go, as a multiple of base. |
| `MarketCeilMul` | `5.0` | Highest. |
| `MarketMaxQuantityPerDeal` | `256` | Most of one item in a single deal. **→ client** |

## Example

```json
{
  "ListingFeeBase": 0.1,
  "ListingFeePerItem": 0.05,
  "DefaultDurationHours": 48,
  "MaxDurationHours": 168,
  "SalesTaxPercent": 5.0,
  "MaxActiveListingsPerPlayer": 20,
  "MinBidIncrementPercent": 5.0,
  "AntiSnipeMinutes": 5,
  "AccessMode": "InZone",
  "ZoneCenterX": 512000.0,
  "ZoneCenterZ": 512000.0,
  "ZoneRadius": 60.0,
  "BrowseAnywhere": true,
  "CollectAnywhere": true,
  "SaveMode": "Immediate",
  "HouseAccountUid": "auctionhouse",
  "MarketEnabled": false
}
```
