# Installation Guide / Installatiehandleiding

[Back to overview / Terug naar overzicht](README.md) · [Nexus Mods](NEXUS-MODS.md)

This guide describes the SimDistrict manual installation on Windows, without Vortex. It is being written step by step.

Deze handleiding beschrijft de handmatige installatie van SimDistrict op Windows, zonder Vortex. De handleiding wordt stap voor stap aangevuld.

- [English](#english)
- [Nederlands](#nederlands)

---

## English

### Step 1 – Open the Dirt Town installation folder

Close Dirt Town before installing or updating a mod loader.

1. Open Steam and go to **Library**.
2. Locate **Dirt Town** and right-click it.
3. Select **Manage** → **Browse local files**.
4. Windows File Explorer will open the folder where Dirt Town is installed.

You should see `dirttown.exe` in this folder. Leave the window open; you will need it again.

### Step 2 – Download Dirt Town Mod Loader

1. Open the original [Dirt Town Mod Loader page on Nexus Mods](https://www.nexusmods.com/dirttown/mods/87).
2. Open the **Files** tab and select the compatible player release of the mod loader, not the SDK.
3. Select **Manual download**.
4. Choose **Slow Download** for the free option (usually a short countdown of around five seconds before the download begins), or **Fast Download** if you have Nexus Mods Premium.
5. Save the ZIP archive in your Downloads folder, Documents folder, or another location you can easily find.
6. Open the folder containing the downloaded archive.

The countdown is the waiting time before the free download begins, not the total download time.

### Step 3 – Prepare and copy the mod loader DLL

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

### Step 4 – Download and extract Universal Mod Loader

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

## Nederlands

### Stap 1 – Open de installatiemap van Dirt Town

Sluit Dirt Town af voordat je een modloader installeert of bijwerkt.

1. Open Steam en ga naar je **Bibliotheek (Library)**.
2. Zoek **Dirt Town** en klik met de rechtermuisknop op het spel.
3. Kies **Beheren (Manage)** → **Lokale bestanden bekijken (Browse local files)**.
4. Windows Verkenner opent de map waarin Dirt Town is geïnstalleerd.

Je ziet hier het bestand `dirttown.exe`. Laat dit venster openstaan, want je hebt deze map straks opnieuw nodig.

### Stap 2 – Download de Dirt Town Mod Loader

1. Open de originele [Dirt Town Mod Loader-pagina op Nexus Mods](https://www.nexusmods.com/dirttown/mods/87).
2. Ga naar **Bestanden (Files)** en kies de spelerversie van de modloader die bij jouw gameversie past, niet de SDK.
3. Klik op **Handmatig downloaden (Manual download)**.
4. Kies **Slow Download** voor de gratis download. Meestal begint deze na ongeveer vijf seconden. Heb je Nexus Mods Premium, dan kun je kiezen voor **Fast Download**.
5. Sla het ZIP-bestand op in je map **Downloads**, **Documenten** of een andere map waar je het gemakkelijk terugvindt.
6. Open de map waarin het gedownloade ZIP-bestand staat.

De vijf seconden zijn de wachttijd voordat de gratis download begint, niet de totale downloadtijd.

### Stap 3 – De modloader voorbereiden en kopiëren

1. Zoek het gedownloade ZIP-bestand `DirtTownModLoader_<versie>.zip`. Het versienummer kan verschillen.
2. Dubbelklik op het ZIP-bestand om het te openen.
3. Zoek het bestand `version.dll`.
4. Selecteer dit bestand en druk op **Ctrl+C** om het te kopiëren.
5. Ga terug naar je map Downloads of een andere tijdelijke map en druk op **Ctrl+V** om het bestand buiten het ZIP-bestand te plakken.
6. Selecteer het gekopieerde bestand, druk op **F2** en hernoem het naar:

   `dt_chainload_version.dll`

7. Verplaats het hernoemde DLL-bestand naar de Dirt Town-installatiemap die je bij stap 1 hebt geopend. Gebruik hiervoor **Ctrl+X** en vervolgens **Ctrl+V** in de gamemap.

Als Windows bestandsextensies verbergt, schakel deze eerst in via **Beeld (View) → Weergeven (Show) → Bestandsnaamextensies (File name extensions)**. Controleer dat de bestandsnaam niet per ongeluk `dt_chainload_version.dll.dll` wordt.

Het bestand moet rechtstreeks naast `dirttown.exe` staan, dus niet in de map `mods`:

```text
Dirt Town/
├── dirttown.exe
└── dt_chainload_version.dll
```

**Belangrijk:** Het hernoemde DLL-bestand is voorbereid voor de chainload-installatie van SimDistrict. Dit is nog geen volledige, zelfstandig werkende modloaderinstallatie. Start het spel nog niet. Maak eerst een reservekopie als er al een DLL met dezelfde naam bestaat.

### Stap 4 – Universal Mod Loader downloaden en uitpakken

1. Open de [Universal Mod Loader-pagina op Nexus Mods](https://www.nexusmods.com/dirttown/mods/77).
2. Ga naar **Bestanden (Files)**, kies het volledige Universal Mod Loader-pakket dat bij jouw gameversie past (niet de runtime-onlyversie) en klik op **Handmatig downloaden (Manual download)**.
3. Download het ZIP-bestand via **Slow Download** of **Fast Download**, zoals beschreven in stap 2.
4. Ga terug naar de Dirt Town-installatiemap die je bij stap 1 hebt geopend.
5. Klik met de rechtermuisknop op een lege plek in Windows Verkenner en kies **Nieuw → Map (New → Folder)**. Geef de map exact deze naam:

   `Universal Mod Loader`

6. Zoek het gedownloade ZIP-bestand, klik erop met de rechtermuisknop en kies **Alles uitpakken... (Extract All...)**.
7. Selecteer de zojuist aangemaakte map `Universal Mod Loader` als bestemming en klik op **Uitpakken (Extract)**. Pak de inhoud van het ZIP-bestand uit; kopieer niet alleen het ZIP-bestand zelf naar deze map.

Je installatiemap ziet er nu als volgt uit:

```text
Dirt Town/
├── dirttown.exe
├── dt_chainload_version.dll
└── Universal Mod Loader/
    └── (uitgepakte bestanden)
```

Laat het spel gesloten totdat de overige installatiestappen zijn voltooid.

---

## References / Bronnen

- [Dirt Town Mod Loader – original Nexus page](https://www.nexusmods.com/dirttown/mods/87)
- [Universal Mod Loader – original Nexus page](https://www.nexusmods.com/dirttown/mods/77)
- [Universal / Native Mod Loader – chainloading documentation](https://github.com/RaresKeY/dirt-town-mods#chainloading-other-versiondll-modloaders--mods)

## Steam Workshop

See / Zie: [Steam Workshop Mods](STEAM-MODS.md).
