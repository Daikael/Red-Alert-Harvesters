# C&C Harvesters (`Red-Alert-Harvester`)

Resource trucks and a dump refinery from Command & Conquer / Red Alert.

This pack is the **Factorio 2.1** line (pack **`2.1.20`**). It needs Factorio **2.1.20 or newer** (`factorio_version` **2.1**, `base >= 2.1.20`).

Factorio 2.0 is deprecated. **`2.1.18`** (`Red-Alert-Harvester_2.1.18`, `factorio_version` 2.0) is the last 2.0 build. It will not get further updates. Do not install 2.1.20 on a 2.0 client.

- **2.1.20+ (current stable and headless):** this pack, **`Red-Alert-Harvester_2.1.20`**.
- **2.0 only:** the frozen zip **`Red-Alert-Harvester_2.1.18`**.

## Development branch names

The Factorio mod `info.json` **name** is singular **`Red-Alert-Harvester`** (portal slug). The pack folder is **`Red-Alert-Harvester_<version>`**. This candidate is branch `release/2.1-mainline`, pack **`2.1.20`**. Older version branches stay where they are.

GitHub **Code → Download ZIP** produces a folder like **`Red-Alert-Harvesters-release-2.1-mainline`** (repo-prefixed). That is **not** a Factorio install folder. Install **`Red-Alert-Harvester_2.1.20.zip`**.

## Install naming (Factorio will refuse the wrong zip)

Factorio checks the **file or folder name** against `info.json`. The check is **case-sensitive**.

| What | Exact value |
| --- | --- |
| GitHub repo | `Red-Alert-Harvesters` |
| Git branch (this pack) | `release/2.1-mainline` |
| `info.json` `name` | `Red-Alert-Harvester` |
| `info.json` `version` | `2.1.20` |
| `info.json` `factorio_version` | `2.1` |
| `base` | `>= 2.1.20` |
| Folder in `mods/` | `Red-Alert-Harvester_2.1.20` |
| Zip in `mods/` | `Red-Alert-Harvester_2.1.20.zip` |
| GitHub archive folder | repo-prefixed — **not** an install path |

The rule is always `{info.json name}_{info.json version}`. Here that is **`Red-Alert-Harvester_2.1.20`**.

`info.json` must sit at the **zip root** or **one folder deep** with that same folder name:

```text
Red-Alert-Harvester_2.1.20.zip
  Red-Alert-Harvester_2.1.20/
    info.json
    control.lua
    ...
```

or the same files at the zip root. A zip named `Red-Alert-Harvesters.zip`, `Red-Alert-Harvesters_2.1.20.zip`, or a repo-prefixed archive will fail to load.

### Where to put it

- **Windows:** `%APPDATA%\Factorio\mods\`
- **Linux (native / most Steam Linux installs):** `~/.factorio/mods/`
- **Steam Deck (native):** `~/.factorio/mods/`
- **Steam Deck / Proton:**  
  `~/.steam/steam/steamapps/compatdata/427520/pfx/drive_c/users/steamuser/AppData/Roaming/Factorio/mods/`

### Package from this repo (Linux / Deck / macOS)

```bash
# from a clone of this branch
rm -rf /tmp/Red-Alert-Harvester_2.1.20 /tmp/Red-Alert-Harvester_2.1.20.zip
mkdir /tmp/Red-Alert-Harvester_2.1.20
rsync -a --exclude .git --exclude .vscode --exclude test_2_1_features.lua ./ /tmp/Red-Alert-Harvester_2.1.20/
cd /tmp && zip -r Red-Alert-Harvester_2.1.20.zip Red-Alert-Harvester_2.1.20
# copy Red-Alert-Harvester_2.1.20.zip into your Factorio mods folder
```

On Windows: copy the repo into a folder literally named `Red-Alert-Harvester_2.1.20`, then zip that folder. Leave out `.git`, `.vscode`, and `test_2_1_features.lua`.

## Smoke test (2.1 experimental)

1. Confirm the Mods list shows **C&C Harvesters** / `Red-Alert-Harvester` **2.1.20** with no load error **without** Factorio-Tiberium installed (2.1.12 failed assignID on `basic-solid-tiberium`; 2.1.15 failed AtlasBuilder on `transparent.png` at left_top=256x0; 2.1.17 failed on 2.1.20+ because `fuel_category` was removed). Use Factorio **2.1.20 or newer**. `factorio_version` must be **2.1**.
2. New Freeplay / sandbox. **Old World Harvesting** requires **solar energy**. Craft an Ore Truck (2×2 grid) and a Refinery. There is **no Hybrid-drive** item. The Tiberium harvester is unlocked by **Tiberium Harvesting** (requires electric engines) and crafts with electric engines.
3. Fuel the truck, drive onto iron/copper/coal/stone. The **slave miner** on the hitch should produce **~1.50 ore/s** with no modules (one item about every 40 ticks). Tiberium is **~3.00/s**. Unload when you sit next to the refinery.
4. SHIFT+E (or click the truck) opens the slave **mining-drill** (starts empty). That GUI is the energy bar: efficiency should lower draw, speed should raise it. Productivity modules should produce bonus ore (native drill prod, not a scripted coin-flip). Recipe solar+battery are **not** in the grid or bay. A charged portable battery should climb the hybrid bar while parked. An empty pool will not mine. Driving must **not** show a moving power pole, accumulator, chest, or floating ore-truck icon square.
5. Optional: Mods → Startup → **Automatic harvester testing**, place a fueled truck near ore and a refinery, then save/reload.

## Drive-and-harvest rate

No-module baseline is the slave miner’s `mining_speed` (same average as the old 8 / 16 items per 320 ticks). Modules change rate and draw **natively**.

| Vehicle | mining_speed | Interval at 60 UPS | Items per second | Drill draw |
| --- | --- | --- | --- | --- |
| Ore Truck | **1.5** | **~0.67 s** | **~1.50** | **180 kW** (120 kJ/item) |
| Tiberium | **3.0** | **~0.33 s** | **~3.00** | **360 kW** (120 kJ/item) |

One solid fuel (12 MJ) ≈ **100 items** at the no-module tax. Efficiency lowers the energy bar / hybrid drain; speed raises both rate and draw. Productivity adds bonus products on the drill’s prod bar. First sit still waits 40 / 20 ticks so place-on-ore is not free.

## Inventory-full warning

When a drive-harvest scoop cannot fit in the trunk, the truck shows **error-red** localized `Inventory full` floating text (`cncharvester.inventory-full`) for **150 ticks** (~2.5 seconds at 60 UPS). Auto-harvester blocked warnings (`no-empty-refinery`, `no-fuel-refinery`) use the same red/TTL. Informational green `Heading for refuel` is also localized. Colors and TTLs are unchanged.

## 2.1-only features

See `FACTORIO_2.1.md`: slave mining-drill (fixed 2 / 3 slots, native modules), hybrid-fed micro-grid, 120 kJ/item baseline tax, hybrid-charge pool (never nuclear). Truck recipes cost solar panel + battery and grant a slow built-in recharge (not removable). Hybrid converts player-installed grid/battery energy (parked pull is faster; moving stays below drive). The drill cannot run if the pool cannot pay that tick.

## Optional dependency

[Factorio and Conquer: Tiberian Dawn](https://mods.factorio.com/mod/Factorio-Tiberium) **2.1.x**. Do not mix that mod’s 2.0 line with this pack. Players still on Factorio 2.0 should stay on harvester pack **2.1.18** and Tiberium 2.0.x.
