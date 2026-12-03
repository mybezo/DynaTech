<div align="center">

# DynaTech

**A Slimefun addon full of machines, generators and tools that make life easier, and some that are just for fun.**

![Minecraft](https://img.shields.io/badge/Minecraft-26.1%2B-62B47A?style=flat-square)
![Java](https://img.shields.io/badge/Java-25-E76F00?style=flat-square)
![Slimefun](https://img.shields.io/badge/Slimefun-addon-3B8EEA?style=flat-square)
[![Build](https://github.com/mybezo/DynaTech/actions/workflows/maven.yml/badge.svg)](https://github.com/mybezo/DynaTech/actions/workflows/maven.yml)

[Download](#download) · [Features](#features) · [Configuration](#configuration) · [Building](#building-from-source) · [Credits](#credits)

</div>

---

> [!NOTE]
> Some of these items may be overpowered and some underpowered. Balance them to suit your server.

## Requirements

| Requirement | Version |
| --- | --- |
| Server | Paper (or a fork of it) for **Minecraft 26.1 or later**. Built against 26.3. |
| Java | **25** or later |
| [Slimefun (mybezo Slimefun edition)](https://github.com/mybezo/Slimefun4-Gugu) | A build that supports your Minecraft version. For 26.3, use the [latest build](https://github.com/mybezo/Slimefun4-Gugu/releases/tag/exp). |

**Optional integrations:** [ExoticGarden](https://github.com/SlimefunGuguProject/ExoticGarden), [InfinityExpansion](https://github.com/SlimefunGuguProject/InfinityExpansion) or [InfinityExpansion2](https://github.com/mybezo/InfinityExpansion2), [Gastronomicon](https://github.com/SchnTgaiSpock/Gastronomicon)

> [!IMPORTANT]
> This version only runs on Minecraft 26.x. Servers on 1.19 to 1.21 need an older build of DynaTech.

## Machine speed

The speed of the machines is set by the [mybezo Slimefun edition](https://github.com/mybezo/Slimefun4-Gugu), not by DynaTech: edit `plugins/Slimefun/machine-speed.yml` or use
`/sf tick speed <machine id> <multiplier>` (`1` = default, `2` = twice as fast). It applies to the Growth Chambers
(all tiers), the Mineralized Apiary, the Material Hive, the Seed Plucker and the Bandaid Manager, and the compressed
chambers use the speed of their original chamber. The energy per tick follows the speed, so the energy per product stays
the same, and no item is changed. On a Slimefun without this feature the machines run at their normal speed.

## Download

- **Releases:** download `DynaTech.jar` from [GitHub Releases](https://github.com/mybezo/DynaTech/releases).
- **Development builds:** open the latest successful run under [Actions](https://github.com/mybezo/DynaTech/actions/workflows/maven.yml) and download the `DynaTech` artifact.

### Installation

1. Install Slimefun.
2. Put `DynaTech.jar` in your server's `plugins/` folder.
3. Restart the server. The items appear in the Slimefun Guide under **DynaTech**.

## Features

### ⚙️ Machines

| Machine | Description |
| --- | --- |
| **Auto Kitchen** | Crafts any Kitchen recipe automatically. Only available when ExoticGarden is installed. |
| **Growth Chambers** | Grow plants automatically. Variants exist for the Overworld, Ocean, Nether and End, each with an MK2 version. Supports ExoticGarden saplings, plants and bushes. |
| **Weather Controller** | Changes the weather when you give it a key item: Sunflower for clear, Lilac for rain, Creeper Head for thunder. |
| **Potion Sprinkler** | Applies potion effects to players within 10 blocks. |
| **Barbed Wire** | Pushes mobs away within 9 blocks. Useful for mob farms. |
| **Material Hive** | Generates materials endlessly using power. Put a stack of 64 of a supported material in it and it produces one more every **30 seconds**. The stack is never consumed. |
| **Mineralized Apiaries** | One apiary per material. Each produces its material every **30 seconds** using power alone. See [Mineralized Apiaries](#-mineralized-apiaries). |
| **Wireless Charger** | Charges rechargeable items in the inventories of players within 16 blocks. |
| **Seed Plucker** | Extracts seeds from plant-based items. Supports ExoticGarden fruits but not essences. |
| **Item Band Manager** | Applies Item Bands to items and removes them. |
| **Orechid** | Turns nearby Stone and Netherrack into Overworld and Nether ores. |
| **Wireless Energy Bank / Point** | Stores energy in the Bank and sends it wirelessly to a linked Point. |
| **Wireless Item Input / Output** | One-way wireless item transfer. |
| **Tesseract** | Two-way wireless transfer of both items and energy. |
| **External Heater** | Heats furnace-like blocks from outside. |

### 📦 Compressed Machines

Combine several machines into one. Every machine has an **(8)**, **(16)**, **(32)** and **(64)** version, made in Slimefun's **Compressor**:

| Multiplier | Recipe |
| --- | --- |
| x8 | 8 of the original machine |
| x16 | 2 of the x8 version |
| x32 | 2 of the x16 version |
| x64 | 2 of the x32 version |

Compressed versions exist for all **Growth Chambers** (MK1 and MK2) and all **Mineralized Apiaries**. Open them from the **Compressed Items** button (slot 40) of the DynaTech menu. The guide only lists the highest multiplier, but the lower ones can still be crafted. Their guide pages show the multiplier.

- **Compressed Growth Chambers** use the larger MK2 menu. One operation processes as many inputs as are available, up to the multiplier (x64 with 16 seeds runs 16 times), at the speed of the original chamber. Inputs can come from several slots, and energy is only used for the amount being processed.
- **Compressed Apiaries** keep the normal apiary menu. They produce up to the multiplier every 30 seconds, as much as fits into the output. The rest is not produced, so nothing is lost.
- Compressed Growth Chambers have a **virtual output** of 4,096 items. Results that do not fit into the output slots wait there and refill the slots every tick, so Cargo and Networks can take everything from the output slots. An operation only starts when its whole result fits, so nothing is lost. The stored amount is shown in the menu and kept after a restart. Breaking the machine drops it.
- Outputs are always split into normal stacks of at most 64.

All of this is configured in `plugins/DynaTech/compressed.yml` (enable everything, each multiplier, or each machine). Disabling a multiplier also disables the ones above it. Changes apply after a restart.

### ⚡ Generators

| Generator | Description |
| --- | --- |
| **Hydro Generator** | Generates power from water. Waterlog the generator to use it. |
| **Dragon Egg Generator** | Generates power from the warmth of a dragon egg placed on top. |
| **Chipping Generator** | Consumes durability from damaged or durable items for power. |
| **Culinary Generator** | Burns food for power. Supports all ExoticGarden foods. |
| **Stardust Reactor** | Produces a large amount of power from Star Dust. |

### 🛠️ Tools

| Tool | Description |
| --- | --- |
| **Picnic Basket** | An upgraded Cooler. Automatically feeds you vanilla or ExoticGarden food. Its blacklist is configurable in Slimefun's `Items.yml`. A Soulbound version is also available. |
| **Electrical Stimulator** | Uses power to keep you fed. |
| **Inventory Filter** | Deletes items you pick up if they match an item in the filter. |
| **Dimensional Home** | Teleports you to a small personal home in another dimension. Using it there sends you back to your bed spawn. |
| **Tesseract Binder** | Links Tesseracts together. |
| **Portable Liquid Tank** | Holds up to 16 buckets of a liquid and can place it again. |

### 🐝 Mineralized Apiaries

Every material the Material Hive accepts also gets its own Mineralized Apiary, found in the **DynaTech Apiaries** category.

| Type | Materials |
| --- | --- |
| Vanilla | Iron, Gold, Netherite, Diamond, Emerald, Lapis Lazuli, Quartz, Redstone, Coal, Amethyst Shard |
| Slimefun metals | Copper, Tin, Silver, Aluminum, Lead, Zinc, Magnesium, Nickel, Cobalt, Gold 24K |
| Slimefun alloys | Steel, Duralumin, Billon, Brass, Bronze, Aluminum Brass, Aluminum Bronze, Corinthian Bronze, Solder, Damascus Steel, Hardened Metal, Reinforced Alloy, Ferrosilicon, Gilded Iron, Redstone Alloy |
| Slimefun gems | Synthetic Diamond, Synthetic Emerald, Synthetic Sapphire, Carbonado |
| Slimefun components | Sulfate, Plastic Sheet, Electromagnet, Electric Motor, Heating Coil |

> [!TIP]
> The list is stored in Slimefun's `plugins/Slimefun/Items.yml` under the Material Hive (`vanilla-items-accepted` and `slimefun-items-accepted`). A server that ran an older DynaTech keeps its old list, so add new materials there by hand and restart the server.

### 💍 Item Bands

| Item Band | Effect when worn or held in the main hand |
| --- | --- |
| **Healthy Item Band** | Health Boost II (+4 hearts) |
| **Hasty Item Band** | Haste II |

### 🔌 Integrations

| Addon | What you get |
| --- | --- |
| **InfinityExpansion** | **Vex Mob Data Card** for Ghostly Essence and Vex Gems, and **Phantom Mob Data Card** for Phantom Membrane. |
| **InfinityExpansion2** | **Vex Mob Data Card** for Ghostly Essence and Vex Gems. InfinityExpansion2 already has its own Phantom card. |
| **ExoticGarden** | Auto Kitchen, plus ExoticGarden support in the Growth Chambers, Seed Plucker, Culinary Generator and Picnic Basket. |

## Configuration

`plugins/DynaTech/config.yml`:

```yaml
options:
    # Set to true to disable the Dimensional Home world
    disable-dimensionalhome-world: false
```

Per-item settings, such as the Picnic Basket blacklist or the materials the Material Hive accepts, live in Slimefun's `plugins/Slimefun/Items.yml`.

## Building from source

You need **JDK 25** and **Maven**.

```bash
git clone https://github.com/mybezo/DynaTech.git
cd DynaTech
mvn clean package
```

The plugin is written to `target/DynaTech.jar`.

## Credits

Originally created by [ProfElements](https://github.com/ProfElements/DynaTech). This fork is based on the [SlimefunGuguProject](https://github.com/SlimefunGuguProject/DynaTech) edition.

- [NCBPFluffyBear](https://github.com/ncbpfluffybear): the autocrafter code that helped a lot with the Auto Kitchen.
- [Mooy1](https://github.com/mooy1): the hydro generator code that showed how to handle waterlogging properly.
- [Seggan](https://github.com/seggan): showed how to build a good container class instead of using Slimefun's default.
- [WalshyDev](https://github.com/WalshyDev): answered many questions in the programming help channel.
- [Slimefun Discord](https://slimefun.dev/discord): put up with all the questions in the programming help channel.
- [Slimefun](https://github.com/slimefun/slimefun4): an intuitive platform for building addons.

## License

DynaTech is released under the [MIT License](LICENSE).
