# C&N Auction

A player-driven auction house for Vintage Story. List items for bids or buyout, place standing buy
offers, track your own lots and bids, and - optionally - trade with a price-reactive market shop.

Money is handled by [caneconomy](https://mods.vintagestory.at/caneconomy); every price in this mod is
counted in the smallest coin caneconomy knows about.

## For players

* **[Player Guide](Player-Guide)** - opening the window, the tabs, browsing, bidding, buying out,
  collecting what you won.
* **[Selling](Selling)** - putting lots up, the listing fee, duration, sales tax, price hints.
* **[Buy Offers](Buy-Offers)** - standing offers to buy, and selling into someone else's offer.
* **[Market](Market)** - the shop side: sell into a falling price, buy out of what others sold.

## For server admins

* **[Configuration](Configuration)** - every setting in `canauction.json`, explained.
* **[Access Control](Access-Control)** - anywhere, a trading zone, auction stall blocks, or both.
* **[Admin Commands](Admin-Commands)** - `/auction` and what each subcommand does.
* **[Economy & House Account](Economy-and-House-Account)** - where held money lives, and auditing it.
* **[Coin Economy](Coin-Economy)** - what changes when caneconomy runs in `REAL_MONEY` mode.
* **[Market Catalog](Market-Catalog)** - pricing the shop, and why it ships switched off.

## For developers

* **[Persistence](Persistence)** - save-game blobs, save modes, and the crash-safety rules.
