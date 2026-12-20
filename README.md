# Dragon Quest Monsters 3DS — Gender Patches

Patches for both Dragon Quest Monsters games on Nintendo 3DS:

- **Dragon Quest Monsters: Terry's Wonderland 3D** — Title ID `0004000000074600`
- **Dragon Quest Monsters 2: Iru and Luca's Marvelous Mysterious Key** — Title ID `00040000000CF500`

## What the patches do

- Remove the gender rule in monster breeding. Any two different monsters can be selected as parents.
- Keep the rule that the same monster cannot be used in both slots.
- Keep the level 10 minimum for both parents.
- Hide the gender symbols (♂ / ♀ / 万能) in game text that uses the gender-symbol function: monster lists, status screen, breeding screen, and so on.

The patches are IPS files for `code.bin`. They work with the Japanese game and with the English-patched versions.

## Files

| Game | 3DS / Luma zip | Azahar / Citra zip | Raw patch |
| --- | --- | --- | --- |
| Terry's Wonderland 3D | [DQMT-BreedingPatch-Luma.zip](DQM-Terry3D/DQMT-BreedingPatch-Luma.zip) | [DQMT-BreedingPatch-Azahar.zip](DQM-Terry3D/DQMT-BreedingPatch-Azahar.zip) | [code.ips](DQM-Terry3D/code.ips) |
| DQM2: Iru and Luca | [DQMT2-BreedingPatch-Luma.zip](DQM2-IruLuca/DQMT2-BreedingPatch-Luma.zip) | [DQMT2-BreedingPatch-Azahar.zip](DQM2-IruLuca/DQMT2-BreedingPatch-Azahar.zip) | [code.ips](DQM2-IruLuca/code.ips) |

## Install on a 3DS (Luma3DS)

1. In Luma3DS configuration (hold **SELECT** while powering on), turn on **Enable game patching**.
2. Unzip the Luma zip to the root of the SD card. It creates:
   - `luma/titles/0004000000074600/code.ips` — Terry's Wonderland 3D
   - `luma/titles/00040000000CF500/code.ips` — DQM2
3. Start the game. To remove a patch, delete its `code.ips` file.

## Install by QR code (no computer)

The QR codes below link directly to the Luma patch ZIP files. They can be downloaded and extracted on the console with a QR-capable file manager:

- **NSA** (0.9.12 or newer): Remote Install → Scan QR Code. It downloads the ZIP and extracts it to the SD card. Choose the SD card root so the `luma` folder is created there.
- **3dsDL**: Scan QR Code → download the ZIP → Files → extract the ZIP to the SD card root.

**FBI cannot install these ZIP files.** hShop-style QR installs in FBI only accept CIA files. A Luma patch is a file for the SD card, not a title, so it must be downloaded and extracted to the SD card as above.

### Terry's Wonderland 3D

![QR code for the Terry's Wonderland 3D Luma patch](qr/DQMT-3DS-QR.png)

Link: `https://raw.githubusercontent.com/epidgin/DQM3D-Gender-Patches/main/DQM-Terry3D/DQMT-BreedingPatch-Luma.zip`

### DQM2: Iru and Luca

![QR code for the DQM2 Luma patch](qr/DQM2-3DS-QR.png)

Link: `https://raw.githubusercontent.com/epidgin/DQM3D-Gender-Patches/main/DQM2-IruLuca/DQMT2-BreedingPatch-Luma.zip`

## Install on Azahar / Citra

Unzip the Azahar zip into the Azahar user folder on macOS:

`~/Library/Application Support/Azahar/`

It creates `load/mods/<Title ID>/exefs/code.ips`. You can also use Azahar's **Open Mods Location** for the game and put `code.ips` inside the `exefs` folder.

## Game Boy Color patches

BPS patches for the Dragon Warrior / Dragon Quest Monsters games on Game Boy Color. All include an updated title screen. The Dragon Quest Monsters games also remove gender. In both DQM2 games, the egg evaluator is replaced by an NPC that sells random eggs.

Apply each `.bps` patch to the matching original ROM with a patcher such as Floating IPS.

### Dragon Quest I & II

![Title screen for Dragon Quest I](DQ%20I%26II%20GBC/Dragon%20Quest%20I%20%26%20II-DQ1.png)

![Title screen for Dragon Quest II](DQ%20I%26II%20GBC/Dragon%20Quest%20I%20%26%20II-DQ2.png)

Patch: [Dragon_Quest_I_II_Pigeom.bps](DQ%20I%26II%20GBC/Dragon_Quest_I_II_Pigeom.bps)

### Dragon Quest III

![Title screen for Dragon Quest III](DQ%20III%20GBC/Dragon%20Quest%20III-3.png)

Patch: [Dragon_Quest_III_Pigeom.bps](DQ%20III%20GBC/Dragon_Quest_III_Pigeom.bps)

### Dragon Quest Monsters

![Title screen for Dragon Quest Monsters](DQMGBC/Dragon%20Quest%20Monsters-0.png)

Patch: [Dragon_Quest_Monsters_PigeomQOL.bps](DQMGBC/Dragon_Quest_Monsters_PigeomQOL.bps)

Removes gender.

### Dragon Quest Monsters 2: Cobi's Journey

![Title screen for Dragon Quest Monsters 2: Cobi's Journey](DQM2-CJ/Dragon%20Quest%20Monsters%202%20-%20Cobi's%20Journey.png)

Patch: [Dragon_Quest_Monsters_2_Cobis_Journey_PigeomQOL.bps](DQM2-CJ/Dragon_Quest_Monsters_2_Cobis_Journey_PigeomQOL.bps)

Removes gender. The egg evaluator is replaced by an NPC that sells random eggs.

### Dragon Quest Monsters 2: Tara's Adventure

![Title screen for Dragon Quest Monsters 2: Tara's Adventure](DQM2-TA/Dragon%20Quest%20Monsters%202%20-%20Tara's%20Adventure.png)

Patch: [Dragon_Quest_Monsters_2_Taras_Adventure_PigeomQOL.bps](DQM2-TA/Dragon_Quest_Monsters_2_Taras_Adventure_PigeomQOL.bps)

Removes gender. The egg evaluator is replaced by an NPC that sells random eggs.

## Notes

- **Back up your save first.**
- Edited or same-gender-bred monsters may be treated as invalid for online play. There is no official support for modified monsters online.
- Fixed text in the message data (for example, a tutorial sentence that prints a gender symbol) is not changed by these patches.
- Only the IPS patches are distributed here; the full `code.bin` files (game code) are not included.
- The patched logic was tested in an ARM emulator with fake monster data. It was not tested in the real game.
