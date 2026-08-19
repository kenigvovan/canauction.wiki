# Persistence

Everything lives in the **world save**, as ProtoBuf blobs under `SaveGame.StoreData`. There is no
separate database and no file in `ModConfig` other than the config itself.

| Key | Shape | Holds |
|---|---|---|
| `canauctionListings` | `AuctionSaveData` | Every listing, and the next id. |
| `canauctionPending` | `PendingCollectionsSaveData` | What the house owes each player - items and money. |
| `canauctionBuyOrders` | `BuyOrdersSaveData` | Standing offers, and the next id. |
| `canauctionPlayerPrefs` | `PlayerPrefsSaveData` | Who has muted auction chat. |
| `canauctionMarket` | `MarketSaveData` | The market's traded volume per item. |

Player preferences are their own blob rather than a field on one of the others: they outlive every
lot in the book, and a world saved before they existed simply has no blob at all. The same principle
applies to every blob - a missing one is an empty book, not an error.

## When it writes

`AuctionConfig.SaveMode`:

* **`Immediate`** (default) - `Save()` flushes at once. A deal that has happened is on disk before
  the player is told about it, so no crash can undo half of it.
* **`Deferred`** - `Save()` only marks the book dirty; a 5-second tick flushes it. Cheaper on a very
  large book, at the price of losing the last few seconds of trading - which means paying for some
  lots twice. A considered choice rather than a tuning knob.

Both modes also flush on `GameWorldSave` and on `/auction save`.

The market's `SaveShared` hook points at the auction's flush, because one market deal writes the
shelf *and* what the buyer is owed, and the second half lives in the auction's blobs.

## Item storage

Listings and pending entries store items as **bytes** (`ItemBytes`), not as codes. That preserves
attributes, durability and contents. The consequence is that an item whose mod has been removed
cannot be rebuilt; `/auction pending` marks such entries `BROKEN` and `/auction droppending` is how
they are cleared.

Listings also keep `ItemCode` alongside the bytes, for matching one lot against another - the display
name would work too, until a server changes language or a mod renames an item.

## Compatibility

* Enums that travel or are stored (`EnumAuctionSort`, `EnumListingScope`, `EnumAuctionAccess`,
  `EnumAuctionSaveMode`) are part of the format. **Add to the end.**
* ProtoBuf member numbers are the format. Never renumber; add new ones.
* A lot listed before categories existed carries an empty `Category` and answers to "any category"
  only - old data must survive a new field, not be migrated.
