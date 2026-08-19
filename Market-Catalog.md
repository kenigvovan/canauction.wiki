# Market Catalog

The market only deals in items listed in `ModConfig/canauction-market.json`. Anything not listed is
refused outright - the market pays out of an account that cannot run dry, so an item nobody priced is
an item somebody can invent a price for.

> **The shipped prices are placeholders.** They are a handful of items chosen so the market can be
> switched on and tried. What a thing is worth is a decision about *your* server's economy, not
> something a mod can know. Replace them before running this in earnest.

## Turning the market on

```json
"MarketEnabled": true
```

Then restart. The server logs how many catalogue entries it accepted. Entries are dropped, with a
warning, when they have no positive base price or name an item no mod on this server provides -
otherwise the shop would offer goods and then refuse them at the counter.

## File format

```json
{
  "items": {
    "game:ore-iron": { "base": 12.0, "step": 0.008 },
    "game:clay-blue":  { "base": 0.5 },
    "game:bread-spelt": { "base": 3.0, "step": 0.02, "floorMul": 0.25, "ceilMul": 3.0 },
    "game:gear-temporal": { "base": 250.0, "step": 0, "unlimited": true, "buys": false },
    "game:rot": { "base": 0.2, "step": 0.002, "sells": false }
  }
}
```

| Field | Meaning |
|---|---|
| `base` | Price of one piece when the market holds neither a surplus nor a shortage. Required, must be positive. |
| `step` | How sharply the price answers trade. Midpoint is `base × e^(−step × netVolume)`, so `0.01` moves it about a percent a piece and ~70 pieces sold roughly halves it. `0` pins the item to its base price - a fixed-price good among floating ones. **Left out entirely**, the server's `MarketVolatility` applies; the two are different answers, which is why it is optional rather than defaulting to zero. |
| `floorMul` | Lowest the price may go, as a multiple of `base`. Defaults to `MarketFloorMul`. |
| `ceilMul` | Highest. Defaults to `MarketCeilMul`. |
| `unlimited` | The market can sell this without holding any - the item is made on the spot. |
| `buys` | `false` means the market never takes this off players. Defaults to `true`. |
| `sells` | `false` means the market never hands this over to players. Defaults to `true`. |

## One-way entries

By default a row trades both ways. `buys` and `sells` turn one side off:

* **Sell-only** (`"buys": false`) - a shop line. The market hands the item over but will not take it
  back. Usually paired with `"unlimited": true`, since a sell-only line that is not unlimited can
  only ever sell stock it can no longer be given.
* **Buy-only** (`"sells": false`) - a sink. Players can dump a surplus at a price that falls as more
  of it arrives, and none of it comes back out.

An entry with both set to `false` cannot trade at all and is skipped at startup with a warning.

The window shows only the open side: a sell-only row has no "market buys at" price and ignores
clicks that offer goods, a buy-only row has no Buy button and no stock line. The server refuses the
closed side too, so a modified client gains nothing.

## `unlimited` is a different kind of entry

An ordinary entry can only sell what somebody sold it first, so the market moves goods *between*
players. An `unlimited` entry is a source of goods with no bottom: an admin shop. That is a decision
about the server's economy rather than a price. Selling *to* the market still works normally - what
players hand in simply has nowhere it needs to go.

## Pricing advice

* Set `base` from what the item actually trades for in your auction house, not from crafting cost.
* Keep `step` small for bulk goods (ore, clay, food) and larger for things you do not want farmed.
* Use `floorMul`/`ceilMul` per entry when a global 0.1×–5× band is too wide for a staple.
* Remember the **spread** (`MarketSpread`, default 10%) sits on top of everything: it is what stops
  sell-then-buy-back being free.
* `MarketDecayPerHour` (default 0.99) pulls accumulated volume back towards zero. Set it to `1` if
  you want prices to stay where trade put them.
* `MarketMaxQuantityPerDeal` (default 256) caps one deal - a limit on the size of a mistake.

## Editing the catalogue

Edit `ModConfig/canauction-market.json`. The mod writes that copy on its first start, taking it from
its own shipped list, and reads it in preference to the shipped one from then on - so mod updates no
longer overwrite your prices, and updates to the shipped list no longer reach you.

`/auction reloadmarket` reads the file again without a restart. Prices already moved by trade are
unaffected: the catalogue sets base prices, while how far trade has pushed each one is separate and
lives in the save game.

Delete the file to go back to the shipped list; it is written again on the next start.
