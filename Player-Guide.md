# Player Guide

## Opening the auction house

Press **J** (rebindable in Settings → Controls), or right-click an **auction stall** block.

What you can do from where depends on how the server configured access - see
[Access Control](Access-Control). On a server that restricts trading, you can usually still *read*
the book from anywhere; only bidding, selling and collecting are held to the market. The window tells
you where to go if you try something from the wrong place, including the distance and a compass
direction.

Your balance is shown at the top of every page. Prices are in the smallest coin
[caneconomy](https://mods.vintagestory.at/caneconomy) knows about.

## The tabs

| Tab | What it is |
|---|---|
| **Browse** | Everything currently up for auction. |
| **Sell** | Put your own items up - see [Selling](Selling). |
| **Buy offers** | Standing offers to buy, yours and other people's - see [Buy Offers](Buy-Offers). |
| **My bids** | Lots you have bid on, winning or outbid. |
| **My lots** | Your own active lots, with a count against the server's limit. |
| **Market** | The shop, if the server enabled it - see [Market](Market). |
| **Admin** | Only visible to accounts with the `controlserver` privilege. |

The window refreshes itself every few seconds, so a lot someone else just bought disappears without
you touching anything.

## Browsing

The Browse page carries a search box and filters:

* **Search** - by item name. Type and press the button or Enter.
* **Category** - food, tools, clothing, blocks, resources. Worked out when the lot was created.
* **Sort** - newest, price low/high, ending soon, or **unit price** - the only honest way to compare
  a stack of 8 against a stack of 64.
* **Buyout only** - hide lots you cannot simply take now.
* **Hide mine** - your own lots out of the way.
* **Affordable only** - nothing above your balance.

Each row shows the item, the standing bid (and how many bids there have been), the buyout price if
there is one, and the time left. The countdown ticks live - it does not wait for the next refresh.
Time left is coloured: white far out, amber under six hours, red in the last hour.

**Find similar** on a row searches for the same item, so you can see what everyone else is asking
before you bid.

## Bidding

Click **Bid**. The dialog shows the minimum you may offer:

* the start price, if nobody has bid yet;
* otherwise the standing bid plus a step - a percentage of it (default 5%), but never less than a
  configured absolute minimum, so cheap lots still move.

The money is taken when the bid is placed and held by the house. When you are outbid it comes back
immediately and you get a message. You cannot bid on your own lot.

**Anti-snipe.** A bid inside the last few game minutes (default 5) pushes the close back by the same
amount. Both bidder and seller are told the lot was extended. Waiting for the last second gains you
nothing.

## Buyout

If the seller set a buyout price, **Buy now** ends the lot at once. The item goes to you, the
proceeds (minus sales tax) to the seller, and anyone who had bid gets their money back.

## Collecting what you won

Items and money you are owed do not appear in your bags by magic - they go into a **pending** queue
first, and the auction window shows a collect button when anything is waiting. This is what happens
when your inventory was full, when you were offline, or when a payout failed.

You are told how many things are waiting when you log in. On most servers pending items can be
collected from anywhere, even when trading is restricted to a market square - a finished deal is a
handover, not a trade. Collecting with a full inventory is refused and says so; nothing is lost.

## Notifications

The switch in the window header turns off chat messages about your lots (outbid, sold, expired).
Answers to something you just did always arrive, whatever the switch says.

## Where is the auction house?

`/auction where` tells you what the rule is on this server, and if there is a trading zone, how far
away it is and in which direction.
