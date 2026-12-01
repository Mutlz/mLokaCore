> 📌 **Note:** This GitHub page is used temporarily until the Modrinth mod page is approved. You can download the mod from [Releases](https://github.com/Mutlz/mLokaCore/releases).
>
> 📌 **Not:** Bu GitHub sayfası, Modrinth mod sayfası onaylanana kadar geçici olarak kullanılacaktır. Modu [Releases](https://github.com/Mutlz/mLokaCore/releases) kısmından indirebilirsin.

# mLokaCore

**A client-side companion mod for the [LokaMC](https://lokamc.com) server.** A live world map, an in-game grind guide, player and town cards, market prices and waypoints, all in one mod and all in-game.

> mLokaCore is a fan-made, unofficial mod. It is not affiliated with or endorsed by LokaMC.

---

## ✨ Features

### 🗺️ World Map — 
- Every continent (Kalros, Ascalon, Garama, Rivina, Balak) on a single zoomable map.
- Live territories, town claims and town icons, pulled from the official Loka API.
- Click a territory to see its owner, region and conquest points.
- **Find me** jumps to your position; **Full map** shows every continent at once.
- Right-click the map to place a waypoint, left-click for a temporary one.

### 📍 Waypoints
- Named, coloured waypoints for each continent, also shown in the world as beacons.
- Temporary waypoints remove themselves when you arrive.
- Nether, End and Aladra (spawn) waypoints only appear in their own world.
- Add a waypoint where you stand with a single key.

### 📖 Loka Guide —
- An in-game book of grind guides: resources, conquest materials, achievements, bosses, dungeons, events and town levelling.
- **Every coordinate is clickable.** Click it to drop a waypoint in the right world (Aladra ships, Nether spots, End cities, Garama, …).
- Embedded guide videos play right in the book with [WaterMedia](https://modrinth.com/mod/watermedia) installed, or open in your browser without it.
- Available in **English** and **Turkish**.

### 🧑 Player Card — `/find`
- `/find <player>` opens a clean card instead of a wall of chat: 3D skin, rank, town and alliance, pot rank, past names, possible alts and town history.
- Click an alt to open their card, or the town to open its town card.
- Optional key: look at a player and press it to `/find` them.
- In `/bans`, clicking a player head opens their card.

### 🏰 Town Card — `/t info`
- Banner, owner, members, online members, active members, strength, level, vulnerability window and home territory.
- Alliance details: strength, town count and vulnerability window.
- Click the owner to open their player card, or a territory to see it on the map.

### 💰 Market Stats — `/market`
- Collects market sales from the Loka API in the background.
- Median stack price, total volume and a 30-day price trend for each item.

### 🎣 Quality of Life
- **Fish bite alert:** a title flashes on screen the moment a fish bites.
- **Item frame info:** shows the name and lore of the item in the frame you look at.

---

## ⌨️ Keybinds

| Action | Default |
|---|---|
| Open world map | `M` |
| Open Loka guide | `G` |

You can change them in **Controls → mLokaCore** or in the mod's own settings screen.

## ⚙️ Settings
Every feature can be switched on or off in the built-in settings screen, through [Mod Menu](https://modrinth.com/mod/modmenu), or in OneConfig.

---

## 📦 Requirements

| | |
|---|---|
| Minecraft | **26.3** |
| Loader | **Fabric** |
| Java | **25** |
| Required | [Fabric API](https://modrinth.com/mod/fabric-api) |
| Optional | [WaterMedia](https://modrinth.com/mod/watermedia) (in-guide videos), [Mod Menu](https://modrinth.com/mod/modmenu) |

**Client-side only.** Nothing is needed on the server.

---

## 🐞 Bugs & Suggestions
Found a bug? Open an issue on **[GitHub](https://github.com/Mutlz/mLokaCore/issues)**. The repository only tracks bug reports; it has no source code.

## 🔒 Privacy
The mod only reads public data from the official Loka API (`api.lokamc.com`) and YouTube thumbnails for guide videos. It sends no data about you anywhere.
