# I Heart Rebirth - Director's Cut (OpenMW 0.51.0)

**I Heart Rebirth - Director's Cut** is an automated Wabbajack modlist combining **I Heart Vanilla: Director's Cut** (Tamriel Rebuilt, Project Cyrodiil, Skyrim: Home of the Nords, and Vanilla+ visual/consistency fixes) with **Morrowind Rebirth**, **Precision & Momentum** combat, **ReAnimation v3**, **QuickLoot**, **Impact Effects**, and **Dynamic Actors** on **OpenMW 0.51.0**.

---

## Requirements

1. **The Elder Scrolls III: Morrowind (GOTY Edition)**
   - Steam or GOG English installation (clean, unmodified install).
   - **Important:** Before opening Wabbajack, click **Play** in Steam/GOG to open the Morrowind Launcher, click **Options**, close it, and exit. This generates `Morrowind.ini` and sets the Windows Registry path so Wabbajack does not report a missing `Morrowind.ini` error.
2. **OpenMW 0.51.0 (or newer)**
   - Download and install **OpenMW 0.51.0**.
   - Run the OpenMW Wizard once and point it to your clean Morrowind `Data Files` folder.
3. **Wabbajack**
   - Latest Wabbajack client release.

---

## Installation Instructions

### Step 1: Install via Wabbajack
1. Open **Wabbajack** and either select **I Heart Rebirth - Director's Cut** from the gallery (with **Unofficial Lists** enabled) or click **Install from Disk** and select `I Heart Rebirth.wabbajack`.
2. Choose an **Installation Location** outside of `Program Files` (for example, `C:\Modlists\I-Heart-Rebirth` or `D:\Modlists\I-Heart-Rebirth`).
3. Choose a **Download Location** (can be shared with other Wabbajack lists).
4. Click **Install** and wait for Wabbajack to finish downloading and extracting all archives.

### Step 2: Sync Configs & Launch OpenMW
Once Wabbajack finishes installing, open your install folder and use either method below:

