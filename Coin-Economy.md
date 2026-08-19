# Coin economy (caneconomy `REAL_MONEY`)

caneconomy runs in one of two modes. The auction house detects the mode and applies different billing
rules in each.

| | `VIRTUAL_MONEY` (default) | `REAL_MONEY` |
|---|---|---|
| A balance is | a number in a database | coins in a bank chest |
| Smallest sum | any fraction | one coin |
| Transfers between accounts | supported | not supported |

The mode is set by `SELECTED_ECONOMY_HANDLER` in `ModConfig/caneconomy.json`. No auction setting
turns this on: the mod reads the smallest coin denomination caneconomy is configured with (the
*quantum*, 1 by default) and applies coin rules when it is above zero.

## Why the rules differ

In `REAL_MONEY` caneconomy transfers only whole coins: it pays the whole part of a sum and reports
success. A charge below one coin therefore moves nothing. Percentage-based billing produces such
charges constantly:

| Case | Fractional result | Result in coins |
|---|---|---|
| Listing fee, 1 item | `0.1 + 0.05` = 0.15 | 0 coins |
| Listing fee, 64 items | `0.1 + 0.05×64` = 3.3 | 1 coin if rounded up per lot, regardless of sliders |
| 5% tax on a sale of 3 | 0.15 | 1 coin = 33% |
| 5% bid step at a bid of 10 | 0.5 | 1 coin = 10% |

Coin mode replaces these percentages with whole-coin rules.

## What changes

### Bid steps

Taken from the `CoinBidSteps` ladder (see [Configuration](Configuration#coin-economy)). Defaults:

| Standing bid | Next bid must add |
|---|---|
| under 10 | 1 |
| under 50 | 2 |
| under 100 | 5 |
| under 500 | 10 |
| under 1000 | 25 |
| 1000 and above | 50 |

If the ladder is empty or unreadable, `MinBidIncrementPercent` is used and rounded up to a whole coin.

### Listing fee

`CoinListingFeeBase` per lot, plus `CoinListingFeePerCharge` for every `CoinListingFeeItemsPerCharge`
items (a partial group counts as a full one), multiplied by a whole-number duration step. A lot
running twice the default duration pays twice the fee.

`ListingFeeBase`, `ListingFeePerItem` and `MinDurationFeeFactor` are not used in this mode.

### Sales tax

`SalesTaxPercent` applies, rounded **down**. The house never takes more than the stated percentage,
and sales below the threshold are untaxed: with 5% and a quantum of 1, that threshold is 20 coins.
Tax and proceeds always sum to the sale price.

### Prices

Prices must be whole coins. The sell form, bid dialog and buy-offer form reject a decimal separator
on input, and the server rejects fractional prices from any client. The minimum price is one coin
regardless of `MinPrice`.

### Market

Prices players pay round up, prices the market pays round down, and the two stay at least one coin
apart. An item whose sell price rounds to zero is refused with a message rather than accepted for
nothing.

### House account

`HouseAccountUid` is ignored: caneconomy cannot transfer coins between accounts. The server logs the
reason at startup:

```
[canauction] The money mod is holding coins rather than balances, and coins cannot be moved
between accounts. The house account '<name>' is ignored: money taken for bids and escrow is held
outside the economy, as it is with no account configured.
```

Trading is unaffected. Held money does not exist between being taken and handed back, as with no
account configured, and `/auction audit` reports that state instead of a discrepancy.

## Switching an existing world

Lots and buy offers created before the switch may carry fractional prices. They keep working: the
minimum bid quoted for them is rounded up to a whole coin, so they can still be bid on and bought.
But caneconomy truncates fractional transfers, so a buyout at a legacy price of `9.5` charges 9
coins, and a refund of a legacy fractional bid loses its fraction. This affects only pre-switch
entries and resolves itself as they expire (at most `MaxDurationHours`). For a clean cut, let the
book empty before switching, or withdraw legacy lots with `/auction cancel`.
