# I Heart Rebirth: Director's Cut (OpenMW 0.50)

A lean, vanilla-faithful **OpenMW 0.50.0** Wabbajack modlist uniting **I Heart Vanilla: Director's Cut**, **Morrowind Rebirth**, **Tamriel Rebuilt**, **Project Tamriel**, and my custom **Precision & Momentum** true 3D combat overhaul.

## Key Features
- **True 3D Physical Combat:** Includes [Precision & Momentum](https://nexusmods.com) (physical weapon swing arcs, limb/armor weakpoints, momentum strikes, arrow deflection) paired with **OpenMW Impact Effects**, **ReAnimation v3** keyframes, and **Better Bars**.
- **Morrowind Rebirth + Mainland Expansions:** Pairs *Morrowind Rebirth* on Vvardenfell with *Tamriel Rebuilt*, *Project Cyrodiil*, and *Skyrim: Home of the Nords*, bridged by the pure OpenMW Lua [TR & Morrowind Rebirth Patch Hub](https://nexusmods.com) and a custom delta_plugin merge.
- **Vanilla-Faithful Visuals & QoL:** Built on Modding-OpenMW's *I Heart Vanilla: Director's Cut* with **MET**, **MOP**, **Project Atlas**, **Glow in the Dahrk**, **Enhanced Water for OpenMW**, **Skies .IV (Vanilla Textures)**, **Vapourmist**, **QuickLoot**, **Quest Log Menu**, **Right Click Menu Exit**, and **Maxar's Dynamic Footsteps**.

## Complete Installation Guide

### Step 1: Prepare Morrowind & OpenMW 0.50.0
1. Install a clean English copy of **The Elder Scrolls III: Morrowind GOTY** (Steam or GOG) outside Program Files (e.g., C:\Games\Morrowind).
2. Launch vanilla Morrowind once to the main menu to generate registry entries, then exit.
3. Download and extract **OpenMW 0.50.0** (stable release) into its own folder (e.g., C:\Games\OpenMW 0.50.0).

### Step 2: Install the Modlist via Wabbajack
1. Download the latest .wabbajack file from the **Releases** section of this repository.
2. Open **Wabbajack.exe**, click **Install From Disk**, and select the downloaded .wabbajack file.
3. Set **Modlist Installation Location** to a clean folder (e.g., C:\Modlists\IHeartRebirth) and **Resource Download Location** to a separate downloads folder.
4. Click **Start** and wait for Wabbajack to download and assemble all mods (Nexus Premium automates downloads; free accounts click through prompts).

### Step 3: Sync Load Order to OpenMW
1. Inside your newly installed modlist folder, launch **ModOrganizer.exe**.
2. Make sure the **I Heart Rebirth** profile is selected at the top-left.
3. Click the **Tools** (puzzle piece) icon at the top toolbar -> select **Export to OpenMW** -> point it at your openmw.cfg and click **Export**.

### Step 4: Configure OpenMW Launcher (Important!)
1. Open **openmw-launcher.exe** from your OpenMW 0.50.0 folder.
2. Go to **Data Files -> Archive Files** and verify that **Morrowind.bsa**, **Tribunal.bsa**, **Bloodmoon.bsa**, **TR_Data.bsa**, and **PT_Data.bsa** are all checked.
3. Go to **Graphics / Video** and enable **Water Shader** and **Refraction** (required for *Enhanced Water for OpenMW*), and set your resolution and view distance.
4. Go to **Advanced -> Interface** and ensure **Use TrueType fonts** is enabled (bitmap fonts disabled).

### Step 5: Launch & In-Game Settings
1. Click **Play** in OpenMW Launcher and start a **New Game**.
2. Press **F2** in-game and open **Options -> Scripts** to customize **Precision & Momentum** (#61183), **QuickLoot**, **Better Bars**, and **Vapourmist** to your liking.

## Credits
- **Modding-OpenMW.com** — *I Heart Vanilla: Director's Cut* baseline
- **trancemaster_1988** — *Morrowind Rebirth*
- **Tamriel Rebuilt & Project Tamriel Teams** — *Tamriel Rebuilt*, *Project Cyrodiil*, *Skyrim: Home of the Nords*, *Tamriel_Data*
- **muahwii** — *Precision & Momentum* (#61183) & *TR & Morrowind Rebirth OpenMW Lua Patch Hub* (#61426)