# Support

___

[![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/erochinsam) [![Patreon](https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white)](https://patreon.com/ErochinSam) [![Boostry](https://img.shields.io/badge/Boosty-F16061?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/erochinsam/donate)
![GitHub Follow](https://img.shields.io/github/followers/MyNameIsVoo?label=MyNameIsVoo&style=social)

> Don't forget to leave feedback! It helps me a lot in development!

# Inventory System Enhanced — Modding

___

![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white) ![Unity](https://img.shields.io/badge/unity-%23000000.svg?style=for-the-badge&logo=unity&logoColor=white) ![Version](https://img.shields.io/badge/version-1.1.0-blue.svg?style=for-the-badge)

Weapon and gear modding for any game built on [Inventory System Enhanced](https://u3d.as/4e9u): RPG, survival, adventure, looter or shooter. A host — a rifle, a backpack, the body of a drone or a unit — has mounts; parts go onto the mounts, parts carry parts of their own, and the stats of the whole build are counted from every part. Presets save and share builds. Every change is a validated operation with a clear refusal reason, and the add-on edits no file of the base.

> Requires **[Inventory System Enhanced](https://u3d.as/4e9u) 1.1.0 or newer** and the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7) 1.4.8 or newer** — separate assets that are **not included** in this package. Import them first, then the add-on. The Setup Wizard checks everything the add-on needs and fixes most of it with one click.

Documentation of the base: [Inventory System Enhanced](../InventorySystemEnhanced/README.md).

# About

___

**About:**

Inventory System Enhanced — Modding turns the slots of the base's containers into mounts. A host is an item (a rifle whose slots are its mounts) or an inventory layout (the body of a unit whose equipment slots are its mounts). A part is any item a mount's slot filter takes — usually by item tag — and stays an ordinary item: a battery keeps its charge, a backpack part keeps its grid. Because parts sit in slots, the base saves, loads and replicates them: the add-on keeps no state of its own. Plain drag and drop obeys the same compatibility as the operations, since the rules live in the containers.

**Features:**

*Hosts and parts*

- Hosts are items with the `modding.Host` feature, or layouts listed in `modding_hosts.json` (units, drones, buildings)
- Mounts that are required, that need another mount first, that only change where the game allows, or that warn with a code of your own
- Parts on parts to any depth; start parts that come with a new host
- Parts name the hosts they fit and carry modifiers of the build's stats
- A new host, part, mount rule or formula is data — no code needed

*Operations*

- Attach (a part in an occupied mount swaps the old one out), Detach, Apply Build (bring a host to a build from loose items, all or nothing, with a list of what is missing) and Create Assembled (authority only)
- Mounting over time: a job that takes seconds, cancelled and finished cleanly
- Your own conditions (`IModdingCondition`) on every mount that changes, with refusal codes of your own
- Renamed item and layout ids are followed everywhere

*Stats of a build*

- The host's base plus every part: add, multiply, override, min, max; zones (*attention* / *danger*) and formulas of your game
- One count for a live host and for a build nobody assembled, so a part can be compared before it is mounted
- Completeness: required mounts left empty at any depth, with your warning codes

*Presets*

- Built-in presets in json and the player's own, kept in a store of the profile
- Save with overwrite, delete, a "modified?" mark, a check against today's configs (missing kinds are marked, not deleted)
- Share a preset as one line of text; random builds from a seed

*Interface*

- Marks on mounts (*Required*, *Needs X*), the build's stats and zones in the host's tooltip, a build block in container and inspect windows
- Context actions *Modify*, *Attach to*, *Detach*
- A modding window: the host on a 3D stage, markers over its mounts, the parts that fit, presets with thumbnails; the same window builds presets from a catalog
- Units in 3D: a unit wears its parts in the world and in the window

*Events and extension points*

- Attached, detached, build changed and stats changed events, raised listener by listener — a handler that throws never stops the others
- Part effects (`IModdingPartEffect`) that start with a part and end with it, also when its host is destroyed
- Feedback hooks (`IModdingFeedback`), save dialogs and part sources of your own

*Saving and architecture*

- Nothing of its own to save: the parts are items in slots
- Network-ready with the [Network](../InventorySystemEnhancedNetwork/README.md) add-on, no extra code
- The add-on edits no file of the base; full C# source in separate assemblies
- Texts in English and Russian (runtime, editor, manual)

*Content*

- A demo workshop: rifles, a carbine, an SMG, a sniper rifle with magazines, sights and a suppressor, a drone to build from primitives, and catalog terminals

# Editor tools

___

The add-on adds its tools to the base's: **Tools › Inventory**. The windows are built on the [C.O.R.E.](https://u3d.as/3ua7) Editor Kit and share the base's language setting.

## Config Editor

The add-on's hosts and presets are two more pages of the base's Config Editor, edited as forms with the same checks. Over a host (an item with `modding.Host`, or an entry of *Modding hosts*) a *Mounts* panel shows every slot as a mount. Mount rules that loop back to themselves, start parts that make their own kind again and presets built for another host are reported under *Problems*. Presets can be built there too.

## Setup Wizard

The add-on adds its own checks to the base's Setup Wizard: the version of the base it needs, and units of the open scenes whose layout is a modding host but that have no Persistent Key (their parts would not be saved or replicated).

## Manual

The documentation inside the editor, in the base's Manual under the group *Modding*: overview, hosts and parts, operations and rules, stats of a build, presets, interface, the demo scene and programmers' notes. The same chapters ship as Markdown files.

# Demo

___

The package includes a playable demo scene (`Demo/ModdingDemo.unity`) that runs on the base's demo wiring with a level of its own. The **workshop** crate holds rifles, their magazines, sights and a suppressor, and the drone's parts; *Modify* on a weapon opens its modding window. The **drone** on its stand is a unit whose slots are mounts — four rotors and a battery required, a camera that needs the battery, a cargo pod with a grid of its own — and its world model wears what is mounted. Two **constructor terminals** open the catalog: every part, nothing spent, and the build can be saved as a preset. The whole demo lives in one folder and can be deleted without breaking the add-on.

# Works with other add-ons

___

The add-on works together with every other Inventory System Enhanced add-on. With [Network](../InventorySystemEnhancedNetwork/README.md), modding works over the network with no extra code: parts replicate as items, and the server judges every attach. [Crafting](../InventorySystemEnhancedCrafting/README.md) and [Trading](../InventorySystemEnhancedTrading/README.md) report what they move, so a mount's rules guard against crafts and trades as against a drag.
- [Inventory System Enhanced](../InventorySystemEnhanced/README.md) — the base, on the [Asset Store](https://u3d.as/4e9u)
- [Inventory System Enhanced — Crafting](../InventorySystemEnhancedCrafting/README.md) on the [Asset Store](https://u3d.as/4g2n)
- [Inventory System Enhanced — Trading](../InventorySystemEnhancedTrading/README.md) on the [Asset Store](https://u3d.as/4gbS)
- [Inventory System Enhanced — Network](../InventorySystemEnhancedNetwork/README.md) on the [Asset Store](https://u3d.as/4gc2)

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

Unity packages: **uGUI** with **TextMesh Pro**; **Test Framework** for the tests.

Input: mouse and keyboard, as the base.

# Platform

___

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0078D6?style=for-the-badge&logo=linux&logoColor=white) ![MacOS](https://img.shields.io/badge/MacOS-0078D6?style=for-the-badge&logo=apple&logoColor=white)

PC only. The Mono backend and disabled stripping, as C.O.R.E. requires, rule out iOS, WebGL and consoles.

# Before Run

___

1. Import the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7)** (1.4.8 or newer) and **[Inventory System Enhanced](https://u3d.as/4e9u)** (1.1.0 or newer) into a Unity 6 project.
2. Import **Inventory System Enhanced — Modding**.
3. Open **Tools › Inventory › Setup Wizard** and let it fix what it finds.
4. Open `Modding/Demo/ModdingDemo.unity` and press Play. Open the workshop crate, pick a weapon and press *Modify*.

## Your own scene

Follow the **Overview** chapter of the Manual (**Tools › Inventory › Manual**, group *Modding*), after wiring the base scene. In short:

1. Add `ModdingInstaller` to the Scene Context object and to the **end** of its Installers list, after the base installers — an installer missing from that list never runs. With the inventory screen add `ModdingUiInstaller` too, with `PrefabsUI/MountMark.prefab`, `PrefabsUI/ModdingItemInfoModules.asset` and `PrefabsUI/ModdingWindow.prefab`. Run C.O.R.E.'s code generation once for the package's texts.
2. Give a host item `Container` slots filtered by item tags and a `modding.Host` feature, for example `{ "type": "modding.Host", "HostTags": [ "rifle" ], "Mounts": [ { "Slot": "barrel", "Required": true } ] }`.
3. Tag the parts (`"Tags": [ "barrel" ]`); add `modding.Part` for host limits and stat modifiers.
4. Mount with `AttachPartOperation`, take off with `DetachPartOperation`, read stats with `ModdingService.GetStats(host)`.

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
- The mount rule asks every operation what it moves and creates instead of knowing operation types: a use that spends a mounted part, a merge that pours it away, or a grant or pickup into an empty mount now goes through the game's conditions, `Requires` and `Blocks` like a drag. Spending some units of a mounted stack is no longer refused as taking the part off.
- Wear: a mounted part worn out to nothing is no longer refused as a detach — worn out, it is gone.
- Conditions: `ModdingRequest.PartKind` names the kind of the part, also for a part granted straight into a mount. A condition that throws is logged and the change is refused with `modding.ConditionFailed`.
- Config checks: a mount whose `Requires` lead back to itself, start parts that make their own kind again and a preset built for another host are reported at load and under *Problems* in the Config Editor.
- Renamed item and layout ids are followed by part hosts, `modding_hosts.json` entries and start presets.
- Events: a listener or part effect that throws no longer stops the others; a host destroyed with its parts raises no events for items that no longer exist, and part effects still end with their host.
- Presets: the player's preset file is written safely (`.bak` kept, a broken file set aside as `.broken`, never overwritten); names lose rich-text tags and are cut to 48 characters; presets follow renamed hosts.
- Modding window: a window that cannot open no longer stays registered, a host's window is found by its id (no second window after a load), and the 3D picture of a host is redrawn after every operation.
- Setup Wizard: a new optional check finds units that are modding hosts but have no Persistent Key.
- Builds: putting a part into a mount of a part that stands for its start parts keeps its other start parts, so a compared candidate shows correct stats.

**1.0.0**
First release
