# Selling

The **Sell** tab: pick an item out of your inventory, set a price, choose how long it stands.

## Putting a lot up

1. **Pick the item.** The picker shows your inventory; click the stack you want to sell.
2. **Quantity per lot** - how many items go into one lot.
3. **Number of lots** - a stack of 64 can go up as four lots of 16 in one action instead of four
   trips through the form. Prices and the fee are *per lot*.
4. **Start price** - the opening bid.
5. **Buyout price** *(optional)* - a fixed price that ends the lot immediately. Leave it at zero for
   a pure auction.
6. **Duration** - in game hours, up to the server's maximum (default 168 = one week).

The form quotes the fee before you commit, using exactly the same calculation the server charges by.

**Bags must be empty.** A backpack with things inside it cannot be listed.

## The listing fee

Charged when the lot goes up, whether or not it sells:

```
fee per lot = (ListingFeeBase + ListingFeePerItem × quantity) × durationFactor
total       = fee per lot × number of lots
```

`durationFactor` is the lot's duration divided by the server's default duration, with a floor
(default 0.5) so a one-hour lot is not free. A lot at exactly the default duration pays the standard
fee, so leaving the slider alone means an unchanged price. A server can switch this scaling off, in
which case every duration costs the same.

Defaults: `0.1` base + `0.05` per item, default duration 48 h, maximum 168 h.

If you cannot pay the fee, nothing is listed and nothing is taken.

On a server whose money is coins, the fee is charged in whole coins by a different formula, and
prices must be whole numbers. See [Coin Economy](Coin-Economy).

## Sales tax

When a lot sells, the seller receives the sale price minus **SalesTaxPercent** (default 5%). Tax is
taken from the sale, not from the listing - an unsold lot pays only the listing fee.

Where money is coins, the tax is rounded down, so sales below the threshold (20 coins at 5%) are
untaxed.

## Price hints

Selecting an item asks the server what identical items are currently listed for, so you have
something to price against instead of guessing. Hints are read from the live book, so an empty
market gives you nothing to go on.

## Limits

* **MaxActiveListingsPerPlayer** (default 20) - how many lots you may have up at once.
* **MaxListingsPerItemPerPlayer** (default 5) - how many lots *of the same item*, so one seller
  cannot fill the first page with twenty stacks of the same ore.
* **MinPrice / MaxPrice** (defaults 0.1 and 1,000,000) - guards against noise listings and against a
  mistyped price sitting at the top of the price-sorted list forever.

Your **My lots** tab shows the count against these limits.

## Cancelling

A lot **nobody has bid on** can be withdrawn from the My lots tab; the item goes back into your
pending queue to collect. Once a bid has been placed the lot is no longer yours to withdraw - ask an
admin, who can cancel it and refund the bidder.

## When a lot ends

* **With bids** - the item goes to the highest bidder's pending queue, the proceeds (minus tax) to
  you. Everyone who was outbid along the way already had their money back at the time and is told the
  lot has been decided.
* **Without bids** - the item comes back to your pending queue. The listing fee is not refunded.

Both sides get a chat message unless notifications are switched off.
