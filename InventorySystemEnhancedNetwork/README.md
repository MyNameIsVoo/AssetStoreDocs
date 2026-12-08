# Support

___

[![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/erochinsam) [![Patreon](https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white)](https://patreon.com/ErochinSam) [![Boostry](https://img.shields.io/badge/Boosty-F16061?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/erochinsam/donate)
![GitHub Follow](https://img.shields.io/github/followers/MyNameIsVoo?label=MyNameIsVoo&style=social)

> Don't forget to leave feedback! It helps me a lot in development!

![Start Image](images/CardImage_420x280.png)

# Inventory System Enhanced — Network

___

![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white) ![Unity](https://img.shields.io/badge/unity-%23000000.svg?style=for-the-badge&logo=unity&logoColor=white) ![Version](https://img.shields.io/badge/version-1.1.0-blue.svg?style=for-the-badge)

![Start Image](images/Screenshot_0.png)

Multiplayer for any game built on [Inventory System Enhanced](https://u3d.as/4e9u): co-op survival, RPG, looter or shooter. The server runs every move; clients send their operations, see the result at once through prediction and are corrected by the server's state. Players own their inventories, shared crates and bodies are looted from both sides, world items travel with their position. The core does not depend on a network library, and the add-on edits no file of the base.

Find the asset on Unity [Asset Store](https://u3d.as/4gc2).

> Requires **[Inventory System Enhanced](https://u3d.as/4e9u) 1.1.0 or newer** and the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7) 1.4.8 or newer** — separate assets that are **not included** in this package. Import them first, then the add-on. The demo and the Netcode adapter need **Netcode for GameObjects** (a free Unity package).

Discussion on the [Unity forum](https://discussions.unity.com/t/comming-soon-inventory-system-enhanced/1738877) · documentation of the base: [Inventory System Enhanced](../InventorySystemEnhanced/README.md).

[![YouTube](https://img.shields.io/badge/Watch_Video-YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://www.youtube.com/@voochannel7151)

# About

___

![Start Image](images/CoverImage_1950x1300.png)

**About:**

Inventory System Enhanced — Network turns the base's inventory into a multiplayer one without touching the base. The add-on replaces three DI bindings (the operation executor, the item id provider and the authority) and nothing else changes for the UI, the world, the player or the other add-ons. Every operation of the base and of the other add-ons — move, rotate, equip, split, merge, use, drop, pick up, buy, craft — travels over the network as it is: a client sends it as a request, the server validates it, runs it through the base executor and answers with a result. A client never changes the truth by itself.

**Features:**

*Authority and prediction*

- The server checks and runs every operation; a host plays as server and client; offline play is unchanged
- Client prediction: your own moves show at once and are confirmed or rolled back by the server's state, the requests still waiting are replayed on top
- Late refusals reach the UI through an event, with the refusal reason
- 13 named refusal reasons (`network.NotYours`, `network.OutOfReach`, `network.RateLimited`, `network.TooEarly`…)

*Access*

- Claims per connection: who controls which inventory; the host's own claim included
- Shared inventories (crates, bodies) with their own filters, groups, view or act levels
- "Also open" badges: see who else has the container open; exclusive containers — one player at a time
- Reach checks: a request from afar is refused
- Server-only operations that a client can never send

*Replication*

- One `state` message per client per frame, however many operations ran
- Delta patches: a changed inventory goes as the item records that changed, not whole; Deflate compression above a size
- Interest management by distance: a client gets only the inventories it controls, has open or stands near, and the world items near its characters; your own rules plug in through `IInventoryInterest` and `IWorldInterest`
- World items replicated with their position: drop and pick up
- Module states of other add-ons (crafting stations, traders) replicated in the same message

*Safety*

- Strict wire reading, request size cap, token-bucket rate limit, sequence check
- Use-time check: the server rejects a use that finishes before it could
- Hash checks: clients send hashes of what they hold every few seconds; the server answers any difference with the whole state, so a silent desync heals itself
- A violation event for your own kick or ban logic

*Sessions*

- A welcome handshake with a protocol and settings check; late join gets the whole state
- Reconnect within a grace period keeps a player's claims and inventories
- Player profiles per account for a dedicated server, with a pluggable store (`IPlayerProfileStore`; a JSON file per account by default)

*Transports*

- Netcode for GameObjects adapter with a two-player demo
- Fish-Net 4 and Mirror adapters, each with a sample scene
- A loopback transport (no network, with latency, jitter and fake clients) for tests
- Your own transport through one interface, `IInventoryTransport`

*Editor and code*

- Network, Server log and Network traffic pages in the Debugger, Setup Wizard checks, installer inspector, samples in the Welcome window
- Automated tests and a test bed for your own
- Full C# source in separate assemblies: runtime, three adapters, editor, demo — the compiler keeps the runtime free of any network library
- Texts in English and Russian (editor, manual, demo)
- Works together with every other Inventory System Enhanced add-on

![Start Image](images/Screenshot_1.png)

![Start Image](images/Screenshot_2.png)

![Start Image](images/Screenshot_3.png)

![Start Image](images/Screenshot_4.png)

![Start Image](images/Screenshot_5.png)

# How it works

___

1. A client does something — drags an item, uses a medkit, opens a crate. The base builds an operation as always.
2. The client applies it to its own copy at once (*prediction*) and sends it to the server as a request with a sequence number.
3. The server checks who may act (claims, groups, reach, rate, use time), runs the operation through the base executor and collects everything that changed during the frame.
4. At the end of the frame each client gets **one** `state` message: the inventories it follows as patches, its slice of the world, the module states, and the numbers of its requests the state confirms.
5. The client replaces the inventories involved with the server's version and applies the requests still waiting on top. A refused move simply snaps back.
6. Every few seconds the client sends hashes of what it holds; a difference is answered with the whole state.

Measured in the demo scene (Loopback, three clients, the demo's items, per client):

| What changes | Delta + compression (default) | Whole, compressed | Whole, not compressed |
|---|---|---|---|
| One item moved in a stash of 78 items | **389 B** | 3 286 B | 15 545 B |
| Ten items dropped into the world in one frame | **977 B** | 3 940 B | 16 935 B |
| Full state on connect (4 inventories and the world) | 4 635 B | 4 615 B | 21 309 B |

Bytes are the payload of the `state` message without the transport's headers. Your numbers depend on your items and your transport.

# Editor tools

___

The add-on adds its pages to the base's tools — **Tools › Inventory › Debugger**, the Setup Wizard, Welcome and Manual. They are built on the [C.O.R.E.](https://u3d.as/3ua7) Editor Kit and share the base's language setting.

## Network

![Start Image](images/Editor_Network.png)

In Play Mode, the role of this machine (host, client or dedicated server), the transport, the executor, every connection with the inventories it controls, and the settings in force.

## Server log

![Start Image](images/Editor_ServerLog.png)

Every request the server received, with the connection it came from and the result. Filter refusals, search by operation, code or connection, copy the log.

## Network traffic

![Start Image](images/Editor_Traffic.png)

Messages by type, sent and received, in count and bytes; how many states went whole and how many as patches; the result of the hash checks and the misses of the prediction. Reset it to measure one action.

## Setup Wizard

The add-on adds its own checks to the base's Setup Wizard: the version of the base, Netcode for GameObjects, and the transport adapters — it tells when a library is in the project but its adapter is not compiled.

## Welcome

The Welcome window lists the samples: the Netcode demo, and the Fish-Net and Mirror demos that install from there.

## Manual

The documentation inside the editor, in the base's Manual under the group *Network*: overview, architecture, message flow, change detection, reconciliation, module state, item ids, authority rules, what is replicated, setup, the demos, testing with the loopback transport, base gaps, settings, and the scripting API. The same chapters ship as Markdown files.

# Demo

___

The package includes a [demo scene for two players in one editor] (https://drive.google.com/file/d/1Amtoe0v7mTTG11JjteR8-kkrT-u2vi_L/view?usp=sharing) on Netcode for GameObjects and Unity's **Multiplayer Play Mode**: the main editor hosts, Player 2 joins by itself. Each player has a character and a stash of its own; a loot crate and the world are shared. The hall has a shared crate, a body to loot and items on the ground for both players to fight over, with signs that explain what to try.

Things to try — walk with `WASD` in each window (click into it first), `Tab` opens the inventory, hold `E` to open a crate:

- **Also open.** Open the crate with both players: each sees "Also open" with the other's name.
- **Loot together.** Take an item from the crate on one side and watch it vanish on the other.
- **Yours is yours.** A request that touches the other player's inventory is refused with `network.NotYours` — watch the console and the Server log.
- **Interest.** Walk one player out of range: the crate stops following. Walk back and it arrives whole again.
- **Reconnect.** Press Disconnect in Player 2's window, then Client: Player 2 comes back with the very items it had.

Fish-Net and Mirror demos are packed as samples (`Samples/FishNetDemo.unitypackage`, `Samples/MirrorDemo.unitypackage`) and install from **Welcome › Samples** — they need Fish-Net 4 or Mirror in the project.

# Works with other add-ons

___

The add-on works together with every other Inventory System Enhanced add-on. Operations of [Crafting](../InventorySystemEnhancedCrafting/README.md) and [Trading](../InventorySystemEnhancedTrading/README.md) travel over the network without any code, and their state is replicated through module states.

- [Inventory System Enhanced](../InventorySystemEnhanced/README.md) — the base, on the [Asset Store](https://u3d.as/4e9u)
- [Inventory System Enhanced — Crafting](../InventorySystemEnhancedCrafting/README.md) on the [Asset Store](https://u3d.as/4g2n)
- [Inventory System Enhanced — Trading](../InventorySystemEnhancedTrading/README.md) on the [Asset Store](https://u3d.as/4gbS)
- [Inventory System Enhanced — Modding](../InventorySystemEnhancedModding/README.md)

# Compatibility

___

![Unity](https://img.shields.io/badge/Tested-Unity6-000.svg)
Compatible with the following versions of **Unity**:
- **Unity 6000.0** or higher (tested on **6000.3**, Netcode for GameObjects 2.13.3)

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
- **Netcode for GameObjects** — for the Netcode adapter and the demo
- **Multiplayer Play Mode** — for the demo in one editor
- **Test Framework** — for the tests
- **Fish-Net 4** or **Mirror** (free, separate) — only for their adapters; the adapters compile only where the library is present

Transports:

| Transport | Adapter | Needs |
|---|---|---|
| Netcode for GameObjects | `NgoInventoryTransport` | `com.unity.netcode.gameobjects`, demo scene included |
| Fish-Net | `FishNetInventoryTransport` | Fish-Net 4.0+, demo as a sample |
| Mirror | `MirrorInventoryTransport` | Mirror, demo as a sample |
| Loopback | `LoopbackTransport` | nothing — tests in one process, with latency, jitter and fake clients |
| Your own | `IInventoryTransport` | reliable ordered delivery of `byte[]` |

Input: mouse and keyboard, as the base. Your game spawns and moves the players; the add-on replicates their inventories.

# Platform

___

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0078D6?style=for-the-badge&logo=linux&logoColor=white) ![MacOS](https://img.shields.io/badge/MacOS-0078D6?style=for-the-badge&logo=apple&logoColor=white)

PC only. The Mono backend and disabled stripping, as C.O.R.E. requires, rule out iOS, WebGL and consoles.

# Before Run

___

1. Import the **[C.O.R.E. Game Developer's Toolkit](https://u3d.as/3ua7)** (1.4.8 or newer) and **[Inventory System Enhanced](https://u3d.as/4e9u)** (1.1.0 or newer) into a Unity 6 project.
2. Install **Netcode for GameObjects** and **Multiplayer Play Mode** from the Package Manager, then import **Inventory System Enhanced — Network**.
3. Open **Tools › Inventory › Setup Wizard** and let it fix what it finds.
4. Open `Network/Demo/InventoryNetworkDemo.unity`, open **Window › Multiplayer › Multiplayer Play Mode**, activate Player 2 and press Play.

## Your own scene

Follow the **Setup** chapter of the Manual (**Tools › Inventory › Manual**, group *Network*). In short:

1. Add `NetworkInventoryInstaller` to the Scene Context object and put it into the Installers list **after** `InventoryInstaller` — it rebinds what the base bound, so placed before it Zenject finds two executors and fails.
2. Pick the transport: add `NgoInventoryTransport` (or the Fish-Net or Mirror one) to a scene object and drag it into the installer's `Transport` field. Leave the field empty for the loopback transport.
3. Give every replicated owner the same `PersistentKey` on every machine, and claim each player's inventories for its connection on the server.
4. On each machine tell the screen which character is its own: `LocalInventoryOwners.Set(characterOwnerId, stashOwnerId)`.
5. Register an `IItemEffectReceiver` for every character on the server, so that consuming works.

A client turns its inventory save off by itself once the server welcomes it; the server and the host keep saving. For a dedicated server, `PlayerProfiles` keeps each player's inventories by account.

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
- Requires Inventory System Enhanced 1.1.0 and C.O.R.E. 1.4.8 or newer. Protocol 14: every machine of a session must run this version.
- `Third-Party Notices.txt` in the package root lists the networking libraries the adapters work with (Netcode for GameObjects, Fish-Net, Mirror) and their licenses; none of them is bundled.
- Rate limit by cost: requests are charged tokens by what they make the server do; a connection that keeps sending what the server refuses is dropped unread. Violations now include out-of-order requests, server-only operations sent by a client and operations that throw on a client's data; `KickAfterViolations` defaults to 30.
- Kicks, freezes, rate tokens and player groups follow the session, so a reconnect no longer escapes them.
- Open inventories are capped per client (`network.TooManyViews`); a request that is too large is refused at once (`network.TooLarge`); a request the server does not settle is given up after `RequestTimeout` (`network.TimedOut`).
- The wire reader is bounded in depth and size; adapters (Netcode for GameObjects, Fish-Net, Mirror) drop oversized client messages and raise every event listener by listener.
- An operation that throws on the server no longer sends the full state to everyone, and a failing listener no longer turns a finished operation into an error.
- Player profiles stay bound to their session, `FileProfileStore` keeps a `.bak` of the replaced version, and an operation naming another player's owner is refused (`network.NotYours`).
- The client forgets every state of an earlier link on a new welcome, re-asks states it lost, and no longer applies a module state that throws as if it had applied.
- `ChangeDurability` of the base is server-only on the network.

**1.0.0**
First release
