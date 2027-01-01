# I Heart Rebirth - Director's Cut (OpenMW 0.51.0+)

> [!NOTE]
> **Full Step-by-Step Install, Update, and Troubleshooting Guide:** [INSTRUCTIONS.md](INSTRUCTIONS.md)

[Features](#core-vision--key-features) · [What's Included](#whats-included) · [Screenshots](#screenshots) · [System Specs](#disk-space--hardware-recommendations) · [Quick Start](#quick-start-installation) · [FAQ](#frequently-asked-questions-faq) · [Changelog](#changelog) · [Credits & Support](#credits--links) · [Discord](https://discord.gg/zYDrFSxGM)

**I Heart Rebirth - Director's Cut** is an automated Wabbajack modlist for **OpenMW 0.51.0+** that unites **Morrowind Rebirth** with **Tamriel Rebuilt**, **Project Cyrodiil**, and **Skyrim: Home of the Nords**. Built on the **I Heart Vanilla: Director's Cut** foundation, it brings Vvardenfell and the mainland together into one cohesive world with responsive mode
 combat, smooth performance, and fast startup times.

---

## Balance Philosophy, Active Development & Save Safety

* **Tamriel Rebuilt-Focused Vanilla Balance:** While *Morrowind Rebirth* overhauls towns, landscapes, and interiors across Vvardenfell, its stat and economy changes can clash with mainland balance. This list restores **vanilla stats** for weapons, armor, potions, tools, and magic while keeping *Morrowind Rebirth's* new items, locations, and world additions intact so Vvardenfell matches *Tamriel Rebuilt*, *Project Cyrodiil*, and *Skyrim: Home of the Nords*.
* **Deep Compatibility Engineering:** Major conflicts between *Morrowind Rebirth* and the mainland projects are resolved through custom OpenMW Lua compatibility patches and a dedicated conflict-resolution merge—connecting two-way boat and caravan travel between Vvardenfell and the mainland while bridging ingredients, creatures, and world edits so everything works together seamlessly.
* **Frequent & Save-Safe Updates:** This modlist is actively maintained and updated frequently with new compatibility fixes, visual polish, and refinements. Routine updates are **safe to apply mid-playthrough** on existing saves—only major landmass expansions from *Tamriel Rebuilt* or *Project Tamriel* will require a fresh save.

---

## Core Vision & Key Features

| Pillar | What It Does |
| :--- | :--- |
| **Unified World & Custom OpenMW Lua Compatibility** | Pairs *Morrowind Rebirth* with *Tamriel Rebuilt*, *Project Cyrodiil*, and *Skyrim: Home of the Nords* using custom OpenMW Lua compatibility patches and a merged conflict-resolution plugin so travel routes, quests, items, creatures, and world edits work together smoothly. |
| **Precision & Momentum 3.0 Combat** | Overhauls melee and ranged combat with kinetic hit detection, **ReAnimation v3**, **Impact Effects**, **Arrow Stick**, **QuickLoot**, and **Dynamic Actors**, while keeping classic Morrowind weapon, armor, potion, and magic balance intact. |
| **Pre-Baked Navmesh Cache (428,469 Tiles)** | Includes a pre-generated `navmesh.db` covering Vvardenfell, *Morrowind Rebirth*, and *Tamriel Rebuilt*—wired automatically through the launch scripts and Mod Organizer 2—so cities and exterior regions load without navmesh stutter. |
| **Custom 1K Normal & Specular Lighting** | Adds 1K tangent-space normal and specular maps across *Morrowind Rebirth*, *Morrowind Enhanced Textures*, and *Tamriel_Data HD* for consistent surface lighting, balanced mid-range VRAM usage, and fast boot times inside pre-packed `.bsa` archives. |

---

## What's Included

| Category | Highlights |
| :--- | :--- |
| **Landmasses & World Overhauls** | *Morrowind Rebirth*, *Tamriel Rebuilt*, *Project Cyrodiil*, *Skyrim: Home of the Nords*, and *Expansion Delay* |
| **Visuals & Lighting** | *Morrowind Enhanced Textures*, *Tamriel_Data HD*, custom 1K normal/specular maps, *Morrowind Rebirth HD Textures & Normal Maps*, *Better Waterfalls 2.0.1*, and *Subtle Enchantment Sheen* |
| **Audio & Immersion** | *AURA OpenMW 0.9.1* and *muahwii's Rebirth Signposts* |
| **Combat & Gameplay** | *Precision & Momentum 3.0*, *ReAnimation v3*, *Impact Effects*, *Arrow Stick*, *QuickLoot*, *Dynamic Actors*, *Slim Enemy Bars*, and *Daedra Use Bound Equipment* |
| **Custom Compatibility & Performance** | *TR & Morrowind Rebirth OpenMW Lua Patch Hub*, `IHeartRebirth_DeltaMerge` (`delta-merged.omwaddon`), and a pre-baked 428,469-tile `navmesh.db` cache |

> Browse the complete mod and plugin load order in **[MODLIST.md](MODLIST.md)**.

---

## Screenshots

| Seyda Neen | Balmora |
| :---: | :---: |
| ![Seyda Neen](screenshots/seyda_neen.jpg) | ![Balmora](screenshots/balmora.jpg) |
| **Sadrith Mora** | **Wolverine Hall** |
| ![Sadrith Mora](screenshots/mora.jpg) | ![Wolverine Hall](screenshots/wolverine_hall.jpg) |

---

## Disk Space & Hardware Recommendations

| Component | Recommended Spec |
| :--- | :--- |
| **Storage Type** | SSD strongly recommended for fast `.bsa` loading |
| **Peak Install Space** | ~30 GB total during installation (before deleting downloads) |
| **Final Installed Size** | ~17 GB after deleting the downloads folder |
| **OpenMW Version** | OpenMW 0.51.0 or newer (64-bit Windows) |
| **Graphics / VRAM** | Mid-range GPU with 4 GB+ VRAM (optimized 1K normal/specular maps) |

---

## Requirements

1. **The Elder Scrolls III: Morrowind (GOTY Edition)**
   * Clean, unmodified English installation on Steam or GOG.
   * **Important:** Before opening Wabbajack, launch vanilla Morrowind once through Steam or GOG, click **Options**, close it, and exit. This generates `Morrowind.ini` and sets the Windows Registry path so Wabbajack detects your game folder.
2. **OpenMW 0.51.0 (or newer)**
   * Install **OpenMW 0.51.0+** and run the OpenMW Wizard once, pointing it to your clean Morrowind `Data Files` folder.
3. **Wabbajack**
   * Latest Wabbajack client release.

---

## Quick Start Installation

1. **Install via Wabbajack:** Open Wabbajack, enable **Unofficial Lists** in the gallery, and select **I Heart Rebirth - Director's Cut** (or choose **Install from Disk** with `I Heart Rebirth.wabbajack`). Pick an install path outside `Program Files` (such as `C:\Modlists\I-Heart-Rebirth`) and start the install.
2. **Sync Configs & Launch:** Open your install folder and run **`Install_to_OpenMW.bat`** or **`Launch_OpenMW.bat`** to remap paths, sync your OpenMW config files, and start the game. You can also launch through **`ModOrganizer.exe`** using the **OpenMW** profile.
3. **Optional Cleanup:** Once Wabbajack finishes installing (~30 GB peak space), you can safely delete the `downloads` folder to reclaim disk space, leaving a ~17 GB final install.

> For detailed setup steps, update instructions, and troubleshooting, see **[INSTRUCTIONS.md](INSTRUCTIONS.md)**.

---

## Important Gameplay Notes

* **In-Game Mod Settings:** Press **F2** -> **Options** -> **Scripts** on the main menu or in-game to customize **Precision & Momentum 3.0**, **ReAnimation v3**, **QuickLoot**, **Impact Effects**, **Dynamic Actors**, and the **Tamriel Rebuilt & Morrowind Rebirth** compatibility patches.
* **Keep the Load Order As-Is:** The plugin and `.omwscripts` load order (with `delta-merged.omwaddon` at the bottom) is pre-configured to keep *Morrowind Rebirth* and the mainland provinces compatible.

---

## Frequently Asked Questions (FAQ)

<details>
<summary><strong>Does this modlist use OpenMW or MGE XE / MWSE?</strong></summary>

This modlist runs natively on **OpenMW 0.51.0+** (64-bit Windows) and does not use MGE XE or MWSE. Real-time shadows, normal/specular lighting, distant land, and Lua gameplay mods are pre-configured out of the box.
</details>

<details>
<summary><strong>How does this list handle Morrowind Rebirth balance and merchant gold?</strong></summary>

While *Morrowind Rebirth* overhauls towns, landscapes, and interiors across Vvardenfell, this list restores **vanilla stats** for weapons, armor, potions, tools, and magic so combat and item progression match *Tamriel Rebuilt*, *Project Cyrodiil*, and *Skyrim: Home of the Nords*, while keeping *Morrowind Rebirth's* world additions and economy pacing intact.
</details>

<details>
<summary><strong>Do I need Nexus Mods Premium to install with Wabbajack?</strong></summary>

Nexus Premium enables automatic hands-free downloads in Wabbajack, but free Nexus accounts still work—Wabbajack will prompt you to click download on each archive until the download finishes (~30 GB peak space during install, ~17 GB after deleting downloads).
</details>

<details>
<summary><strong>Can I update mid-playthrough without starting a new character?</strong></summary>

Yes for routine updates. Routine modlist updates are save-safe on existing characters—only major landmass expansions from *Tamriel Rebuilt* or *Project Tamriel* require a fresh save. See **[INSTRUCTIONS.md](INSTRUCTIONS.md)** for step-by-step update instructions.
</details>

---

## Changelog

### v0.2.0 (Wabbajack v0.2.0)

* Added **AURA OpenMW 0.9.1**, **Better Waterfalls 2.0.1**, **muahwii's Rebirth Signposts**, and **Morrowind Rebirth HD Textures & Normal Maps**.
* Updated **TR & Morrowind Rebirth OpenMW Lua Patch Hub** with `RebirthIngredientsTR_Patch`, `RebirthCreaturesTR_Patch`, `HarvestLights_Rebirth_Patch`, `KhajiitIntro_MorrowindRebirth_Patch`, Impact Effects & Arrow Stick Rebirth material mappings, and Subtle Enchantment Sheen.
* Optimized load order across all 66 plugins and `.omwscripts`, placed `Expansion Delay.ESP` below `Morrowind Rebirth [Main].ESP`, and cleaned Vvardenfell/Bloodmoon MIP overrides while preserving `MorrowindInteriorsProject_TR.ESP`.

<details>
<summary><strong>Previous Releases (v1.11 – v1.5)</strong></summary>

### v1.11 (Wabbajack v0.1.11)

* Updated `IHeartRebirth_DeltaMerge` and the `TR_MR_OpenMW_Lua_Patch_Hub` compatibility patches to resolve conflicts between *Morrowind Rebirth*, *Tamriel Rebuilt*, *Project Cyrodiil*, and *Skyrim: Home of the Nords*.
* Added a pre-baked 428,469-tile `navmesh.db` cache covering Vvardenfell, *Morrowind Rebirth*, and *Tamriel Rebuilt*—wired automatically through `Install_to_OpenMW.bat`, `Launch_OpenMW.bat`, and Mod Organizer 2 (`--user-data`) for stutter-free city and exterior traversal.
* Added 1K normal and specular maps (`_nh.dds` / `_spec.dds`) across *Morrowind Rebirth*, *Morrowind Enhanced Textures*, and *Tamriel_Data HD*, with object and terrain normal/specular lighting enabled in `settings.cfg`.
* Tuned exterior cell preloading (`min = 16`, `max = 32`, `preload doors = false`), actor processing range (`4608`), and 2048 + terrain shadow bias (`polygon offset factor = 2.0`, `units = 4.0`) to eliminate curved-wall shadow acne while maintaining smooth mid-range frame pacing.

### v1.8 (Wabbajack v0.1.8)

* Restored Vanilla stats for weapons, armor, potions, tools, and magic over Morrowind Rebirth while keeping Rebirth's new items and world additions intact.
* Updated the TR & Morrowind Rebirth Lua Patch Hub to v1.0.4, restoring two-way travel boats and caravaners between Vvardenfell and the mainland.
* Added 3-cell distant land (`24576`), sky-blended exponential fog, `2048` real-time outdoor/indoor shadows, and normal/specular shader lighting to `settings.cfg`.
* Updated `Install_to_OpenMW.bat` and `Launch_OpenMW.bat` to auto-detect OpenMW 0.51.0+ on any drive and resolved `meshes/x/ex_volcano.nif`.

### v1.6

* Moved target engine to OpenMW 0.51.0+ and updated Precision & Momentum to 3.0.0.
* Fixed Graphic Herbalism override order above Morrowind Rebirth.
* Added Slim Enemy Bars, Daedra Use Bound Equipment, and Arrow Stick.
* Removed Morrowind.ini preflight check for GOG installs.

### v1.5

* Removed obsolete `TR_OldEbonheart_COC_Fix` archive from the modlist manifest to resolve missing Nexus Mods file errors during Wabbajack installation.
* Clarified pre-installation Steam/GOG launcher requirement to ensure `Morrowind.ini` is generated prior to running Wabbajack.

</details>

---

## Credits & Links

### Modlist Author (`muahwii`)

* **I Heart Rebirth - Director's Cut:** https://www.nexusmods.com/morrowind/mods/61429
* **Precision & Momentum: Kinetic Combat:** https://www.nexusmods.com/morrowind/mods/61183
* **Tamriel Rebuilt And Morrowind Rebirth - OpenMW Lua Patch Hub:** https://www.nexusmods.com/morrowind/mods/61426
* **muahwii's Rebirth Signposts (Rebirth and Tamriel Data):** https://www.nexusmods.com/morrowind/mods/61506

### Community Foundations & Featured Mods

* **Slim Enemy Bars by fasmods:** https://www.nexusmods.com/morrowind/mods/61122
* Built upon the **Modding-OpenMW** *I Heart Vanilla: Director's Cut* foundation, **Morrowind Rebirth** by `trancemaster_1988`, **Tamriel Rebuilt**, **Project Tamriel**, **Daedra Use Bound Equipment**, **Arrow Stick**, and the OpenMW Lua modding community.

---

## Support & Custom Modifications

* **Official List Only:** Support is only provided for unmodified installations of **I Heart Rebirth - Director's Cut**.
* **No Support for Added/Removed Mods:** Adding, removing, disabling, or altering any mods, plugins, or load order entries voids support. If you modify the list, you are on your own for troubleshooting.
* **Before Asking for Help:** Make sure you launched vanilla Morrowind once via Steam/GOG so `Morrowind.ini` exists before running Wabbajack or OpenMW.
* **Reporting Bugs:** On an unmodified install, submit logs and reproduction steps using the [GitHub Bug Report Form](https://github.com/muahwii/I-Heart-Rebirth-Directors-Cut/issues/new/choose).
* **Community & Updates Discord:** Join the [I Heart Rebirth - Director's Cut Discord](https://discord.gg/zYDrFSxGM) for release announcements, mod suggestions, and install help.

---

## Support My Work

All my mods and tools are completely free with no paywalls. If you'd like to support continued development, leaving a tip on Ko-fi is totally optional.

Thank you for supporting independent modding.

[Buy Me a Skooma](https://ko-fi.com/S6S41BUCJ8)