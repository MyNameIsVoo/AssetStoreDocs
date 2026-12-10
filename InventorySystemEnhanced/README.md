# Support

___

[![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/erochinsam) [![Patreon](https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white)](https://patreon.com/ErochinSam) [![Boostry](https://img.shields.io/badge/Boosty-F16061?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/erochinsam/donate)
![GitHub Follow](https://img.shields.io/github/followers/MyNameIsVoo?label=MyNameIsVoo&style=social)

> Don't forget to leave feedback! It helps me a lot in development!

![Start Image](images/CardImage_420x280.png)

# Inventory System Enhanced

___

![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white) ![Unity](https://img.shields.io/badge/unity-%23000000.svg?style=for-the-badge&logo=unity&logoColor=white) ![Version](https://img.shields.io/badge/version-1.1.2-blue.svg?style=for-the-badge)

![Start Image](images/Screenshot_0.png)

A complete grid inventory for shooters, survival and extraction games: equipment slots on a paper doll, grids with items of any size, nested containers (backpacks, rigs, weapons with mods), loot crates and bodies, weight, quick slots, item use, drag and drop with live feedback, 3D item icons, saving and loading — and a full set of editor tools to configure all of it without writing code.

Find the asset on Unity [Asset Store](https://u3d.as/4e9u).

Add-ons: [Crafting](../InventorySystemEnhancedCrafting/README.md) ([Asset Store](https://u3d.as/4g2n)) · [Trading](../InventorySystemEnhancedTrading/README.md) ([Asset Store](https://u3d.as/4gbS)) · [Network](../InventorySystemEnhancedNetwork/README.md) ([Asset Store](https://u3d.as/4gc2)) · [Modding](../InventorySystemEnhancedModding/README.md).

Try it first: [PC demo build](https://drive.google.com/file/d/1dj9RIhgFFqJsiuWYELHAooAARBU4WqGz/view?usp=drive_link) · discussion on the [Unity forum](https://discussions.unity.com/t/comming-soon-inventory-system-enhanced/1738877).

> Requires the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7) 1.4.8 or newer** — a separate asset that is **not included** in this package. Import it first, then the inventory. The Setup Wizard checks everything the plugin needs and fixes most of it with one click.

[![YouTube](https://img.shields.io/badge/Watch_Video-YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://www.youtube.com/@voochannel7151)

# About

___

![Start Image](images/CoverImage_1950x1300.png)

**About:**

Inventory System Enhanced is a data-driven inventory. Items are described in json configs and composed of independent *features* (stack, weight, durability, consumable, container, equippable, stats…). Containers are grids or single slots and nest to any depth. Every change — move, rotate, equip, split, merge, use, drop, pick up — is a validated *operation* with a clear refusal reason, which keeps the inventory consistent, savable and ready for multiplayer (the [Network](../InventorySystemEnhancedNetwork/README.md) add-on does exactly that). The UI, the demo player and the editor tools are built on top of that core and never bypass it.

**Features:**

*Items and containers*

- Grids with items of any width and height, 90° rotation, nested containers of any depth
- Paper doll with equipment slots (helmet, headset, glasses, mask, armor, rig, backpack, primary, secondary, holster, sheath, armband, secure container) — add your own in json
- Items built from features: Info, Stack, Weight, Durability, Consume, Container, Equippable, Stats, Rarity — plus your own features without editing the core
- 80+ ready-made items: weapons with mods (sights, muzzles, magazines), ammo, gear, medical, food, loot — with 3D models and icons
- Magazines: load rounds by dropping them on the magazine, unload, remove magazine, round counter on the slot
- Locked containers (quests, perks), read-only grids, manual-only grids, filters by class, subclass and tag

*Gameplay*

- Weight system: soft thresholds (Normal / Overweight / Critical) and a hard limit; unloading an overweight inventory is always allowed
- Quick slots: bind by drag or by number key; a slot follows the item type, so the next medkit takes the place of the used one
- Item use with duration, interruption and progress bars; effects delivered to any receiver (health, hydration, energy — your own stats)
- Loot tables: guaranteed and weighted rolls, nested tables, random picks by filter, deterministic by seed, rolled once and saved
- Loot crates and enemy bodies: open a container or a body, see its equipment on a mannequin, take everything with one click
- World items: drop in front of the player, pick up, a 3D model on the ground with its mods, highlight and prompt on the crosshair
- Equipment shown on the character in the scene: helmet, armor, rig, backpack, weapons with their mods

*User interface*

- Drag and drop with a live ghost; drop preview colored by result (place / merge / nest / swap / refused); area swap of a group of items; auto scroll at the edges
- Context menu, gesture presets (click, double click, modifiers, hotkeys), key hint bar, confirmations, notifications with the refusal reason
- Item windows: inspect with a 3D turntable preview, stats and description; open a container window; resizable, draggable, several at once
- Tooltips assembled from modules; rarity glow; durability bar; broken / rare marks
- Storage filters, name search and sort order (size, class, type, name, weight); one-click auto sort of a grid
- Item icons rendered from the 3D models at runtime, with the mounted mods; baked sprites as fallback
- Full UI theme (*Tactical Dark*): palette, rarity colors, animation liveliness, "less motion" mode; everything in prefabs, Inter font included
- Synthesized UI sound set out of the box; every event has its own entry with volume, cooldown and random variants
- Unity Input System: keyboard and gamepad bindings in the plugin's own action asset; map any action to your own
- Localization: all UI texts by key, English and Russian included, language switch at runtime

*Saving and architecture*

- Saving and loading through the [C.O.R.E.](https://u3d.as/3ua7) save system: versioned format, migrations, aliases for renamed items and layouts; items of a removed package are kept, nothing is lost
- Multiple characters per registry, several inventories per owner, owners that come and go with the scene
- Clean architecture: the core has no UI and no scene references (compiler-enforced); your game extends it through registries, rules and interfaces — never by editing the base
- Json configs with *fragments*: mods and packages add to a config without editing it
- Debug console commands and a live Debugger window

![Start Image](images/Screenshot_1.png)

![Start Image](images/Screenshot_2.png)

![Start Image](images/Screenshot_3.png)

![Start Image](images/Screenshot_4.png)

![Start Image](images/Screenshot_5.png)

![Start Image](images/Screenshot_6.png)

# Editor tools

___

Every window opens from **Tools › Inventory**. The windows are built on the [C.O.R.E.](https://u3d.as/3ua7) Editor Kit, share one language setting and open the manual at the right chapter with their **?** button.

## Welcome


The front door: what the package is, the installed version, the changelog, and the [expansion packages](#expansion-packages) that plug into it.

## Config Editor

![Start Image](images/Editor_ConfigEditor.png)

Edits every inventory config — items, layouts, loot tables, item actions, filters, sounds, settings — as a form instead of raw json. Enum values, localization keys and references to other configs are offered as lists and checked as you type; a *Problems* page lists everything broken; *Rename* rewrites every reference. Edits of installed packages and config fragments are merged the way the game merges them and written back to the file that owns the value. Diff and Revert before you save.

## Setup Wizard

![Start Image](images/Editor_SetupWizard.png)

Checks what the project still needs — the installed [C.O.R.E.](https://u3d.as/3ua7) version and API, scripting backend, stripping, scenes in Build Settings, resource settings, bundles, the icon studio layer, the render pipeline, item models, icons — and fixes most of it with one click. Opens by itself when something blocking is found.

## New Item

![Start Image](images/Editor_NewItem.png)

Creates an item step by step: id, visual, size, features, texts; a live json preview of the future entry is shown while you fill the steps. The result lands in the Config Editor as an unsaved edit.

## Debugger

![Start Image](images/Editor_Debugger.png)

In Play Mode: every inventory with its weight and flags, containers drawn as in the game (items on the grid cells, slots, nested containers), an item inspector with the state of each feature, grant and destroy items, and a journal of every executed operation with its targets and result — filter refusals, search, pause, copy.

## Settings

![Start Image](images/Editor_Settings.png)

Editor settings (yours and the team's), the UI theme with color samples and rarity previews, game settings such as baking icons and setting up item models.

## Manual

![Start Image](images/Editor_Manual.png)

The full documentation inside the editor: searchable chapters on wiring the scene, the player, saving, weight, loot, quick slots, magazines, adding items / slots / features / info modules, config fragments, UI, controls, theming, extending the core, console commands. The same chapters ship as Markdown files.

# Demo

___

The package includes a playable demo scene (`Demo/InventoryDemo.unity`) with a first/third-person player, a stash, loot crates (armory, canteen, heavy cache, locked vault), enemy bodies with loot, items on the ground and a camp with a teleport anchor. Every exhibit has a sign explaining what to try. `Tab` opens the inventory. The whole demo lives in one folder and can be deleted without breaking the plugin.

Try the demo without Unity: [PC demo build](https://drive.google.com/file/d/1dj9RIhgFFqJsiuWYELHAooAARBU4WqGz/view?usp=drive_link).

# Expansion packages

___

Expansion packages are separate Asset Store assets, each with its own documentation. Each one plugs into the base without editing it, and they work together:

- **Crafting** — hideout-style stations, recipes, crafts that run on game time, blueprints and learned recipes. [Documentation](../InventorySystemEnhancedCrafting/README.md) · [Asset Store](https://u3d.as/4g2n)
- **Trading** — traders with their own stock, buy and sell for money, offers that run out and restock. [Documentation](../InventorySystemEnhancedTrading/README.md) · [Asset Store](https://u3d.as/4gbS)
- **Network** — server-authoritative multiplayer: the server runs every operation, clients predict and correct themselves. [Documentation](../InventorySystemEnhancedNetwork/README.md) · [Asset Store](https://u3d.as/4gc2)
- **Modding** — parts on the mounts of items and units, parts on parts, the stats of a build, presets. [Documentation](../InventorySystemEnhancedModding/README.md)

# Compatibility

___

![Unity](https://img.shields.io/badge/Tested-Unity6-000.svg)
Compatible with the following versions of **Unity**:
- **Unity 6000.0** or higher (tested on **6000.3**)

Supported render-pipelines:
- ![Unity](https://img.shields.io/badge/BuildIn-000.svg)
- ![Unity](https://img.shields.io/badge/URP-000.svg) *(see the URP fix below)*

Not Supported render-pipelines:
- ![Unity](https://img.shields.io/badge/HDRP-000.svg)

Requires:
- **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7) 1.4.8+** (not included)
- Scripting Backend **Mono**, Api Compatibility Level **.NET Standard 2.1** or newer, Managed Stripping **Disabled**
- Active Input Handling **Input System** (or *Both*)

# Platform

___

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0078D6?style=for-the-badge&logo=linux&logoColor=white) ![MacOS](https://img.shields.io/badge/MacOS-0078D6?style=for-the-badge&logo=apple&logoColor=white)

# Before Run

___

1. Import the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7)** (1.4.8 or newer) into the project.
2. Import **Inventory System Enhanced**.
3. Open **Tools › Inventory › Setup Wizard** and let it fix what it finds (scripting backend, stripping, scenes, resources, bundles, the `InventoryIcons` layer — Tags and Layers do not come with a package — and, under URP, the materials).
4. Open `Demo/InventoryDemo.unity` and press Play. `Tab` or `I` opens the inventory, `E` interacts, `V` switches the camera, `1–0` are the quick slots; inside the inventory `R` rotates, `F` uses, `X` drops, `Ctrl`+drag splits, `Ctrl`+click transfers, `Alt`+click equips.

To put the inventory into your own scene, follow the **Scene wiring** chapter of the Manual (**Tools › Inventory › Manual**).

## URP fix

___

The plugin is made for the **Built-in** render pipeline. The inventory itself (grids, slots, drag and drop, windows, saving) is pure UI and works in **URP** as is; three things need a hand:

1. **Materials.** The item models and the demo level use the Standard shader. With the URP asset set in Graphics settings, open **Tools › Inventory › Setup Wizard** and press **Fix** on *Render pipeline*: every material of the plugin and its packages is converted to URP Lit in one click (your own materials are not touched). Pink models mean this step was skipped. Materials the plugin builds at runtime pick URP Lit by themselves.
2. **Item icons.** The runtime icon renderer (icons drawn from the 3D models with their mods) uses the Built-in camera path. Switch it off in `Resources/Configs/inventory.json` — `"IconRendering": { "Enabled": false }` (or in **Config Editor › Inventory settings › Icon Rendering**). The plugin falls back to the baked icon sprites shipped for every item (`Bundles/Sprites/Items`). For your own items, bake their icons in a Built-in project with **Settings › Game settings › Bake icons** or draw them by hand as `ItemIcon_{Visual}_{Size}.png`.
3. **World blur.** The blurred backdrop behind the open inventory renders the scene cameras through a Built-in shader. If it shows black, disable the `UiWorldBlur` component on the inventory canvas prefab — the screen keeps its dim.

That is all; the Setup Wizard reports the rest.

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

If you're uncertain about any asset's workings or have questions before purchasing, please do not hesitate to reach out. We will do our best to answer your questions. Please read this before purchase to avoid any unwelcome surprises.

This policy attempts to clarify the [asset store EULA's](https://unity.com/pt/legal/as-terms) legal jargon and specifies the practical cases that it does, or does not cover. It does not add refund conditions that aren't already covered by it.

All Asset Store sales **are final** as per the EULA section 2.2.9, which is agreed upon at checkout. Digital purchases cannot be returned once downloaded, hence it's required to agree to waive the right to a refund. Clicking the "Download" button finalizes this agreement.

This is because it is impossible to ensure the package files are deleted after a refund is issued. Keeping both the package and its monetary value is not a fair trade. Therefore, some conditions must be met in order to avoid abuse or supporting impulsive purchases:
**Conditions that justify a refund:**
- You have not yet downloaded the asset (verified through invoice number).
- Accidental purchase, or on wrong account (only valid if not yet downloaded).
- The asset was removed from the store within 4 weeks of purchasing.
- The asset fails to work as advertised, or there is a vital incompatibility with existing systems (within the confines of the supported platforms, capabilities, and versions). And cannot be resolved in a future update or a hotfix.

**Requests are declined if:**
- The invoice date exceeds 14 days prior to the request.
- You appear to not have read, misread or misunderstood the store page description ("as advertised"), or otherwise failed to inform yourself through the linked online documentation. This includes details such as:
- Minimum/maximum compatible or supported Unity versions
- Compatible or supported platforms
- Scriptable Render Pipeline compatibility (including the built-in RP)
- Listed features and limitations
- The asset is claimed to no longer be used.
- The package in question went on sale, or an upgrade discount was introduced, shortly after a full-price purchase was made.

If you find you are in accordance with these conditions, please get in touch on the basis of your request.

# Updates

___

**1.1.2**
- Art: no cross anywhere. The medical items are lettered instead — MED on the bandage and the car first aid kit, MEDIC on the IFAK, MEDICINE on the medicine case — in their models and icons; the health stat shows a heart and the Meds filter tab a capsule.
- New screenshots, store images and trailer.

**1.1.1**
- Art: the medical items (bandage, car first aid kit, IFAK, medicine case) carry a green first-aid cross instead of a red one, in their models and icons. New palette material `Pal_Green`.
- Manual: the *Demo scene* chapter names the Trading add-on's demo traders by their new names (Armorer, Medic).
- Texts: the manual, the editor windows and the bundled AI skill describe the plugin in genre words; they no longer name another game.

**1.1.0**
- Requires C.O.R.E. 1.4.8 or newer (1.0 needed 1.3.90): update C.O.R.E. first, then import this version. The plugin no longer refers to GameToolkit Localization, the In-game Debug Console shim or C.O.R.E.'s old audio API. The manual chapter *Upgrading from 1.0 to 1.1* walks through it.
- New operation `ChangeDurability` (server-only) wears an item down or repairs it through the executor, so the change replicates; `DestroyWhenBroken` destroys an item at 0 durability.
- New item flag `Unique`: every item of the kind keeps its own state and never joins another stack.
- Every operation that moves, spends or creates an item now reports it (`IItemMovingOperation`, `IItemCreatingOperation`), so a rule guarding a vault, a stock or a mount no longer has to list operation types and nothing slips past it. The drag preview asks the same rules the executor does.
- Batches, restore, type scan and event listeners are safe against code that throws: a failing operation or listener is logged and the others still run.
- Enter Play Mode without a domain reload is supported: the play-session statics are cleared in one place, `InventoryStatics.Reset()`.
- New `IInventoryStartupSave` hands the inventory a save the game keeps outside C.O.R.E.'s location data.
- Performance: fewer allocations in unit operations, item and character previews and the icon studio.
- Welcome window: a review card, and the editor no longer opens the window at start for an unreleased changelog.
- Manual: a *How-to* group (first item in 10 minutes, adding the inventory to an existing game, an item with a 3D model, a loot crate, a backpack with two grids, removing an add-on without losing saves) and the chapters *Upgrading from 1.0 to 1.1*, *Choose a workflow*, *Renaming and restructuring safely*, *Terminology*, *Troubleshooting* and *Removing the plugin or the demo*, in English and Russian.
- Fixes: resizing and unbinding of embedded inventory panels, weight limits past 2.1 billion units, config picker suggestions for json fields in any case, newer Unity 6 (uGUI 2.6) layout API, a fallback character slot's silhouette, theme copy for the game.

**1.0.0**
First release
