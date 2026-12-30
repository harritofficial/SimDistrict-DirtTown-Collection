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

---

## References

- [Dirt Town Mod Loader – original Nexus page](https://www.nexusmods.com/dirttown/mods/87)
- [Universal Mod Loader – original Nexus page](https://www.nexusmods.com/dirttown/mods/77)
- [Universal / Native Mod Loader – chainloading documentation](https://github.com/RaresKeY/dirt-town-mods#chainloading-other-versiondll-modloaders--mods)

## Steam Workshop

See: [Steam Workshop Mods](STEAM-MODS.md).
