# Payday-2-bag-mod
📦 Requirements
PAYDAY 2 (Steam)
SuperBLT
🔧 Installation
Install SuperBLT if you haven't already.
Download this repository (green Code button → Download ZIP) and unzip it.
Copy the DoublePriceCokeBags folder into your PAYDAY 2/mods/ folder.
Check that the path looks like this:
PAYDAY 2/
└── mods/
    └── DoublePriceCokeBags/
        ├── mod.txt
        └── lua/
            ├── money.lua
            └── playercarry.lua
Launch the game. The mod should be listed in the in-game Mods menu.


🗑️ Uninstalling

Delete the DoublePriceCokeBags folder from PAYDAY 2/mods/. Nothing in your save is permanently changed. Prices return to normal as soon as the mod is gone.

⚙️ Configuration

Open DoublePriceCokeBags/lua/money.lua and change this line at the top:

lua
local PRICE_MULTIPLIER = 2

Set it to 3 for triple prices, 1.5 for a gentler increase, or 0.5 if you'd rather have everything half off.

❓ FAQ

Does this work in multiplayer? It runs, but the effects are local. The carry change only applies to your own player, and other players won't have doubled prices. It's best played solo or with friends who know you're running it.

Will I get flagged as a cheater? The mod doesn't touch loot values, XP or payouts. Still, use it in private or friends-only lobbies to be safe and fair to others.

Something stopped working after a game update. Check PAYDAY 2/mods/logs/ for errors and open an issue with the log attached.

Does it conflict with other mods? Mods that also change shop prices or carry movement may clash with it. Try disabling other mods to find the conflict.
