# Market

The shop side of the mod: sell goods into a price that falls as the market fills up, and buy out of
what other players sold it.

> **Off by default.** The market needs a priced catalogue to work from, and a market with a badly
> priced one is a money printer. Turning it on is a decision a server makes deliberately - see
> [Market Catalog](Market-Catalog).

## How the price moves

Every item in the catalogue has a **base price** and a **step**. The market remembers the net volume
traded - what players sold it minus what they bought out of it - and prices against it:

```
midpoint = base × e^(−step × netVolume)      (clamped between floorMul × base and ceilMul × base)
sell price = midpoint × (1 − spread/2)        what the market pays you
buy price  = midpoint × (1 + spread/2)        what the market charges you
```

* Selling pushes the price down, buying pushes it up. It is exponential rather than linear, so the
  price halves and doubles instead of ever crossing zero.
* At the default `step` of 0.01, roughly 70 pieces sold halves the price.
* The **spread** (default 10%) is the gap between the two sides. Without it, selling an item and
  buying it straight back would be free and any price movement could be farmed.
* **Floor and ceiling** (default 0.1× and 5× base) catch the extremes.
* **Decay** (default 0.99 per game hour) pulls the accumulated trade memory back towards zero.

## Trading

The **Market** tab lists what the shop deals in, with the buy price, the sell price, and how many of
that item you have **on the cursor** - pick a stack up to sell it.

Click **Buy** or **Sell**, choose a quantity, confirm. The total is quoted before you commit, and it
is not simply the unit price times the quantity: each piece is priced against the books as the one
before it left them, so a large order fills at rising (or falling) prices. The client is sent the
whole price curve so it quotes exactly what the server will charge.

* **MarketMaxQuantityPerDeal** (default 256) caps a single deal - a limit on the size of a mistyped
  quantity.
* An ordinary catalogue entry can only sell what somebody sold it first: the market moves goods
  between players. An entry marked `unlimited` is an admin shop - it conjures goods with no bottom.
* A row can trade **one way only**. A sell-only row has no price the market pays and ignores goods
  offered to it; a buy-only row has no Buy button. The row says which it is.
* Goods and money from a deal go through the same pending queue the auction uses, so nothing is lost
  to a full inventory.

## Limits

The market shares the auction house's access rules: on a server that restricts trading to a zone or a
stall, market deals are restricted with it, while browsing usually is not.

Where money is coins, prices are rounded to whole coins: what you pay rounds up, what the market pays
rounds down, and the two stay at least one coin apart. An item worth less than one coin is refused
instead of being taken for nothing. See [Coin Economy](Coin-Economy).
