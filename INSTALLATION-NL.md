# Installatiehandleiding

[Terug naar overzicht](README.md) · [Nexus Mods](NEXUS-MODS.md) · [English guide](INSTALLATION.md)

Deze handleiding beschrijft de handmatige installatie van SimDistrict op Windows, zonder Vortex.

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

7. Verplaats het hernoemde DLL-bestand naar de Dirt Town-installatiemap die je bij stap 1 hebt geopend. Gebruik hiervoor **Ctrl+X** en vervolgens **Ctrl+V** in de gamemap. Laat een eventueel bestaand `version.dll`-bestand in de gamemap ongemoeid. Hernoem uitsluitend het nieuw gedownloade DLL-bestand.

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

## Stap 5 – Download de twee optimalisatiemods

Download beide mods rechtstreeks via Nexus Mods:

- [Dirt Town Core Optimizations](https://www.nexusmods.com/dirttown/mods/96)
- [Dirt Town Multiplayer Optimizations & 16-player Co-op](https://www.nexusmods.com/dirttown/mods/97)

1. Ga op beide pagina's naar **Bestanden (Files)**.
2. Kies de versie die geschikt is voor jouw gameversie en klik op **Handmatig downloaden (Manual download)**.
3. Sla beide ZIP-bestanden op in je map **Downloads**.

**Belangrijk:** Laat beide ZIP-bestanden intact in de map Downloads staan. Pak ze niet uit en verplaats ze niet naar de map `mods`. Universal Mod Loader importeert deze pakketten rechtstreeks.

## Stap 6 – Start Universal Mod Loader en importeer de mods

1. Open in Windows Verkenner de Dirt Town-installatiemap.
2. Open de map `Universal Mod Loader` die je bij stap 4 hebt aangemaakt.
3. Dubbelklik op **Start Loader** (de opstartfile).
4. Verschijnt de Windows-melding **Open File – Security Warning (Bestand openen – Beveiligingswaarschuwing)**? Controleer of je het bestand uit het oorspronkelijke Nexus-pakket van stap 4 hebt gehaald. Klik dan, als je de bron vertrouwt, op **Uitvoeren (Run)**. Schakel je beveiligingssoftware niet uit.
5. Linksonder in het geopende programma klik je op **Import Mod / Pack...**.
6. Ga naar je map Downloads, selecteer het ZIP-bestand van **Dirt Town Core Optimizations** en klik op **Openen (Open)**.
7. Klik opnieuw op **Import Mod / Pack...** en selecteer het ZIP-bestand van **Dirt Town Multiplayer Optimizations**.
8. Controleer in de modlijst links of beide mods zijn geïmporteerd en aangevinkt.

## Stap 7 – Pas de installatie toe op Steam

1. Controleer onder **Steam installation** bij **Steam game** of het pad naar jouw Dirt Town-installatie correct is. Gebruik indien nodig **Browse** om de juiste map te selecteren.
2. Klik rechtsonder op **Apply to Steam**. Alleen importeren is niet voldoende.
3. Wacht tot het toepassen voltooid is en controleer onder **Status** en **Deployment Log** het resultaat.

De status kan per gameversie verschillen. De onderstaande schermafbeelding is een voorbeeld van de SimDistrict-installatie. Hier staan onder andere `Host installed` en `dt_chainload_version.dll · Preserved · Configured`. De melding `Runtime activation unverified` betekent dat activering in de draaiende game nog niet is bevestigd. Bij een afwijkend buildnummer controleer je de compatibiliteit op de oorspronkelijke modpagina's voordat je verdergaat. Forceer geen installatie op een niet-ondersteunde build.

![Voorbeeld van Universal Mod Loader na het importeren en toepassen](images/universal-mod-loader.webp)

In het voorbeeld staat ook een eerder geïmporteerde **Community Mod Loader** in de lijst. Het aantal vermeldingen en de versienummers kunnen daarom afwijken van jouw installatie. Importeer de modloader niet opnieuw alleen om hetzelfde aantal te krijgen.

Voor multiplayer moeten de host en de andere spelers dezelfde gamebuild en compatibele, overeenkomende versies van de optimalisatiemods gebruiken. Ondersteuning voor 9–16 spelers is experimenteel.

Laat het spel gesloten totdat de overige installatiestappen zijn voltooid.

## Stap 8 – Chainload-configuratie aanpassen

1. Sluit Universal Mod Loader af. Het programma hoeft niet geopend te blijven tijdens het spelen. Laat Dirt Town vooralsnog gesloten.
2. Ga vanuit de map `Universal Mod Loader` één map omhoog naar de hoofdmap van Dirt Town.
3. Zoek het bestand `dt_mods.toml`. Als Windows bestandsextensies verbergt, zie je mogelijk alleen `dt_mods` met als bestandstype **TOML Source File**.
4. Maak een reservekopie van dit bestand. Klik vervolgens met de rechtermuisknop op het origineel en kies **Openen met (Open with) → Kladblok (Notepad)**.
5. Pas de bestaande secties `[chainload]` en `[ui]` aan zodat de volgende instellingen erin staan:

```toml
[chainload]
"dt_chainload_community-modloader.dll" = false
"dt_chainload_version.dll" = true

[ui]
suppress_trust_warning = true
```

Laat andere secties en eventuele andere gewenste instellingen intact. Voeg geen tweede `[chainload]`- of `[ui]`-sectie toe. Voor deze SimDistrict-configuratie mag slechts één kopie van dezelfde Dirt Town Mod Loader actief zijn.

De instelling `suppress_trust_warning = true` is de keuze van SimDistrict om de trustwaarschuwing te onderdrukken. Gebruik deze uitsluitend voor de vertrouwde, gecontroleerde DLL's in deze installatie; dit is geen veiligheidscontrole. Laat de instelling weg of gebruik `false` als je de waarschuwing wilt behouden. De precieze ondersteuning van deze UI-instelling kan per loaderversie verschillen.

6. Druk op **Ctrl+S** om het bestand op te slaan. Sluit Kladblok af. Controleer dat de extensie `.toml` is gebleven en niet `.txt` is geworden.

### Controleer de DLL-bestanden

Door het toepassen van de installatie kan de eerder voorbereide chainload-DLL gewijzigd zijn. Controleer daarom de bestanden in de hoofdmap van Dirt Town.

- `version.dll` — laat het bestaande bestand in de gamemap ongemoeid. Hernoem of overschrijf dit bestand niet handmatig.
- `dt_chainload_version.dll` — het hernoemde oorspronkelijke bestand uit Dirt Town Mod Loader (stap 3).

Als `dt_chainload_version.dll` ontbreekt of niet meer overeenkomt met de bedoelde versie, kopieer dan het originele, hernoemde bestand opnieuw vanuit Downloads. Als je het daar niet meer hebt, haal `version.dll` opnieuw uit het ZIP-bestand van stap 2 en hernoem het zoals in stap 3. Maak voor het vervangen een reservekopie van het bestaande bestand.

De hoofdmap bevat nu minimaal de volgende relevante bestanden:

```text
Dirt Town/
├── dirttown.exe
├── version.dll
├── dt_chainload_version.dll
├── dt_mods.toml
└── Universal Mod Loader/
```

De eventuele `dt_chainload_community-modloader.dll` mag aanwezig blijven, maar is in deze configuratie uitgeschakeld. Als je later opnieuw **Apply to Steam** gebruikt, controleer dan opnieuw de configuratie en de DLL-bestanden.

## Stap 9 – Eindcontrole en overige mods installeren

1. Start Dirt Town via Steam en controleer in het hoofdmenu of de modloaders actief zijn. Controleer ook Core Optimizations en Multiplayer Optimizations in **UNIVERSAL MODS** (of **MODS** op oudere builds). De aanwezigheid van bestanden alleen is geen bewijs dat een mod draait.
2. Controleer bij problemen `dt_mod_loader.log` in de hoofdmap en, indien aanwezig, `mods/modloader.log`. Los fouten op voordat je verdergaat. Core Optimizations vereist een processor met AVX2-ondersteuning.
3. Test bij voorkeur eerst in een aparte savegame of beide loaders en de optimalisaties werken. Maak een reservekopie van bestaande saves voordat je extra mods installeert.
4. Sluit het spel af en ga naar de [Nexus Mods-lijst](NEXUS-MODS.md) om de overige SimDistrict-mods te downloaden. Volg per mod de installatie-instructies en controleer de vereiste gameversie en afhankelijkheden. Niet iedere mod gebruikt dezelfde installatiemethode.
5. Voor Steam Workshop-mods gebruik je de [Steam Mods-lijst](STEAM-MODS.md).
6. Start het spel opnieuw en controleer of de toegevoegde mods zonder fouten worden geladen.

### Multiplayer en prestaties

Met Multiplayer Optimizations kan de co-op-limiet oplopen tot 16 spelers. Sessies met 9–16 spelers zijn experimenteel. Gebruik dezelfde gamebuild en overeenkomende versies van de vereiste mods op de host en bij de andere spelers. Core Optimizations vanaf 0.5.0 bevat al Tow-Chain Optimization; installeer deze losse optimalisatie niet daarnaast.

De optimalisaties verminderen de belasting van de CPU en GPU. De werkelijke prestaties zijn afhankelijk van hardware, gamebuild, wereld en mods. Wanneer je de volledige SimDistrict-modcollectie hebt geïnstalleerd, kun je 200 of meer voertuigen in je wereld plaatsen. Dit is door de beheerder van de collectie bevestigd in zijn eigen installatie. Hiervoor is de volledige collectie nodig, niet alleen de twee optimalisatiemods.

Veel succes en plezier met de SimDistrict-modcollectie!

## Aanvullende mods gebruiken

Na de basisinstallatie kun je je eigen modcollectie samenstellen of de mods van SimDistrict gebruiken. Heb je nog geen Nexus Mods-account? Maak dan eerst een gratis account aan op [Nexus Mods](https://www.nexusmods.com/).

Open de hoofdmap van Dirt Town en vervolgens de map `mods`. Download de gewenste mods uit de [Nexus Mods-lijst](NEXUS-MODS.md) of zoek zelf naar andere mods. Plaats de mods die voor deze modmap bedoeld zijn volgens de instructies van de maker in `Dirt Town/mods/`. Sommige mods moeten als ZIP-bestand blijven staan, andere moeten worden uitgepakt of hebben aparte instructies.

Steam Workshop-mods installeer je afzonderlijk via Steam. Houd er rekening mee dat game-updates de compatibiliteit van mods kunnen veranderen.

## Extra tip – Meer geld zonder mods (optioneel)

Wil je grote bouwprojecten uitvoeren zonder je voortdurend zorgen te maken over de economie? Je kunt je eigen saldo handmatig aanpassen, zonder een extra mod of programma. Dit is een vorm van cheaten en is geheel optioneel.

1. Sluit Dirt Town volledig af.
2. Druk op **Windows + R**.
3. Typ `%APPDATA%\Dirt Town` en druk op Enter.
4. Open de map met jouw numerieke accountnummer.
5. Open de map `player`.
6. Zoek `owned.toml` (mogelijk weergegeven als `owned` wanneer bestandsextensies verborgen zijn) en maak een reservekopie.
7. Open het originele bestand met Kladblok.
8. Zoek de instelling `credits`. In de SimDistrict-installatie staat deze op regel 5, maar het regelnummer kan verschillen. Vervang uitsluitend het bedrag achter het gelijkteken, bijvoorbeeld:

   ```toml
   credits = 100000000
   ```

9. Sla het bestand op met **Ctrl+S** en start Dirt Town opnieuw.

Dit voorbeeld stelt het saldo in op $100.000.000.

**Belangrijk: gebruik nooit komma's in de waarde van `credits`.** Schrijf bedragen zonder duizendtalscheidingstekens en gebruik een punt (`.`) als decimaalteken.

- Correct: `credits = 273492.82`
- Onjuist: `credits = 273492,82`
- Onjuist: `credits = 273.492,82`
- Onjuist: `credits = 273,492.82`

**Let op:** dit wijzigt het bestaande saldo van je spelersprofiel, niet alleen dat van één speelwereld. Gebruik dit naar eigen voorkeur voor je eigen sandboxgameplay. Houd bij multiplayer rekening met de afspraken met andere spelers.

Deze methode en het veld `credits` zijn door de beheerder van SimDistrict in zijn eigen installatie bevestigd. Zie ook de [Steam Community-discussie over het aanpassen van het saldo](https://steamcommunity.com/app/5275590/discussions/0/568179071588162939/).

---

## Bronnen

- [Dirt Town Mod Loader – originele Nexus-pagina](https://www.nexusmods.com/dirttown/mods/87)
- [Universal Mod Loader – originele Nexus-pagina](https://www.nexusmods.com/dirttown/mods/77)
- [Universal / Native Mod Loader – chainload-documentatie](https://github.com/RaresKeY/dirt-town-mods#chainloading-other-versiondll-modloaders--mods)
- [Dirt Town Core Optimizations](https://www.nexusmods.com/dirttown/mods/96)
- [Dirt Town Multiplayer Optimizations](https://www.nexusmods.com/dirttown/mods/97)

## Steam Workshop

Zie: [Steam Workshop Mods](STEAM-MODS.md).
