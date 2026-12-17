<div align="center">

# ⚔️ CrypTale

**Procedural dungeons for Hytale servers**

![Version](https://img.shields.io/github/v/release/OzL-Prod/CrypTale-releases?color=gold)
![Hytale](https://img.shields.io/badge/Hytale%20server-0.8.0%2B-blue)
![Java](https://img.shields.io/badge/Java-25-orange)
![License](https://img.shields.io/badge/license-MIT--0-green)

*Place a machine. Pick your fate. Walk through the portal.*

</div>

---

## 🏰 What is CrypTale?

Players place a **Dungeon Machine**, choose a **tier**, a **size**, a number of **floors** and a **difficulty**, then step
through its portal into **their own dungeon**, generated on the fly in a private instance.

> 🚪 Rooms to clear → 💀 a boss → 💰 a gold loot room behind it.

Every dungeon is different. **Same seed + same settings = same dungeon**, block for block, and same loot.

---

## ✨ Features

### 🗺️ Dungeons
- Procedural layouts: rooms, corridors and stairs, **1 to 5 floors** going down like a crypt
- Rooms **lock behind you** and open when their last monster dies; an abandoned fight resets
- **Boss** on the last floor, then a **gold loot room** with three chests
- Indestructible dungeon blocks (except in Creative)
- Relaunch cooldown per player

### 🎚️ Difficulty

| Mode | Lives | Loot |
|------|-------|------|
| 🛡️ **Normal** | 3 by default, respawn in the start room | Standard odds |
| ☠️ **Hardcore** | None: one death and you're out | Every chance ×2 |

### 🏛️ Tiers

| Tier | Look |
|------|------|
| Beginner | 🪨 Stone crypt |
| Easy | 🏜️ Sandstone temple |
| Intermediate | 🌊 Shale depths |
| Hard | 🌋 Volcanic forge |
| Elite | 🌑 Slate sanctum |

- ➕ **Add, remove, rename** tiers (1 to 20). Tiers past the 5th start from the Elite defaults
- 🧱 **12 blocks per tier** (walls, floors, columns, stairs, lanterns, braziers, torches...), set by **drag and drop**
  from the Creative inventory
- 👹 Own **boss**, **monsters** and **loot pools** for each tier

### 💎 Loot

| Chest | Drops |
|-------|-------|
| 📦 Common | Always |
| 🎁 Rare | By chance |
| 👑 Epic | By chance, one legendary item |

- Chances follow the **tier count**: set the first and the last tier, the others fall in between
- **Bigger dungeons, better odds**. A floor chance (0.1 %) keeps even a 1×1 dungeon worth a try
- 🔥 The hardest tier, max size, Hardcore: **an epic every time**
- 🎒 **Ready-made pools** for the first 5 tiers, vanilla items from copper and rusty gear up to adamantite and mithril
- Pools changed **in game**, by drag and drop

### 📈 Endless Leveling (optional)

With [Endless Leveling](https://www.curseforge.com/hytale/mods/endless-leveling) installed, **monsters scale with you**.

- The level cap (**250**) is split into **one band per tier**: with 5 tiers, 1-50, 50-100, 100-150, 150-200, 200-250
- Each time a room locks, your level is read and held within the tier's band
- Monsters: **+1 per tier** (max +5), never above the band. Boss: **+10**, may go past it
- ☠️ Hardcore doubles both bonuses: monsters +2 to +10, boss **+20**
- A level 1 in the last tier meets level 200+ monsters: pick your tier wisely
- Everything is tunable in `/cryptale config` → **Monsters** → **All tiers**

```
Monster levels, 5 tiers (cap 250): monsters/boss

NORMAL           Lv 1     Lv 30    Lv 250
T1  1-50         2/11     31/40    50/60
T2  50-100       52/60    52/60    100/110
T5  200-250      205/210  205/210  250/260

HARDCORE         Lv 1     Lv 30    Lv 250
T1  1-50         3/21     32/50    50/70
T2  50-100       54/70    54/70    100/120
T5  200-250      210/220  210/220  250/270
```

Without Endless Leveling, monsters keep the level the server gives them.

### 🛠️ Admin

| Command | What it does |
|---------|--------------|
| `/cryptale config` | In-game admin panel: Machine, Gameplay, Performance, Tiers, Monsters, Loot, with live odds |
| `/cryptale resetcooldown <player>` | Ends a player's relaunch cooldown (console too) |

🔒 Operators only (or players given the permission node). Everything is saved to `CrypTale.json`.

---

## 📥 Install

1. ⬇️ Download the latest **`CrypTale-x.y.z.jar`** from [Releases](../../releases/latest)
2. 📂 Drop it into your plugin folder and restart
3. 🔨 Craft the **Dungeon Machine** at a Workbench (10 stone + 4 logs), or `/give CrypTale_Dungeon_Machine`
4. 🎮 Place it, press **F**, pick your dungeon
5. 💰 Optional: tune the loot pools in `/cryptale config` → **Loot** (filled by default)

> **Optional**:
1. [Endless Leveling](https://www.curseforge.com/hytale/mods/endless-leveling) for monster levels.
2. [MajorDungeon].(https://www.curseforge.com/hytale/mods/major-dungeons) for some more monsters.
---

## 📝 Changelog

### 1.1.0
- 🆕 Hytale 0.8 support: Dungeon Machine, room doors and vault door on the new block interactions
- 🔔 Server owners can be told when an update is out on CurseForge
- ⚠️ Hytale 0.7 is no longer supported: stay on 1.0.1 if your server still runs 0.7

### 1.0.1
- 📈 Endless Leveling support (optional): monster levels per tier band, boss above, Hardcore ×2
- 🎒 Default loot pools for the first 5 tiers
- 🔨 The Dungeon Machine can be crafted (Workbench, tier 1)
- 🖼️ Mod icon

### 1.0.0
- First release

---

## 🐛 Feedback

Found a bug or have an idea? Open an [issue](../../issues).

---

## 🤝 Credits

Made by **[OzL Prod](https://ozlprod.click)**.

Built with the help of **Claude** (Anthropic), my AI pair programmer for the design, the code and the reviews. 🤖

---

<div align="center">

📜 **MIT-0**: use it, change it, ship it. No attribution required.

</div>
