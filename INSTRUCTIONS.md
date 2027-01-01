# Installation & Update Guide

## 1. Prerequisites
- **Morrowind GOTY (English):** Clean Steam or GOG install. Launch via Steam/GOG once, open **Options**, and exit so Morrowind.ini exists.
- **OpenMW 0.51.0+:** Install OpenMW 0.51.0 or newer and run the setup wizard once pointing to your vanilla Data Files folder.
- **Wabbajack:** Latest Wabbajack desktop client.

## 2. Fresh Install
1. Open Wabbajack and pick **I Heart Rebirth: Director's Cut (OpenMW)** (check **Unofficial Lists**) or click **Install From Disk** with I Heart Rebirth.wabbajack.
2. Choose an empty install folder outside Program Files (e.g. D:\Modlists\IHeartRebirth) and a downloads folder.
3. Click **Install** and let Wabbajack finish.

## 3. Updating from an Older Version
1. Open Wabbajack and select the new release.
2. Point **Installation Location** to your existing IHeartRebirth folder and **Download Location** to your existing downloads folder.
3. Enable **Overwrite Installation** and click **Install**. Your saves in Documents\My Games\OpenMW\saves stay intact.

## 4. First-Time Setup & Launching
- Open your MO2 subfolder and run **Install_to_OpenMW.bat** once. It remaps paths and copies openmw.cfg, settings.cfg, and the pre-baked 
avmesh.db cache into Documents\My Games\OpenMW.
- For all later sessions, run **Launch_OpenMW.bat** (or launch **OpenMW** inside ModOrganizer.exe).

## 5. In-Game Settings & Rules
- Press **F2** -> **Options** -> **Scripts** in-game to tweak Lua mods (**Precision & Momentum 3.0**, **AURA**, **QuickLoot**, **Impact Effects**, **Dynamic Actors**, and **TR/Rebirth** bridges).
- **Do not re-sort plugins** or add/remove mods. Modified installs are unsupported.