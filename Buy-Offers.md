# Buy Offers

A listing waits for a buyer. A **buy offer** waits for a seller: you say what you want, what you pay
per piece, and how many - and anyone carrying that item can sell into it without an auction ever
happening.

## Placing an offer

**Buy offers → Place an offer.**

1. **What to buy.** Type part of the item's name and press Search (or Enter). You do not need to own
   the item - the search runs over everything this server has. If you know the exact code you can
   type it in full (`game:ore-iron`) and it is taken directly.
2. **Price per piece** - what you pay for one.
3. **Quantity** - how many you want in total.
4. **Duration** - in game hours.

The form shows the total escrow as you type.

## The money is taken up front

The whole sum (`price × quantity`) is withdrawn when the offer is placed, not when someone fills it.
Otherwise an offer could promise more than its author has, and a seller who already handed over goods
would be told afterwards that there is nothing to pay them with.

You get the remaining escrow back when you cancel the offer or when it expires unfilled. Because of
this, **MaxActiveBuyOrdersPerPlayer** (default 10) is also a cap on how much money one player can tie
up in the market at once.

## Selling into someone's offer

The Buy offers list shows every active offer with the price per piece, how many are still wanted, and
**how many of that item you are actually carrying** - the server counts it for you, so the Sell
button is only offered for goods you really have.

Click **Sell**, choose how many to hand over, confirm. The items leave your inventory and the money
arrives immediately (it was already set aside). A partly filled offer stays up for the remainder.

The **Only mine** switch narrows the list to your own offers.

## Cancelling and expiry

Cancel your own offer at any time from the list; the unfilled part of the escrow comes back. An offer
that runs out of time is closed automatically and refunded the same way. If the refund cannot be
delivered it waits in your pending queue.

An admin can cancel any offer with `/auction cancelorder <id>`, which refunds it in the same way.

## Offers vs. listings

| | Listing | Buy offer |
|---|---|---|
| Started by | seller | buyer |
| Money moves | bid held from the bidder | full sum held from the buyer at once |
| Charged a fee | yes, a listing fee | no |
| Sales tax | yes, on the sale | no |
| Ends when | time runs out or someone buys it out | filled, cancelled, or expired |
| Partial deals | no | yes - an offer for 64 can be filled 10 at a time |