* **Option A - Direct Launch (Recommended):** Double-click **`Install_to_OpenMW.bat`** or **`Launch_OpenMW.bat`** to remap paths, sync `openmw.cfg` and `settings.cfg` into `Documents\My Games\OpenMW\`, and start OpenMW.
* **Option B - Mod Organizer 2:** Run **`ModOrganizer.exe`**, select **OpenMW** in the top-right dropdown, and click **Run** (triggers `Launch_OpenMW.bat`).

---
## Recommended In-Game Settings & Notes

- **Pre-Baked Navmesh Cache (428,469 Tiles):** Includes a full pre-generated `navmesh.db` covering Vvardenfell, *Morrowind Rebirth*, and *Tamriel Rebuilt* automatically wired via `Install_to_OpenMW.bat`, `Launch_OpenMW.bat`, and Mod Organizer 2 so cities and exterior regions load with zero runtime navmesh stutter.
- **Custom 1K Normal & Specular Packs (`.bsa` Optimized):** Custom-built `1K` tangent-space normal (`_nh.dds`) and specular (`_spec.dds`) maps plus `Morrowind Rebirth` HD textures are pre-packed into `.bsa` archives for consistent surface lighting across Vvardenfell and the mainland, mid-range VRAM efficiency, and fast boot times. These custom packs are intentionally not uploaded to Nexus Mods out of respect for original asset permissions and non-commercial fair use (zero profit or monetization).
- **Fast Startup:** All major texture and mesh overhauls (*TamrielDataHD*, *Morrowind Rebirth*, *Morrowind Enhanced Textures*, and *Morrowind Optimization Patch*) are pre-packed into `.bsa` archives so OpenMW 0.51.0 boots in a few seconds with no startup hang.
- **Lua Script Settings:** Press **F2** -> **Options** -> **Scripts** on the main menu or in-game to customize **Precision & Momentum**, **ReAnimation v3**, **QuickLoot**, **Impact Effects**, **Dynamic Actors**, and the **Tamriel Rebuilt & Morrowind Rebirth** compatibility bridges.
- **Do Not Re-Sort Plugins:** The load order (with `delta-merged.omwaddon` at the bottom) is pre-configured for compatibility between *Morrowind Rebirth* and *Tamriel Rebuilt*.

---

- **Reclaim Disk Space After Install:** Once Wabbajack finishes installing, you may safely delete your `downloads` folder (~11 GB) to save disk space while keeping the playable installation intact.

## Changelog

### v0.2.0 (Wabbajack v0.2.0)
- Added **AURA OpenMW 0.9.1**, **Better Waterfalls 2.0.1**, **muahwii's Rebirth Signposts**, and **Morrowind Rebirth HD Textures & Normal Maps**.
- Updated **TR & Morrowind Rebirth OpenMW Lua Patch Hub** with RebirthIngredientsTR_Patch, RebirthCreaturesTR_Patch, HarvestLights_Rebirth_Patch, KhajiitIntro_MorrowindRebirth_Patch, Impact Effects & Arrow Stick Rebirth material mappings, and Subtle Enchantment Sheen.
- Optimized load order across all 66 plugins and .omwscripts, placed Expansion Delay.ESP below Morrowind Rebirth [Main].ESP, and cleaned Vvardenfell/Bloodmoon MIP overrides while preserving MorrowindInteriorsProject_TR.ESP.
### v0.2.0 (Wabbajack v0.2.0)
- Added **AURA OpenMW 0.9.1**, **Better Waterfalls 2.0.1**, **muahwii's Rebirth Signposts**, and **Morrowind Rebirth HD Textures & Normal Maps**.
- Updated **TR & Morrowind Rebirth OpenMW Lua Patch Hub** with RebirthIngredientsTR_Patch, RebirthCreaturesTR_Patch, HarvestLights_Rebirth_Patch, KhajiitIntro_MorrowindRebirth_Patch, Impact Effects & Arrow Stick Rebirth material mappings, and Subtle Enchantment Sheen.
- Optimized load order across all 66 plugins and .omwscripts, placed Expansion Delay.ESP below Morrowind Rebirth [Main].ESP, and cleaned Vvardenfell/Bloodmoon MIP overrides while preserving MorrowindInteriorsProject_TR.ESP.
### v1.11 (Wabbajack v0.1.11)

- Updated `IHeartRebirth_DeltaMerge` and the `TR_MR_OpenMW_Lua_Patch_Hub` compatibility patches to resolve conflicts between *Morrowind Rebirth*, *Tamriel Rebuilt*, *Project Cyrodiil*, and *Skyrim: Home of the Nords*.
- Added a pre-baked 428,469-tile `navmesh.db` cache covering Vvardenfell, *Morrowind Rebirth*, and *Tamriel Rebuilt*, wired automatically through `Install_to_OpenMW.bat`, `Launch_OpenMW.bat`, and Mod Organizer 2 (`--user-data`) for stutter-free city and exterior traversal.
- Added 1K normal and specular maps (`_nh.dds` / `_spec.dds`) across *Morrowind Rebirth*, *Morrowind Enhanced Textures*, and *Tamriel_Data HD*, with object and terrain normal/specular lighting enabled in `settings.cfg`.
- Tuned exterior cell preloading (`min = 16`, `max = 32`, `preload doors = false`), actor processing range (`4608`), and 2048 + terrain shadow bias (`polygon offset factor = 2.0`, `units = 4.0`) to eliminate curved-wall shadow acne while maintaining smooth mid-range frame pacing.

### v1.8 (Wabbajack v0.1.8)
- Restored Vanilla stats for weapons, armor, potions, tools, and magic over Morrowind Rebirth while keeping Rebirth's new items and world additions intact.
- Updated the TR & Morrowind Rebirth Lua Patch Hub to v1.0.4, restoring two-way travel boats and caravaners between Vvardenfell and the mainland.
- Added 3-cell distant land (`24576`), sky-blended exponential fog, `2048` real-time outdoor/indoor shadows, and normal/specular shader lighting to `settings.cfg`.
- Updated `Install_to_OpenMW.bat` and `Launch_OpenMW.bat` to auto-detect OpenMW 0.51.0+ on any drive and resolved `meshes/x/ex_volcano.nif`.

### v1.6
- Moved target engine to OpenMW 0.51.0+ and updated Precision & Momentum to 3.0.0.
- Fixed Graphic Herbalism override order above Morrowind Rebirth.
- Added Slim Enemy Bars, Daedra Use Bound Equipment, and Arrow Stick.
- Removed Morrowind.ini preflight check for GOG installs.

### v1.5
- Removed obsolete `TR_OldEbonheart_COC_Fix` archive from the modlist manifest to resolve missing Nexus Mods file errors during Wabbajack installation.
- Clarified pre-installation Steam/GOG launcher requirement to ensure `Morrowind.ini` is generated prior to running Wabbajack.

---

## Credits & Links
- **Modlist Author (muahwii):**
  - **I Heart Rebirth - Director's Cut:** https://www.nexusmods.com/morrowind/mods/61429
  - **Precision & Momentum: Kinetic Combat:** https://www.nexusmods.com/morrowind/mods/61183
  - **Tamriel Rebuilt And Morrowind Rebirth - OpenMW Lua Patch Hub:** https://www.nexusmods.com/morrowind/mods/61426
- **Community Foundations & Featured Mods:**
  - **Slim Enemy Bars by fasmods:** https://www.nexusmods.com/morrowind/mods/61122
  - Built upon the **Modding-OpenMW** *I Heart Vanilla: Director's Cut* foundation, **Morrowind Rebirth** by trancemaster_1988, **Tamriel Rebuilt**, **Project Tamriel**, **Daedra Use Bound Equipment**, **Arrow Stick**, and the OpenMW Lua modding community.

## Support & Custom Modifications

* **Official List Only:** Support is only provided for unmodified installations of **I Heart Rebirth - Director's Cut**.
* **No Support for Added/Removed Mods:** Adding, removing, disabling, or altering any mods, plugins, or load order entries voids support. If you modify the list, you are on your own for troubleshooting.
* **Before Asking for Help:** Make sure you launched vanilla Morrowind once via Steam/GOG so Morrowind.ini exists before running Wabbajack or OpenMW.
## Support My Work

All my mods and tools are completely free with no paywalls. If you'd like to support continued development, leaving a tip on Ko-fi is totally optional.

Thank you for supporting independent modding.

[Buy Me a Skooma](https://ko-fi.com/S6S41BUCJ8)

