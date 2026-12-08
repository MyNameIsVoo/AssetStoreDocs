# Support

___

[![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/erochinsam) [![Patreon](https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white)](https://patreon.com/ErochinSam) [![Boostry](https://img.shields.io/badge/Boosty-F16061?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/erochinsam/donate)
![GitHub Follow](https://img.shields.io/github/followers/MyNameIsVoo?label=MyNameIsVoo&style=social)

> Don't forget to leave feedback! It helps me a lot in development!

![Start Image](images/CardImage_420x280.png)

# Inventory System Enhanced — Crafting

___

![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white) ![Unity](https://img.shields.io/badge/unity-%23000000.svg?style=for-the-badge&logo=unity&logoColor=white) ![Version](https://img.shields.io/badge/version-1.1.0-blue.svg?style=for-the-badge)

![Start Image](images/Screenshot_0.png)

Crafting for any game built on [Inventory System Enhanced](https://u3d.as/4e9u): survival, RPG, adventure, looter or shooter. A station in the scene keeps its own inventory for every crafter. A craft spends its inputs at once, runs on game time, and the finished items wait in the station's output grid until the player takes them. Recipes are JSON, every step is a validated operation, and the add-on edits no file of the base.

Find the asset on Unity [Asset Store](https://u3d.as/4g2n).

> Requires **[Inventory System Enhanced](https://u3d.as/4e9u) 1.1.0 or newer** and the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7) 1.4.8 or newer** — separate assets that are **not included** in this package. Import them first, then the add-on. The Setup Wizard checks everything the add-on needs and fixes most of it with one click.

Discussion on the [Unity forum](https://discussions.unity.com/t/comming-soon-inventory-system-enhanced/1738877) · documentation of the base: [Inventory System Enhanced](../InventorySystemEnhanced/README.md).

[![YouTube](https://img.shields.io/badge/Watch_Video-YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://www.youtube.com/@voochannel7151)

# About

___

![Start Image](images/CoverImage_1950x1300.png)

**About:**

Inventory System Enhanced — Crafting adds crafting stations to the base's inventory without touching the base. A station is an ordinary inventory with its own jobs and an output grid; its panel lists the station's recipes, shows what you have and what is missing, and starts a craft. The craft spends the inputs when it starts, runs on game time (or on the real clock, also while the game is closed) and puts the result into the output grid, where the player drags it out. Every step — start, finish, cancel, learn, unlock, upgrade, burn fuel, power, examine — is a validated operation with a clear refusal reason, which keeps the crafting consistent, savable and ready for multiplayer.

**Features:**

*Stations*

- A personal station per crafter or one station shared by everyone
- Levels that add parallel crafts and speed; reached by crafting or bought with items
- Station layouts with output, tools and fuel grids
- A sign over the station in the world: idle, crafting with the share done, ready, no fuel

*Recipes and crafts*

- Inputs by item or by class, tools that must be carried and come back, outputs with chances, byproducts, a minimum station level, craft counts
- Crafts run on game time or on the real clock, also while the game is closed
- Cancel loses the inputs or refunds them, per recipe
- A job of several crafts delivers each as its time is up
- Your own conditions (`ICraftingCondition`) and craft-time modifiers (`ICraftTimeModifier`) plug in through interfaces
- Grant a recipe from code — a quest reward

*Blueprints*

- Blueprints are items that teach locked recipes, kept per crafter
- A rarer blueprint crafts rarer items
- A recipe not learned does not tell what it takes: it shows `???` and the blueprint that unlocks it

*Salvage*

- Disassembly recipes and a *Disassemble* action in the context menu of a carried item
- A bench that burns fuel and has a power switch; fuel canisters and scrap come with the package

*Panel*

- Recipe list with have/need chips, tools marked in blue, anything missing in red
- Favourites, a "craftable only" filter, search and sort by the base's filter bar
- A recipe window drawn as a graph: inputs, tools and outputs around the station
- *Take all*, *Upgrade*, ready notices and a status line that says what the station does
- A "Used in crafts" block in the item window; a wrench on every item that is a tool of an open station's recipe

*Rules*

- 9 validated operations and 25 named refusal reasons
- The output grid takes nothing from outside: anything that would bring an item in is refused, rearranging and taking out are allowed
- If the output does not fit, the job stays *ready* and is tried again — nothing is created halfway

*Saving and architecture*

- Jobs, learned recipes, station levels, fuel, power and favourites are saved with the base's save
- A job whose station is not in the scene keeps its time and finishes when the station comes back
- Network-ready: finishing runs on the authority, the state replicates as a module state — works with the Network add-on without extra code
- The add-on edits no file of the base; full C# source in separate assemblies
- Texts in English and Russian (runtime, editor, manual)
- Works together with every other Inventory System Enhanced add-on

*Content*

- Sample stations: a workbench, a medstation and a salvage bench with fuel and a power switch, each with levels
- Sample recipes for the base's items: crafting, medicine, salvage; some locked behind blueprints
- Blueprints, a fuel canister and scrap with FBX models, prefabs and icons

![Start Image](images/Screenshot_1.png)

![Start Image](images/Screenshot_2.png)

![Start Image](images/Screenshot_3.png)

![Start Image](images/Screenshot_4.png)

![Start Image](images/Screenshot_5.png)

![Start Image](images/Screenshot_6.png)

![Start Image](images/Screenshot_7.png)

# Editor tools

___

The add-on adds its tools to the base's: **Tools › Inventory**. The windows are built on the [C.O.R.E.](https://u3d.as/3ua7) Editor Kit and share the base's language setting.

## New Recipe

![Start Image](images/Editor_NewRecipe.png)

A step-by-step wizard (**Tools › Inventory › New Recipe**): id, station, craft time, whether a blueprint must teach it, then the items. A live json preview of the future entry is shown while you fill the steps. The result lands in the Config Editor as an unsaved edit.

## Config Editor

![Start Image](images/Editor_ConfigEditor.png)

The add-on's recipes and crafting stations are two more pages of the base's Config Editor, edited as forms with the same checks: item references offered as lists, a *Problems* page for everything broken, *Rename* that rewrites every reference, Diff and Revert before you save. Recipe checks run there too.

## Setup Wizard

![Start Image](images/Editor_SetupWizard.png)

The add-on adds its own check to the base's Setup Wizard — the version of the base it needs — next to the base's checks, with the same one-click fixes.

## Debugger

A *Crafting* page in the base's Debugger, for watching the add-on at work in Play Mode.

## Manual

The documentation inside the editor, in the base's Manual under the group *Crafting*: overview, what it adds, setup, configs, rules, ids and codes, saving, the extension points used, base gaps, and the automated tests. The same chapters ship as Markdown files.

# Demo

___

The package includes a playable [demo scene] (https://drive.google.com/file/d/1MxW9LCDTlTotFHjAL4UggbZ7ty26GL-L/view?usp=sharing) built like the base's demo: a hall of bays walked in order, each with a wall panel that says what to try. The supplies crate holds the inputs and tools of every recipe; then a personal workbench, a medstation, a workbench shared by everyone, and a salvage bench across from it that takes items apart and burns fuel canisters from the crate. Every station carries a sign. The whole demo lives in one folder and can be deleted without breaking the add-on.

Walk to a station and hold `E` to open its panel; `Tab` opens the inventory.

In the demo the game restores the last save, so turn off `InventoryBoot.ContinueFromSave` once to see the starting kit.

# Works with other add-ons

___

The add-on works together with every other Inventory System Enhanced add-on. With [Network](../InventorySystemEnhancedNetwork/README.md), crafting works over the network with no extra code: a personal station replicates like any persistent inventory, and the jobs and learned recipes reach the clients as a module state.
- [Inventory System Enhanced](../InventorySystemEnhanced/README.md) — the base, on the [Asset Store](https://u3d.as/4e9u)
- [Inventory System Enhanced — Network](../InventorySystemEnhancedNetwork/README.md) on the [Asset Store](https://u3d.as/4gc2)
- [Inventory System Enhanced — Trading](../InventorySystemEnhancedTrading/README.md) on the [Asset Store](https://u3d.as/4gbS)
- [Inventory System Enhanced — Modding](../InventorySystemEnhancedModding/README.md)

# Compatibility

___

![Unity](https://img.shields.io/badge/Tested-Unity6-000.svg)
Compatible with the following versions of **Unity**:
- **Unity 6000.0** or higher (tested on **6000.3**)

Supported render-pipelines (as the base):
- ![Unity](https://img.shields.io/badge/BuildIn-000.svg)
- ![Unity](https://img.shields.io/badge/URP-000.svg) *(see the [URP fix](../InventorySystemEnhanced/README.md#urp-fix) of the base — the add-on's two Standard materials are converted by the same Setup Wizard step)*

Not Supported render-pipelines:
- ![Unity](https://img.shields.io/badge/HDRP-000.svg)

Requires:
- **[Inventory System Enhanced](https://u3d.as/4e9u) 1.1.0+** (not included)
- **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7) 1.4.8+** (not included)
- Scripting Backend **Mono**, Api Compatibility Level **.NET Standard 2.1** or newer, Managed Stripping **Disabled**

Unity packages: **uGUI** with **TextMesh Pro**; **Test Framework** for the tests.

Input: mouse and keyboard, as the base; no gamepad navigation or touch in the panel yet.

Limits: one craft job per recipe per station, no queue of different recipes yet.

# Platform

___

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0078D6?style=for-the-badge&logo=linux&logoColor=white) ![MacOS](https://img.shields.io/badge/MacOS-0078D6?style=for-the-badge&logo=apple&logoColor=white)

PC only. The Mono backend and disabled stripping, as C.O.R.E. requires, rule out iOS, WebGL and consoles.

# Before Run

___

1. Import the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7)** (1.4.8 or newer) and **[Inventory System Enhanced](https://u3d.as/4e9u)** (1.1.0 or newer) into a Unity 6 project.
2. Import **Inventory System Enhanced — Crafting**.
3. Open **Tools › Inventory › Setup Wizard** and let it fix what it finds.
4. Open `Crafting/Demo/CraftingDemo.unity` and press Play. Walk to a station and hold `E`.
5. Make your own recipe with **Tools › Inventory › New Recipe**.

## Your own scene

Follow the **Setup** chapter of the Manual (**Tools › Inventory › Manual**, group *Crafting*), after wiring the base scene. In short:

1. Add `CraftingInstaller` and `CraftingUiInstaller` to the Scene Context object and to the **end** of its Installers list, after the base installers — an installer missing from that list never runs.
2. Assign `PrefabsUI/CraftingPanel.prefab` to `CraftingUiInstaller.PanelPrefab`, and `PrefabsUI/CraftingItemInfoModules.asset` to its `InfoModules` for the "used in crafts" block of the item window.
3. Place a workbench: an object with a collider and a `CraftingStationInteractable` (layout `crafting_station_workbench`, station key `workbench_01`).
4. Each further station needs its own `StationKey`, a layout `crafting_station_<id>` with a grid named `output`, and recipes with `"Station": "<id>"`.
5. `CraftingInstaller.Settings.CrafterLayouts` names the inventories that craft; `RealTime` runs the crafts on the clock.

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
- Texts: the README, the manual and the bundled AI skill describe the add-on in genre words; they no longer name another game.
- Recipe window: type the number of crafts or press *Max*; a job of several crafts shows its progress as `2/3`.
- Fuel burns once per station, not once per running job; a fuel station that left the scene no longer crafts for free.
- Salvage recipes made from a `Salvage` block appear again, and a salvage is never made where taking a craft apart would pay out more than the craft cost.
- The station rule asks every operation what it moves, so no base operation can pull a tool a running craft holds. A tool is never the item an input spends; a missing item in an input, tool or upgrade cost refuses the craft instead of being skipped.
- Cancel refunds exactly what the job took, rounded down. At a shared station only whoever started a job can stop it (`crafting.NotYourJob`).
- Examining a kind from a recipe is timed on the authority: a client can no longer skip the wait (`crafting.ExamineNotDone`).
- Game code that throws no longer breaks crafting (output handlers, service events, progress listeners), and one bad value in the save no longer loses the whole crafting block.
- Config Editor, New Recipe wizard and the shipped tests cover more; the manual describes the operations and hooks added in 1.1.0.

**1.0.0**
First release
