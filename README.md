# Immersive Pendor

## Description

Immersive Pendor is a solo-built overhaul submod for **Prophesy of Pendor** that deepens the roleplay and quality of life of the base mod. It adds new companion storylines, world-map events, and diplomacy options, and smooths out dozens of everyday rough edges, all while staying true to Pendor's tone and lore.

Immersive Pendor is **out of beta** as of version 1.0. I'm a one-man army, so bug reports and feedback are hugely appreciated.

See the full version history in the [changelog](CHANGELOG.md).

## Download

Download the latest **Immersive Pendor** release from **[Nexus Mods](https://www.nexusmods.com/mbwarband/mods/6794)**. You also need **[Prophesy of Pendor v3.9.5](https://www.nexusmods.com/mbwarband/mods/3710)** and **[The Complete Arsenal of Al-Aziz](https://www.nexusmods.com/mbwarband/mods/6315)**, separate downloads from their authors. See the installation steps below.

## Discord Channel

https://discord.gg/5amz6uSwz

## Installation instructions

Install in this exact order, overwriting when prompted:

1. **[Prophesy of Pendor v3.9.5](https://www.nexusmods.com/mbwarband/mods/3710)** (clean, this exact version)
2. **The Complete Arsenal of Al-Aziz**
3. **Immersive Pendor** (the latest release folder) — always last

Recommended: install it as its own module, so vanilla PoP and your existing saves stay untouched.

1. In your `Mount&Blade Warband\Modules\` folder, copy the whole `Prophesy of Pendor V3.9.5` folder and rename the copy (e.g. `Immersive Pendor 0.45`). The launcher labels each module by its folder name.
2. Install **[The Complete Arsenal of Al-Aziz](https://www.nexusmods.com/mbwarband/mods/6315)** into that new folder, overwriting when prompted. Don't skip this — the mod needs its items.
3. Copy everything in the Immersive Pendor download from [Nexus](https://www.nexusmods.com/mbwarband/mods/6794) into that same folder, overwriting when prompted. Keep the folder structure: `Resource\`, `Textures\`, `Sounds\` and `languages\en\` go into the matching subfolders. This also replaces `item_kinds1.txt` and `Resource\ACOK_other.brf`, which is intended.
4. Launch Warband, pick the module, and **start a new game**. Saves from unmodified PoP or from older Immersive Pendor versions may break, because indices changed.

**Don't re-install Al-Aziz after step 3.** It would overwrite Immersive Pendor's items, dialog, menus and scripts. If that happens, copy the Immersive Pendor folder over the top again.

## Main features

- **New companion personal quests** — multi-stage backstory arcs for Sir Ansen, Sir Rayne, Leslie, Diev, Alyssa, and Sir Roland.
- **Random travelling events** — 30 world-map encounters with choices and rewards.
- FREELANCER
- **Expanded diplomacy** — trade agreements between kingdoms, petition your king to declare war or seek peace, return fiefs, and ransom captured kings for peace.
- **Quality-of-life** — troop-upgrade button, higher XP/point gains, more loot, scaling prisoner capacity, faster training & fief improvements, "use your own gear" tournaments with bigger bets/payouts, reduced food drain, compliment/insult lords, feast relation bonuses, and many smaller fixes.
- **Faction-wide troop rebalance** — close to two hundred troop types across every faction (Sarleon, Ravenstern, the Empire, the D'Shar, the Fierdsvain, and Pendor) re-equipped with reworked loadouts, adjusted attributes, weapon proficiencies and skills, and several revised upgrade paths.

## New mechanics

How the bigger new systems work in-game is explained on a separate page, [NEW_MECHANICS.md](NEW_MECHANICS.md):

- [Enlisting as a soldier (Freelancer)](NEW_MECHANICS.md#enlisting-as-a-soldier-freelancer)
  - [Getting promoted](NEW_MECHANICS.md#getting-promoted)
- [Trade agreements between kingdoms](NEW_MECHANICS.md#trade-agreements-between-kingdoms)
- [Hire elite troops from a Master-at-Arms](NEW_MECHANICS.md#hire-elite-troops-from-a-master-at-arms)

## Requirements

- Mount & Blade: Warband
- **[Prophesy of Pendor v3.9.5](https://www.nexusmods.com/mbwarband/mods/3710)** (required)
- **[The Complete Arsenal of Al-Aziz](https://www.nexusmods.com/mbwarband/mods/6315)** (required — install it before Immersive Pendor)
- WSE2 recommended (used in development) but not required — runs on standard Warband too.

## Editing troops in Morgh's Editor

Morgh's Editor v1.50 can open and save Immersive Pendor's troops (fixed in 0.500). One limit, from the editor itself and the same in vanilla PoP: it shows "Error #6 in ShowTroop" on any troop whose gear has a quality bonus (masterwork, lordly and so on). That covers most lords, the kings and the mercenary leaders. Edit those troops in `troops.txt` with a plain text editor instead. The game itself is not affected.

## Roadmap / Future plans

This is a living project. The rough priorities going forward:

- **Stability first** — squash bugs and polish what's already in the mod. Reported issues take priority over new content.
- **A personal quest for every companion** — extend the multi-stage backstory arcs until *all* of Pendor's companions have one, not just the current handful.
- **A main questline (longer term)** — an overarching story to give the campaign a narrative spine, once the companion arcs are in place.

Plans may shift based on feedback and how much time a one-man army can find. Suggestions are welcome.

## Permissions

Immersive Pendor is free to download and play, and you are welcome to read its files to learn how things are done.

**Please ask before reusing it.** Do not include Immersive Pendor's files, code, scripts, troops, items, quests or other content, in whole or in part, in another mod or submod, and do not re-upload them anywhere, without my written permission first. Ask on the Discord channel or on the [Nexus page](https://www.nexusmods.com/mbwarband/mods/6794).

If I give permission, credit Immersive Pendor by name and link the Nexus page in your mod's description and readme.

Immersive Pendor is itself built on Prophesy of Pendor and on community work used with credit (see Shout outs). Those parts belong to their own authors, and their own permissions apply.

## Shout outs

The Prophesy of Pendor development team, whose incredible mod this is built upon.

The original creator and founder of the Prophesy of Pendor mod series Saxondragon

The Warband / PoP tweaking community, whose tweak guides inspired many of the quality-of-life changes.

Freelancer Team for creating amazing mod!

Pendor Rearmed creator for inspiring me on balancing troop changes!

Dalion for supporting me with modding resources.

The author of The Complete Arsenal of Al-Aziz, a required base layer of Immersive Pendor.

The community tweak authors from the Prophesy of Pendor wiki "Tweaks" page: Dalion, Leonion, VonDegurechaff, BananaFruit, Vetrogor, Countyboar, TheMageLord, Alex Toews, Caba'drin, Timon, Swadia Nutt, Hardrada, Damon, Tingyun, rubik, Dimasik, Dare2Die, Baltic Marauder and lconracl, and the wiki editors who maintain the page.

Baltic Marauder and lconracl for the Kraken Plate armour (Tweak 18d), and Dare2Die for the dark Pendor armours (Tweak 18e).

Llew2 (OSP) for the firearm models, and Dalion for the firearm code (Tweak 18f) and the horse whistle (Tweak 8d).

The Dismemberment Mod Kit for the decapitation effects, sounds and head model, and Davee of the Vikingr mod for the decapitation.

FrozenPainter for the reworked scenes (Hidden Mines of Al-Aziz, D'Shar Raider Lair, Brigand Camp, Snake Cult Shrine, Vanskerry Landing, Yasin and 16 more D'Shar villages), used with permission.

Iceqatius for the Slavers Domain scene (OSP), the base of the Jatu slaver lair.

Sharken, thank you for all the bug reports and feedback.
