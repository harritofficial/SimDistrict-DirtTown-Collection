# Installation Guide

[Back to overview](README.md) · [Nexus Mods](NEXUS-MODS.md) · [Nederlandse handleiding](INSTALLATION-NL.md)

This guide describes the SimDistrict manual installation on Windows, without Vortex.

## Step 1 – Open the Dirt Town installation folder

Close Dirt Town before installing or updating a mod loader.

1. Open Steam and go to **Library**.
2. Locate **Dirt Town** and right-click it.
3. Select **Manage** → **Browse local files**.
4. Windows File Explorer will open the folder where Dirt Town is installed.

You should see `dirttown.exe` in this folder. Leave the window open; you will need it again.

## Step 2 – Download Dirt Town Mod Loader

1. Open the original [Dirt Town Mod Loader page on Nexus Mods](https://www.nexusmods.com/dirttown/mods/87).
2. Open the **Files** tab and select the compatible player release of the mod loader, not the SDK.
3. Select **Manual download**.
4. Choose **Slow Download** for the free option (usually a short countdown of around five seconds before the download begins), or **Fast Download** if you have Nexus Mods Premium.
5. Save the ZIP archive in your Downloads folder, Documents folder, or another location you can easily find.
6. Open the folder containing the downloaded archive.

The countdown is the waiting time before the free download begins, not the total download time.

## Step 3 – Prepare and copy the mod loader DLL

1. Locate the downloaded `DirtTownModLoader_<version>.zip` archive. The version number may differ.
2. Double-click the ZIP archive to open it.
3. Locate the file named `version.dll`.
4. Select that file and press **Ctrl+C** to copy it.
5. Return to your Downloads folder (or another temporary folder) and press **Ctrl+V** to paste the file outside the ZIP.
6. Select the copied file, press **F2**, and rename it to:

   `dt_chainload_version.dll`

7. Move the renamed DLL into the Dirt Town installation folder opened in Step 1, directly beside `dirttown.exe`. To move it, use **Ctrl+X**, then **Ctrl+V** in the game folder. Leave any existing `version.dll` in the game folder untouched. Only rename the newly downloaded DLL.

If Windows hides file extensions, enable **View → Show → File name extensions** first. Make sure the final filename is not `dt_chainload_version.dll.dll`.

The DLL must be in the game root, not in the `mods` folder:

```text
Dirt Town/
├── dirttown.exe
└── dt_chainload_version.dll
```

**Important:** The renamed DLL is prepared for the chainload setup used by SimDistrict. It is not a complete standalone loader installation. Do not start the game yet. If a DLL with the same name already exists, back it up before replacing it.

## Step 4 – Download and extract Universal Mod Loader

1. Open the [Universal Mod Loader page on Nexus Mods](https://www.nexusmods.com/dirttown/mods/77).
2. Open **Files**, select the compatible full Universal Mod Loader package (not the runtime-only package), and choose **Manual download**.
3. Download the ZIP archive using **Slow Download** or **Fast Download**, as explained in Step 2.
4. Return to the Dirt Town installation folder opened in Step 1.
5. Right-click an empty area in File Explorer and choose **New → Folder**. Name the folder exactly:

   `Universal Mod Loader`

6. Locate the downloaded ZIP archive and right-click it. Choose **Extract All...**.
7. Select the newly created `Universal Mod Loader` folder as the extraction destination and click **Extract**. Extract the archive contents, rather than copying the unopened ZIP into that folder.

Your installation folder should now look like this:

```text
Dirt Town/
├── dirttown.exe
├── dt_chainload_version.dll
└── Universal Mod Loader/
    └── (extracted files)
```

The game remains closed until the remaining installation steps are complete.

## Step 5 – Download the two optimization mods

Download both mods directly from Nexus Mods:

- [Dirt Town Core Optimizations](https://www.nexusmods.com/dirttown/mods/96)
- [Dirt Town Multiplayer Optimizations & 16-player Co-op](https://www.nexusmods.com/dirttown/mods/97)

1. Open the **Files** tab on each page.
2. Select the release compatible with your game version and choose **Manual download**.
3. Save both ZIP archives in your **Downloads** folder.

**Important:** Leave both ZIP archives intact in Downloads. Do not extract them or move them into the `mods` folder. Universal Mod Loader imports these packages directly.

## Step 6 – Start Universal Mod Loader and import the mods

1. Open the Dirt Town installation folder in Windows File Explorer.
2. Open the `Universal Mod Loader` folder created in Step 4.
3. Double-click **Start Loader** (the launcher file).
4. If Windows displays an **Open File – Security Warning**, check that the file came from the original Nexus package downloaded in Step 4. Click **Run** if you trust the source. Do not disable your security software.
5. In the lower-left corner of the program, click **Import Mod / Pack...**.
6. Navigate to Downloads, select the **Dirt Town Core Optimizations** ZIP archive, and click **Open**.
7. Click **Import Mod / Pack...** again and select the **Dirt Town Multiplayer Optimizations** ZIP archive.
8. Check that both mods are listed and enabled in the mod list on the left.

## Step 7 – Apply the installation to Steam

1. Under **Steam installation**, check that **Steam game** points to your Dirt Town installation folder. Use **Browse** if you need to select the correct folder.
2. Click **Apply to Steam** in the lower-right corner. Importing the mods alone is not enough.
3. Wait for the process to finish and review **Status** and the **Deployment Log**.

The status may differ depending on your game version. The screenshot below shows an example of the SimDistrict installation, including `Host installed` and `dt_chainload_version.dll · Preserved · Configured`. The message `Runtime activation unverified` means activation in the running game has not yet been confirmed. If your build number differs, check compatibility on the original mod pages before proceeding. Do not force installation on an unsupported build.

![Universal Mod Loader example after importing and applying the mods](images/universal-mod-loader.webp)

The example also lists a previously imported **Community Mod Loader**. The number of entries and version numbers may therefore differ from your installation. Do not reimport the mod loader simply to match the number of entries.

For multiplayer, the host and other players should use the same game build and matching compatible versions of the optimization mods. Support for 9–16 players is experimental.

Keep the game closed until the remaining installation steps are complete.

## Step 8 – Configure chainloading

1. Close Universal Mod Loader. The desktop program does not need to remain open while playing. Keep Dirt Town closed for now.
2. From the `Universal Mod Loader` folder, go up one level to the main Dirt Town installation folder.
3. Locate `dt_mods.toml`. If Windows hides file extensions, it may appear as `dt_mods` with the file type **TOML Source File**.
4. Make a backup of this file. Right-click the original and choose **Open with → Notepad**.
5. Edit the existing `[chainload]` and `[ui]` sections so that they contain the following settings:

```toml
[chainload]
"dt_chainload_community-modloader.dll" = false
"dt_chainload_version.dll" = true

[ui]
suppress_trust_warning = true
```

Preserve other sections and any other settings you want to keep. Do not create duplicate `[chainload]` or `[ui]` sections. In this SimDistrict configuration, only one copy of the same Dirt Town Mod Loader should be active.

The `suppress_trust_warning = true` setting is SimDistrict's choice to suppress the trust warning. Use it only with the trusted, verified DLLs in this setup; it is not a security check. Omit the setting or use `false` if you want to retain the warning. Support for this particular UI setting may vary between loader versions.

6. Press **Ctrl+S** to save the file, then close Notepad. Ensure the extension is still `.toml`, not `.txt`.

### Verify the DLL files

Applying the installation may have changed the previously prepared chainload DLL. Check the files in the main Dirt Town folder.

- `version.dll` — leave the existing file in the game folder unchanged. Do not rename or overwrite it manually.
- `dt_chainload_version.dll` — the renamed original Dirt Town Mod Loader file from Step 3.

If `dt_chainload_version.dll` is missing or no longer matches the intended version, copy the original renamed file from Downloads again. If it is no longer there, extract `version.dll` from the ZIP downloaded in Step 2 and rename it as described in Step 3. Back up the existing file before replacing it.

The main game folder should now contain at least the following relevant files:

```text
Dirt Town/
├── dirttown.exe
├── version.dll
├── dt_chainload_version.dll
├── dt_mods.toml
└── Universal Mod Loader/
```

Any existing `dt_chainload_community-modloader.dll` may remain, but is disabled in this configuration. If you use **Apply to Steam** again later, recheck the configuration and DLL files.

## Step 9 – Final checks and install the remaining mods

1. Start Dirt Town through Steam and verify that the mod loaders are active on the title screen. Check Core Optimizations and Multiplayer Optimizations in **UNIVERSAL MODS** (or **MODS** on older builds). The presence of files alone does not confirm that a mod is running.
2. If you encounter problems, check `dt_mod_loader.log` in the game root and, if present, `mods/modloader.log`. Resolve errors before continuing. Core Optimizations requires a CPU with AVX2 support.
3. Preferably test both loaders and the optimization mods in a separate save first. Back up existing saves before adding more mods.
4. Close the game and visit the [Nexus Mods list](NEXUS-MODS.md) to download the remaining SimDistrict mods. Follow each author's installation instructions and check the supported game version and dependencies. Not every mod uses the same installation method.
5. For Steam Workshop mods, see the [Steam Mods list](STEAM-MODS.md).
6. Restart Dirt Town and check that the additional mods load without errors.

### Multiplayer and performance

Multiplayer Optimizations can increase the co-op limit to 16 players. Sessions with 9–16 players are experimental. The host and other players should use the same game build and matching versions of the required mods. Core Optimizations 0.5.0 and newer already includes Tow-Chain Optimization; do not install the standalone optimization alongside it.

The optimization mods reduce CPU and GPU overhead. Actual performance depends on hardware, game build, world and mods. With the complete SimDistrict mod collection installed, you can place 200 vehicles or more in your world, as confirmed by the collection maintainer in their own setup. This requires the full collection, not just the two optimization mods.

Good luck and enjoy the SimDistrict mod collection!

## Using additional mods

After completing the base installation, you can build your own mod collection or use the SimDistrict mods. If you do not have a Nexus Mods account yet, create a free account at [Nexus Mods](https://www.nexusmods.com/).

Open the main Dirt Town installation folder and then the `mods` folder. Download the mods you want from the [Nexus Mods list](NEXUS-MODS.md) or find your own. Place mods intended for this folder in `Dirt Town/mods/`, following each author's instructions. Some mods should remain ZIP archives, while others need to be extracted or follow separate instructions.

Install Steam Workshop mods separately through Steam. Keep in mind that game updates can change mod compatibility.

## Extra tip – More money without mods (optional)

Would you rather work on large construction projects without constantly worrying about the economy? You can manually change your own balance without installing an extra mod or program. This is a form of cheating and is entirely optional.

1. Close Dirt Town completely.
2. Press **Windows + R**.
3. Enter `%APPDATA%\Dirt Town` and press Enter.
4. Open the folder containing your numeric account ID.
5. Open the `player` folder.
6. Locate `owned.toml` (it may appear as `owned` if file extensions are hidden) and make a backup.
7. Open the original file in Notepad.
8. Locate the `credits` setting. In the SimDistrict installation it is on line 5, but the line number may differ. Replace only the amount after the equals sign, for example:

   ```toml
   credits = 100000000
   ```

9. Save the file with **Ctrl+S** and restart Dirt Town.

This example sets your balance to $100,000,000.

**Important: never use commas in the `credits` value.** Write numbers without thousands separators, and use a period (`.`) for decimals.

- Correct: `credits = 273492.82`
- Incorrect: `credits = 273492,82`
- Incorrect: `credits = 273.492,82`
- Incorrect: `credits = 273,492.82`

**Note:** this changes your existing player-profile balance, not just the balance of a single playable world. Use it at your own discretion for personal sandbox gameplay. In multiplayer, respect the agreements you have with other players.

The SimDistrict maintainer has confirmed this method and the `credits` field in their own installation. See also the [Steam Community discussion about changing your balance](https://steamcommunity.com/app/5275590/discussions/0/568179071588162939/).

---

## References

- [Dirt Town Mod Loader – original Nexus page](https://www.nexusmods.com/dirttown/mods/87)
- [Universal Mod Loader – original Nexus page](https://www.nexusmods.com/dirttown/mods/77)
- [Universal / Native Mod Loader – chainloading documentation](https://github.com/RaresKeY/dirt-town-mods#chainloading-other-versiondll-modloaders--mods)
- [Dirt Town Core Optimizations](https://www.nexusmods.com/dirttown/mods/96)
- [Dirt Town Multiplayer Optimizations](https://www.nexusmods.com/dirttown/mods/97)

## Steam Workshop

See: [Steam Workshop Mods](STEAM-MODS.md).
