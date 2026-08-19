# Economy & House Account

## The house account

`HouseAccountUid` in `ModConfig/canauction.json` names the account the house holds money in:

* standing bids, while a lot is running;
* buy-offer escrow;
* fees and sales tax it keeps.

**Empty (the default).** Taking money destroys it and paying money creates it. This works, and it is
what the mod always did - but nothing can be checked. A standing bid is a hole in the economy until it
is handed back, and fees and tax leave for good.

**Set to a name.** The same movements become transfers between two accounts. They cannot go half
through, what the house is holding is a number you can look at, and fees and tax land somewhere.

```json
"HouseAccountUid": "auctionhouse"
```

Any name that is not a player will do. The account is opened once at startup - an account that cannot
be created is worth saying out loud in the log, rather than discovering it on the first bid, where a
refused transfer reads to the player as "you have no money" while their purse is full. If it cannot
be opened, the till falls back to the accountless behaviour for the rest of the session; a
misconfigured name must never stop trading.

If a transfer fails while an account *is* configured, the till falls back to a plain
withdrawal/deposit and logs a warning. The house's own bookkeeping is not the player's problem, and
refusing a deal they can afford would be the worse answer.

**In `REAL_MONEY` mode the account is ignored entirely.** caneconomy cannot move coins between
accounts there, so the till does not open one and logs the reason at startup. See
[Coin Economy](Coin-Economy).

## Auditing

```
/auction audit
```

With no account configured it says so and stops - there is nothing to count.

With one, it compares what the account **holds** against what the house **owes**:

```
owes = standing bids + buy-offer escrow + uncollected money in the pending queue
```

* **matches** - as it should be.
* **over** - expected. Fees and sales tax collect in the same account.
* **SHORT** - a bug has moved somebody's money. This is the only way to notice before a player does.

`/auction stats` gives the same figures without the comparison: active lots, buy offers, uncollected
items, and money held in bids and escrow.
