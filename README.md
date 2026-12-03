# 09 · BedWars Item Shop & Upgrades REST API (ArchMC & Hypixel)

A static JSON REST API and interactive Loadout Cost Calculator built for **ArchMC** and **Hypixel** BedWars, designed to run on GitHub Pages with zero backend servers or build steps required.

## Supported Server Presets
- **Hypixel BedWars (1.8.9 Standard):** Full vanilla Hypixel shop prices, permanent tool tiers, Diamond team upgrades, and base traps.
- **ArchMC BedWars:** Compatible with standard 1.8.9 shop pricing (4 Iron Wool, 12 Iron Blast-Proof Glass, 24 Iron End Stone, 40 Iron Fireballs, 4 Gold TNT), with instant JSON support for ArchMC rush and butterfly defense metas.

## Live Features
- **Static JSON REST API (`/api/v1/`):** Publicly fetchable JSON endpoints for all 46 items and Diamond team upgrades.
- **Interactive Shop Explorer:** Filter by category (`Blocks`, `Melee`, `Armor`, `Tools`, `Ranged`, `Potions`, `Utility`, `Upgrades`) or search in real time.
- **Live Raw JSON Inspector:** Preview or open the exact API payload for any selected category directly in the browser.
- **Loadout Cost Calculator:** Build custom ArchMC or Hypixel rush/defense loadouts and calculate total **Iron**, **Gold**, **Diamonds**, and **Emeralds**.

## Repository Structure
```text
bedwars-shop-api/
├── README.md
├── index.html
├── css/
│   └── style.css
├── js/
│   └── shop.js
└── api/
    └── v1/
        ├── all.json
        ├── blocks.json
        ├── melee.json
        ├── armor.json
        ├── tools.json
        ├── ranged.json
        ├── potions.json
        ├── utility.json
        └── upgrades.json
```

## API Endpoints
Once hosted on GitHub Pages (`https://<your-username>.github.io/<repo-name>/`), fetch any endpoint directly over HTTPS:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/all.json` | Master catalog containing all 46 ArchMC & Hypixel items + Diamond upgrades |
| `GET` | `/api/v1/blocks.json` | Defense & bridging blocks (Wool, End Stone, Blast-Proof Glass, Obsidian, etc.) |
| `GET` | `/api/v1/melee.json` | Swords & Knockback Stick |
| `GET` | `/api/v1/armor.json` | Permanent armor tiers (Chainmail, Iron, Diamond) |
| `GET` | `/api/v1/tools.json` | Permanent Shears, Pickaxes & Axes |
| `GET` | `/api/v1/ranged.json` | Bows & Arrows |
| `GET` | `/api/v1/potions.json` | Speed II, Jump V & Invisibility potions |
| `GET` | `/api/v1/utility.json` | Fireballs, TNT, Ender Pearls, Water, Bridge Eggs, Magic Milk |
| `GET` | `/api/v1/upgrades.json` | Team Diamond Upgrades & Base Traps |

## ArchMC vs. Hypixel Quick Notes
- **Solos / Doubles vs. 3s / 4s:** Standard shop prices in `/api/v1/all.json` reflect Solos/Doubles pricing (e.g., 4 Diamonds for Sharpened Swords, 2 Diamonds for Reinforced Armor I). In 3v3v3v3 and 4v4v4v4 modes on both Hypixel and ArchMC, Diamond team upgrades cost double (8 Diamonds for Sharpness, 5 Diamonds for Protection I).
- **TNT & Fireball Physics:** Blast-proof glass (`12 Iron` for 4) blocks TNT and Fireball damage on both servers.

## Example Usage

### JavaScript (`fetch`)
```javascript
fetch("https://<your-username>.github.io/<repo-name>/api/v1/blocks.json")
  .then((res) => res.json())
  .then((data) => console.log(data.items));
```

### Python (`requests`)
```python
import requests

url = "https://<your-username>.github.io/<repo-name>/api/v1/all.json"
items = requests.get(url).json()["items"]
for item in items:
    print(f"{item['name']}: {item['cost']} {item['currency']}")
```

## Deployment (GitHub Pages)
1. Push all files to the `main` branch of a public GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose **`main`** and **`/ (root)`**, then click **Save**.


Note: This repository is not partnered or sponsered by anyone, just an information, ready-to-use data (with permisson) for any server BEDWARS API token
