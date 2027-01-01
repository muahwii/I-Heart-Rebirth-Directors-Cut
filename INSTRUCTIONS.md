# Installation, Update & Troubleshooting Guide

> **Back to Overview & Changelog:** [README.md](README.md)

This guide covers everything needed to install **I Heart Rebirth - Director's Cut**, update an existing setup safely, configure in-game Lua scripts, and fix common setup issues on **OpenMW 0.51.0+**.

---

## 1. Prerequisites (Do These First)

1. **The Elder Scrolls III: Morrowind (GOTY Edition - English)**
   - Install a clean, unmodified copy via **Steam** or **GOG**.
   - **Required Step:** Launch vanilla Morrowind once through Steam or GOG, click **Options** on the launcher, close the options window, and exit. This creates `Morrowind.ini` and registers your game path in Windows so Wabbajack does not fail with a missing game error.
2. **OpenMW 0.51.0 (or newer)**
   - Install **OpenMW 0.51.0+** on any drive.
   - Run the **OpenMW Installation Wizard** once and point it to your clean vanilla Morrowind `Data Files` folder so OpenMW creates its initial `Documents\My Games\OpenMW` directory.
3. **Wabbajack**
   - Download and extract the latest **Wabbajack** desktop client outside of `Program Files` or `Downloads` (for example, `C:\Wabbajack`).

---

## 2. Fresh Installation

1. Open **Wabbajack**.
2. In the modlist gallery, enable the **Unofficial Lists** checkbox and select **I Heart Rebirth - Director's Cut (OpenMW)**—or click **Install From Disk** and browse to `I Heart Rebirth.wabbajack`.
3. Set your **Installation Location** to an empty folder outside `Program Files` (for example, `C:\Modlists\IHeartRebirth` or `D:\Modlists\IHeartRebirth`).
4. Set your **Download Location** to a folder where Wabbajack can store downloaded mod archives (this folder can be shared with other Wabbajack lists).
5. Click **Install** and wait for Wabbajack to finish downloading and building the modlist.

---

## 3. First-Time Sync & Launching the Game

1. Open your modlist install folder (or its `MO2` subfolder, depending on your install layout) and locate **`Install_to_OpenMW.bat`**.
2. Double-click **`Install_to_OpenMW.bat`** once. This script automatically:
   - Detects your OpenMW 0.51.0+ installation across drives.
   - Remaps all mod paths to match your chosen install folder.
   - Syncs `openmw.cfg`, `settings.cfg`, and the pre-baked 428,469-tile `navmesh.db` cache into `Documents\My Games\OpenMW\`.
3. **Launching Future Sessions:**
   - **Direct Launch (Recommended):** Double-click **`Launch_OpenMW.bat`** whenever you want to play.
   - **Mod Organizer 2:** Run **`ModOrganizer.exe`**, select **OpenMW** in the top-right dropdown, and click **Run** (this triggers `Launch_OpenMW.bat` automatically).
4. **Optional Disk Space Cleanup:** Once Wabbajack finishes installing and the game launches cleanly, you may delete your Wabbajack `downloads` folder (~11 GB) to free up disk space without affecting your playable setup.

---

## 4. Updating to a Newer Version

Because this modlist is updated frequently with compatibility fixes and polish, **routine updates are safe to install mid-playthrough** on existing saves. Only major landmass updates from *Tamriel Rebuilt* or *Project Tamriel* require starting a new character.

1. Open **Wabbajack** and select the updated **I Heart Rebirth - Director's Cut** release.
2. Point **Installation Location** to your existing `IHeartRebirth` folder.
3. Point **Download Location** to your existing downloads folder so Wabbajack only downloads changed files.
4. Enable **Overwrite Installation** and click **Install**.
5. Once Wabbajack finishes, run **`Install_to_OpenMW.bat`** again to sync the updated configs and `navmesh.db` cache. Your saves in `Documents\My Games\OpenMW\saves` remain untouched.

---

## 5. In-Game Settings & Support Rules

* **Customizing Lua Mods:** **Options** -> **Scripts** on the main menu or in-game to adjust settings for **Precision & Momentum 3.0**, **AURA**, **ReAnimation v3**, **QuickLoot**, **Impact Effects**, **Dynamic Actors**, and the **Tamriel Rebuilt & Morrowind Rebirth** compatibility patches.
* **Do Not Re-Sort Plugins:** Leave the plugin and `.omwscripts` load order exactly as configured (with `delta-merged.omwaddon` at the bottom). Changing the order will break compatibility between *Morrowind Rebirth* and the mainland provinces.
* **Unmodified Support Only:** Support is provided strictly for unmodified installations. Adding, removing, or disabling mods voids support.

---

## 6. Troubleshooting Common Issues

* **Wabbajack says `Morrowind.ini` or game install is missing:** Launch vanilla Morrowind once through Steam or GOG, click **Options**, close it, and restart Wabbajack.
* **Missing textures, meshes, or vanilla assets in-game:** Re-run **`Install_to_OpenMW.bat`** so your `openmw.cfg` paths update to your current install folder.
* **Stuttering when entering cities or new exterior regions:** Confirm `navmesh.db` was copied into `Documents\My Games\OpenMW\` by running **`Install_to_OpenMW.bat`** rather than launching `openmw.exe` directly without syncing first.
* **Lua scripts missing from the F2 menu:** Verify you are running **OpenMW 0.51.0 or newer** (older versions such as 0.48 or 0.49 do not support all `.omwscripts` features used in this list).

---

## 7. Post-Install Verification Checklist

Before starting a full playthrough, run these three quick checks to confirm everything synced properly:

1. **Plugin Count:** Open the OpenMW Launcher and confirm **66 plugins / .omwscripts** are enabled with delta-merged.omwaddon at the bottom.
2. **In-Game Lua Scripts:** Start a new game or load a save, press **F2** -> **Options** -> **Scripts**, and confirm **Precision & Momentum 3.0** and the **TR & Morrowind Rebirth** patches appear in the list.
3. **Mainland Travel:** Speak to a shipmaster or caravaner in Seyda Neen or Vivec to verify travel routes between Vvardenfell and *Tamriel Rebuilt* appear in their destination list.
