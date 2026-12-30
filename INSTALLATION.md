# Installation Guide

[Back to overview](README.md) · [Nexus Mods](NEXUS-MODS.md) · [Nederlandse handleiding](INSTALLATION-NL.md)

This guide describes the SimDistrict manual installation on Windows, without Vortex. It is being written step by step.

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

7. Move the renamed DLL into the Dirt Town installation folder opened in Step 1, directly beside `dirttown.exe`. To move it, use **Ctrl+X**, then **Ctrl+V** in the game folder.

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

---

## References

- [Dirt Town Mod Loader – original Nexus page](https://www.nexusmods.com/dirttown/mods/87)
- [Universal Mod Loader – original Nexus page](https://www.nexusmods.com/dirttown/mods/77)
- [Universal / Native Mod Loader – chainloading documentation](https://github.com/RaresKeY/dirt-town-mods#chainloading-other-versiondll-modloaders--mods)
- [Dirt Town Core Optimizations](https://www.nexusmods.com/dirttown/mods/96)
- [Dirt Town Multiplayer Optimizations](https://www.nexusmods.com/dirttown/mods/97)

## Steam Workshop

See: [Steam Workshop Mods](STEAM-MODS.md).
