# Support

___

[![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/erochinsam) [![Patreon](https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white)](https://patreon.com/ErochinSam) [![Boostry](https://img.shields.io/badge/Boosty-F16061?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/erochinsam/donate)
![GitHub Follow](https://img.shields.io/github/followers/MyNameIsVoo?label=MyNameIsVoo&style=social)

> Don't forget to leave feedback! It helps me a lot in development!

![Start Image](images/CardImage_420x280.png)

# Inventory System Enhanced — Trading

___

![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white) ![Unity](https://img.shields.io/badge/unity-%23000000.svg?style=for-the-badge&logo=unity&logoColor=white) ![Version](https://img.shields.io/badge/version-1.1.0-blue.svg?style=for-the-badge)

![Start Image](images/Screenshot_0.png)

Traders for any game built on [Inventory System Enhanced](https://u3d.as/4e9u): RPG, survival, adventure, looter or shooter. A trader's stock is an ordinary inventory on the screen: the player buys out of it for money, another currency or by barter, sells what it carries, and buys back what it just sold. Stock runs out and restocks on game time, traders have money and loyalty levels of their own, and two players can swap items in one safe exchange. Traders are JSON, every trade is a validated operation, and the add-on edits no file of the base.

Find the asset on Unity [Asset Store](https://u3d.as/4gbS).

> Requires **[Inventory System Enhanced](https://u3d.as/4e9u) 1.1.0 or newer** and the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7) 1.4.8 or newer** — separate assets that are **not included** in this package. Import them first, then the add-on. The Setup Wizard checks everything the add-on needs and fixes most of it with one click.

Discussion on the [Unity forum](https://discussions.unity.com/t/comming-soon-inventory-system-enhanced/1738877) · documentation of the base: [Inventory System Enhanced](../InventorySystemEnhanced/README.md).

[![YouTube](https://img.shields.io/badge/Watch_Video-YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://www.youtube.com/@voochannel7151)

# About

___

![Start Image](images/CoverImage_1950x1300.png)

**About:**

Inventory System Enhanced — Trading adds traders to the base's inventory screen without touching the base. A trader's stock is an ordinary inventory shown in the target zone of the screen, so everything the player already knows — grids, tooltips, drag and drop, filters — works on it. The package adds configs, operations, a stock rule, a save block, item actions, a price block for the tooltip and two panels. Every trade — buy, sell, buy back, exchange — is a validated *operation* with a clear refusal reason; nothing enters or leaves a stock except by trading.

**Features:**

*Traders and stock*

- Traders described in JSON: a stock layout, a currency, the share of an item's value they pay, what they buy, a description, a portrait and a colour
- Offers with a price or the item's value at the rate, another currency, barter lines, an amount, a restock time, a minimum loyalty level and a per-customer limit
- Limited offers run out and restock on game time; unlimited offers never run out
- Rotating assortments rolled from loot tables of the base
- Stock sorted by price, with category tabs and search

*Money*

- Currencies with exchange rates: every price is written in the base currency and converted at the rate; an exchanger is just a trader who sells and buys a currency
- Money as items that weigh and take room, or as a balance per currency kept in the save; your own wallet through `ICurrencyWallet`
- Price tooltips on offers and on items in the bag, an amount dialog, goods placed straight into a free slot or an empty equipment slot

*Barter*

- An offer may ask for items instead of money; a barter window shows what you give against what you have, green or red
- Items of a barter are taken from the smallest stacks first, never what is worn, mounted or loaded

*Selling*

- A sell box per trader with the total on the button and the money and weight before and after
- *Add junk* lays every item the trader buys of the junk sort types into the box; "do not sell" marks protect an item from every sale
- A confirmation for dear sales; unknown items keep their price
- Buyback at exactly the price of the sale, until the trader panel closes

*Economy*

- Traders have money of their own: they pay out of it, take in what players pay and refill on a timer
- Loyalty levels: reputation grows with what a customer spends; each level has a discount and a bonus on what the trader buys; an offer may need a level
- Per-customer limits: one player of a shared session cannot buy an offer out
- A trade history per customer, saved with the game

*Exchange*

- Two players lay out items, both agree to exactly what both boxes hold, and everything swaps in one step or nothing moves
- Any change of either box takes both words back by itself
- A courier in the demo stands in for a second player

*Rules and code*

- 12 validated operations and 20 named refusal reasons
- Price modifiers (`ITradingPriceModifier`), trade conditions (`ITradeCondition`) and events — bought, sold, level up, offers and exchanges changed — for your own rules
- Everything saved with the base's save: offers, timers, money, balances, standing, marks and history; older versions are read
- Full C# source in separate assemblies: runtime, UI, art, editor, demo, tests
- Texts in English and Russian (runtime, editor, manual); sounds for buying, selling and exchanging
- Works together with every other Inventory System Enhanced add-on, multiplayer through [Network](../InventorySystemEnhancedNetwork/README.md) with no extra code

![Start Image](images/Screenshot_1.png)

![Start Image](images/Screenshot_2.png)

![Start Image](images/Screenshot_3.png)

![Start Image](images/Screenshot_4.png)

![Start Image](images/Screenshot_5.png)

![Start Image](images/Screenshot_6.png)

![Start Image](images/Screenshot_7.png)

![Start Image](images/Screenshot_8.png)

# How it plays

___

1. The player walks up to a trader and presses `E`: the inventory screen opens with the trader panel on the right.
2. The stock shows one item per offer with the price for this player on top and what the player may still buy at the bottom. A click opens the amount dialog, or the barter window for a barter offer.
3. To sell, the player drags items into the sell box — only what the trader buys goes in — and presses **Sell**: the whole box or nothing. **Sell** in an item's menu sells a single item at once.
4. What was sold goes to the buyback box with the price it fetched. **Buyback** buys it back for exactly that, until the panel closes.
5. What a customer spends raises its reputation at the trader. A higher level means a discount, a better price for what the trader buys, and offers that were locked.
6. **History** lists the last trades. The trader's card shows its level, its money and, on a click, its terms.
7. To exchange with another player, walk up to them: `E` opens the exchange panel. Both lay out what they give, press **Agree**, and the swap completes.

The stock itself is only looked at and bought from, never rearranged: dragging an offer out, dropping something in, splitting, equipping or destroying it is refused with "Buy it from the trader" or "Sell it to the trader".

# Editor tools

___

The windows open from **Tools › Inventory** and are built on the [C.O.R.E.](https://u3d.as/3ua7) Editor Kit, like the base's. The **?** button of each opens the manual at the right chapter.

## Trading Economy

![Start Image](images/Editor_EconomyPrices.png)

Reads the config files — no Play Mode needed — and shows the economy the traders make together, in the base currency: what each item costs at the cheapest trader selling it, what it fetches at the trader paying most, and the **spread** between the two. Below zero a player makes money buying at one trader and selling to another.

![Start Image](images/Editor_EconomyTraders.png)

Two more pages: *Arbitrage* lists every way to make money from nothing — an offer that sells for less than some trader pays for it, a barter that gives more than it costs — red at loyalty level 1, yellow only at the traders' top levels; *Traders* shows each trader's terms at a glance: currency, offers for money and by barter, the share it pays, its levels. The window applies the runtime rules, but does not see price hooks of your code or rotated assortments.

## New Trader

![Start Image](images/Editor_NewTrader.png)

Makes a trader in three steps: the id, name, template, currency and colour; the stock and terms; and, on request, the trader's object in the open scene, where the scene view looks. Templates: general goods, weapons, medic, outfitter, fence and exchanger. A live preview of the config entry is shown while you fill the steps; the result lands in the Config Editor as unsaved changes to review and save.

## Config Editor

![Start Image](images/Editor_ConfigEditor.png)

Traders and currencies are edited as a form instead of raw JSON, with Trading's own checks added to the *Problems* page — the arbitrage findings among them. Diff and Revert before you save.

## And more

- **New Item** gets a price step.
- **Debugger** gets two pages while the game runs: *Trading* (offers left, restock times) and *Trading customers* (traders' money, standing, history, exchanges).
- **Setup Wizard** checks the base version the add-on needs.
- **Manual** — the chapters of the add-on in the base's Manual, group *Trading*: setup, how it plays, every config field, ids and codes, saving, multiplayer, the economy window, the wizard, money and currencies, loyalty, offers, selling, exchange, history and feedback, and the automated tests. The same chapters ship as Markdown files.

# Demo

___

The package includes a [demo scene] (https://drive.google.com/file/d/1uy5wENqu_zz7cZ877s9jr50xRv22LVw5/view?usp=sharing) with the base's first/third-person player and a hall walked in order, with a wall panel at each stop that says what to try. `Tab` opens the inventory, `E` interacts.

- **Goods to sell** — a crate of valuables, armour, meds and rations for the sell box.
- **Traders in roubles, dollars and euros** — each with its own stock, terms and loyalty levels: limited offers with long and short timers, offers for barter, an offer that opens at a higher level, offers limited per customer, a trader that buys only meds and provisions, and one with a **rotating assortment** rolled from a loot table.
- **A courier** — a stand-in second player to try the exchange alone: it joins, lays out what it carries and agrees as soon as you have.

The whole demo lives in one folder and can be deleted without breaking the add-on.

# Works with other add-ons

___

The add-on works together with every other Inventory System Enhanced add-on. With [Network](../InventorySystemEnhancedNetwork/README.md) trading is multiplayer with no extra code: operations travel as they are, offers, money, standing and exchanges are replicated through a module state, and the server alone decides. With the Network package keep `AllowSharedInventories` on (the default) or let the stocks through a `SharedFilter`, and leave `SendOnlyPermittedStates` off so a client sees the partner's exchange box.

- [Inventory System Enhanced](../InventorySystemEnhanced/README.md) — the base, on the [Asset Store](https://u3d.as/4e9u)
- [Inventory System Enhanced — Crafting](../InventorySystemEnhancedCrafting/README.md) on the [Asset Store](https://u3d.as/4g2n)
- [Inventory System Enhanced — Network](../InventorySystemEnhancedNetwork/README.md) on the [Asset Store](https://u3d.as/4gc2)
- [Inventory System Enhanced — Modding](../InventorySystemEnhancedModding/README.md)

# Compatibility

___

![Unity](https://img.shields.io/badge/Tested-Unity6-000.svg)
Compatible with the following versions of **Unity**:
- **Unity 6000.0** or higher (tested on **6000.3**)

Supported render-pipelines (as the base):
- ![Unity](https://img.shields.io/badge/BuildIn-000.svg)
- ![Unity](https://img.shields.io/badge/URP-000.svg) *(see the [URP fix](../InventorySystemEnhanced/README.md#urp-fix) of the base)*

Not Supported render-pipelines:
- ![Unity](https://img.shields.io/badge/HDRP-000.svg)

Requires:
- **[Inventory System Enhanced](https://u3d.as/4e9u) 1.1.0+** (not included)
- **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7) 1.4.8+** (not included)
- Scripting Backend **Mono**, Api Compatibility Level **.NET Standard 2.1** or newer, Managed Stripping **Disabled**

Unity packages:
- **uGUI** with **TextMesh Pro** and **Newtonsoft Json**
- **Test Framework** — for the tests

Input: mouse and keyboard, as the base. No gamepad navigation or touch in the panels yet. Restock and refill timers run while the game runs, not while it is closed.

# Platform

___

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0078D6?style=for-the-badge&logo=linux&logoColor=white) ![MacOS](https://img.shields.io/badge/MacOS-0078D6?style=for-the-badge&logo=apple&logoColor=white)

PC only. The Mono backend and disabled stripping, as C.O.R.E. requires, rule out iOS, WebGL and consoles.

# Before Run

___

1. Import the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7)** (1.4.8 or newer) and **[Inventory System Enhanced](https://u3d.as/4e9u)** (1.1.0 or newer) into a Unity 6 project, then import **Inventory System Enhanced — Trading**.
2. Open **Tools › Inventory › Setup Wizard** and let it fix what it finds.
3. Open `Trading/Demo/TradingDemo.unity` and press Play. Walk up to a trader and press `E`; `Tab` opens the inventory.
4. Make your own trader with **Tools › Inventory › New Trader**, then check it in **Tools › Inventory › Trading Economy**.

## Your own scene

Follow the **Setup** chapter of the Manual (**Tools › Inventory › Manual**, group *Trading*). In short:

1. Add `TradingInstaller` and `TradingUiInstaller` to the Scene Context object and put both into its Installers list **after the base installers** — an installer missing from that list never runs, and nothing warns.
2. Fill `TradingUiInstaller`: the info modules asset (the price block of the tooltip and the Inspect window), the trader panel prefab, the exchange panel prefab and the three sounds, all shipped with the package. Without the trader panel a stock shows in the base storage panel and trading goes through the item menu alone.
3. Set `TradingInstaller.Settings`: the layouts of the inventories that trade, the wallet mode (items or balance), the sale confirmation limit, the buyback and exchange layouts, the history length. Every machine of a networked session must use the same values.
4. Place the traders: an object with a collider, an `InventoryOwnerBehaviour` (layout `trading_trader_<id>`, persistent key `trading_stock_<id>`, *Save Contents* off) and a `LootContainerInteractable` with the verb for trading. The New Trader wizard makes the config, the layout and this object for you.
5. For exchanges, put `TradingExchangeInteractable` on every character others may exchange with.

# Contacts

___

[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?style=for-the-badge&logo=Facebook&logoColor=white)](https://www.facebook.com/profile.php?id=100004418195249) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=Instagram&logoColor=white)](https://www.instagram.com/sam.eroch/) [![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sam-erochin-927a629b/) [![X](https://img.shields.io/badge/X-%23000000.svg?style=for-the-badge&logo=X&logoColor=white)](https://x.com/VooChannel) [![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://www.youtube.com/@voochannel7151) [![Discord](https://img.shields.io/badge/Discord-%23FF0000.svg?style=for-the-badge&logo=Discord&logoColor=white)](https://discord.gg/d8Q7VEYk)

E-mail: choco.16mail@mail.ru
Forum: [Unity Discussions](https://discussions.unity.com/t/comming-soon-inventory-system-enhanced/1738877)
My other [ASSETS](https://assetstore.unity.com/publishers/18484)

# Bug-reports

___

If you find a bug or have any suggestions for improvement, please let us know: choco.16mail@mail.ru

# Refund policy

___

The refund policy is the same as for the base asset: see [Refund policy](../InventorySystemEnhanced/README.md#refund-policy) of Inventory System Enhanced.

# Updates

___

**1.1.0**
- Requires Inventory System Enhanced 1.1.0 and C.O.R.E. 1.4.8 or newer.
- Demo traders renamed: Armorer, Medic, Contractor and Smuggler (ids `armorer`, `medic`, `contractor`, `smuggler`). Saved stock and reputation of the old ids are not carried over.
- Texts: the README, the manual and the bundled AI skill describe the add-on in genre words; they no longer name another game.
- New: traders can buy a container or weapon with its contents (`SellWithContents`), each item inside paid as if sold on its own.
- New: prices that follow supply — a trader's optional `Supply` lowers what it pays for a kind with every full stack sold, never below a floor, and recovers with time.
- Buy, Sell All, *Add junk* and exchanges tell the rules of other packages what they move, so a Modding mount or a Crafting output grid guards against trades as it does against a drag.
- Prices are taken as written (no off-by-one rounding), a currency is always worth its rate, and a price that is no number closes the offer instead of selling for 1.
- Barter: a line naming no item or less than one unit no longer makes an offer free; lines of the same kind are paid as their sum.
- Reputation no longer grows from buying a currency; "do not sell" marks survive merges and are never paid out as barter.
- Deliveries, carts and player exchange are safer: a failed delivery is retried at a set pace and redirected to its buyer, an unjoined exchange request lapses, and the trading state no longer grows with every seller that came and went.
- One unreadable value in the trading save no longer drops the block.
- Config Editor and New Trader wizard checks, a language switch that no longer closes trader panels, and more shipped tests.

**1.0.0**
First release
