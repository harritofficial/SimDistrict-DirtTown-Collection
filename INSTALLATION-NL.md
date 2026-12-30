# Installatiehandleiding

[Terug naar overzicht](README.md) · [Nexus Mods](NEXUS-MODS.md) · [English guide](INSTALLATION.md)

Deze handleiding beschrijft de handmatige installatie van SimDistrict op Windows, zonder Vortex. De handleiding wordt stap voor stap aangevuld.

## Stap 1 – Open de installatiemap van Dirt Town

Sluit Dirt Town af voordat je een modloader installeert of bijwerkt.

1. Open Steam en ga naar je **Bibliotheek (Library)**.
2. Zoek **Dirt Town** en klik met de rechtermuisknop op het spel.
3. Kies **Beheren (Manage)** → **Lokale bestanden bekijken (Browse local files)**.
4. Windows Verkenner opent de map waarin Dirt Town is geïnstalleerd.

Je ziet hier het bestand `dirttown.exe`. Laat dit venster openstaan, want je hebt deze map straks opnieuw nodig.

## Stap 2 – Download de Dirt Town Mod Loader

1. Open de originele [Dirt Town Mod Loader-pagina op Nexus Mods](https://www.nexusmods.com/dirttown/mods/87).
2. Ga naar **Bestanden (Files)** en kies de spelerversie van de modloader die bij jouw gameversie past, niet de SDK.
3. Klik op **Handmatig downloaden (Manual download)**.
4. Kies **Slow Download** voor de gratis download. Meestal begint deze na ongeveer vijf seconden. Heb je Nexus Mods Premium, dan kun je kiezen voor **Fast Download**.
5. Sla het ZIP-bestand op in je map **Downloads**, **Documenten** of een andere map waar je het gemakkelijk terugvindt.
6. Open de map waarin het gedownloade ZIP-bestand staat.

De vijf seconden zijn de wachttijd voordat de gratis download begint, niet de totale downloadtijd.

## Stap 3 – De modloader voorbereiden en kopiëren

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

## Stap 4 – Universal Mod Loader downloaden en uitpakken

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

## Bronnen

- [Dirt Town Mod Loader – originele Nexus-pagina](https://www.nexusmods.com/dirttown/mods/87)
- [Universal Mod Loader – originele Nexus-pagina](https://www.nexusmods.com/dirttown/mods/77)
- [Universal / Native Mod Loader – chainload-documentatie](https://github.com/RaresKeY/dirt-town-mods#chainloading-other-versiondll-modloaders--mods)

## Steam Workshop

Zie: [Steam Workshop Mods](STEAM-MODS.md).
