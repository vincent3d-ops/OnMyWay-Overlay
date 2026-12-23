# OnMyWay Overlay — Kompakt 11

Optional Windows companion for [OnMyWay on CurseForge](https://www.curseforge.com/wow/addons/onmyway-lfg-player-locations-travel-time). Shows Armory GearScore/iLvl for visible Group Finder applicants and GearScore beside visible guild members, including offline members shown in the roster. Other players do not need this app. Travel estimates and filters work without it.

## Download

Download **OnMyWay-Overlay-Kompakt11-Windows.zip** from [Releases](https://github.com/vincent3d-ops/OnMyWay-Overlay/releases), extract it and start **OnMyWayOverlay.exe**. The ZIP includes the complete English/German guide and privacy details. Source and SHA-256 checksums are provided with the release.

Requirements: Windows, .NET Framework 4.8, OnMyWay 1.15.0 or later, and WoW Forever in windowed/borderless mode. The app supports English & German. Choose Auto / Automatisch, Deutsch or English in the top-right dropdown; the selection applies immediately and stays saved. Automatic mode follows the Windows display language: German on German Windows, English otherwise. No installer or administrator access is required. The executable is unsigned; keep Windows security protections enabled.

## Language selection — English & German

Choose **Auto / Automatisch**, **Deutsch**, or **English** at the top-right. API credentials, region and offsets are retained. The companion language is independent of the WoW/addon language.

## Setup

1. Install/update OnMyWay and enter `/reload` once in WoW.
2. Open [Battle.net API Access](https://develop.battle.net/access/clients), sign in and create a personal API client named **OnMyWay Overlay**. This uses the client-credentials flow; a redirect login is not used. If no service URL exists, use the corresponding form option. Describe Intended Use as: **A local Windows companion for my WoW Forever Group Finder that reads publicly available character equipment from the Blizzard API and calculates GearScore.**
3. Enter your own **Client-ID** and **Client-Secret** in the app. Never share them or enter your Battle.net password in this app.
4. Select your region (normally **eu**) and click **Speichern & prüfen** (Save & check).
5. After confirmation click **Overlay starten** (Start overlay), switch back to WoW and open Group Finder or the guild member list. Visible players are processed automatically. Scroll to load more guild members; enable offline members in the game if desired.
6. **Overlay stoppen** hides the overlay and switches off the tiny data strip. **Beenden** exits. X/Y adjust offsets; **Vorschau** shows sample data.

Only one app instance should run. Keep WoW in the foreground. Manual strip toggles: `/omw overlay an` and `/omw overlay aus`.

## Privacy and score details

The optional app decodes visible character names from a small optical data strip at the top-right game edge. Normal screen capture is 272x80 pixels; an old-format fallback reads 512x64 at the bottom-left. No screenshots, chat or guild notes are uploaded. Decoded character names and region are sent to Blizzard profile/equipment endpoints at `{region}.api.blizzard.com`. Item IDs may be sent to `nether.wowhead.com/forever/tooltip/item/{id}?locale=0` to fill missing metadata. Credentials are sent only to `https://oauth.battle.net/token` over HTTPS.

Settings/caches stay in `%LOCALAPPDATA%\OnMyWayOverlay`; the Client Secret is encrypted for your Windows account using DPAPI. Do not share that folder. There is no telemetry, updater or Windows autostart. Start/stop briefly activates WoW and sends Ctrl+Alt+Shift+F11/F12 to toggle the strip.

Scores reflect the latest available Armory equipment, not live inspection. Missing public profiles/equipment are not treated as zero. Classic GearScore slot weighting includes Hunter adjustments. iLvl is the rounded-down mean of equipped item levels excluding shirt, tabard and ammunition; it can differ from the native game statistic. Scoring calculations are unchanged in Kompakt 11.

## Deutsch

Oben rechts **Auto / Automatisch**, **Deutsch** oder **English** auswählen. Die Änderung wirkt sofort und bleibt gespeichert. Bei Automatisch verwendet deutsches Windows Deutsch, sonst Englisch. API-Daten, Region und Position bleiben erhalten.


ZIP unter Releases herunterladen, entpacken und EXE starten. OnMyWay ab 1.15.0 installieren und einmal `/reload` eingeben. Eigenen API-Client bei Battle.net anlegen und persönliche Client-ID/Client-Secret in der App eintragen. Region wählen, **Speichern & prüfen**, anschließend **Overlay starten**. Zu WoW wechseln und Gruppensuche oder Gildenmitgliederliste öffnen. Beim Scrollen werden weitere sichtbare Namen abgefragt. **Overlay stoppen** blendet Anzeige und Datenzeile aus, **Beenden** schließt die App.

Die Werte stammen aus dem letzten verfügbaren Arsenalstand. Die kleine Datenzeile muss sichtbar sein. Reisezeiten und Filter benötigen die App nicht. Vollständige Anleitung und Datenschutzdetails liegen der Windows-ZIP bei.

## Source and build

The source ZIP contains the C# source and `build.ps1`. Build on Windows with the installed .NET Framework compiler, without additional packages. `OnMyWayOverlay.exe --self-test --report report.txt` runs offline checks. Source is provided for inspection/personal builds; see LICENSE.txt in the release archives.

Copyright 2026 vincentrockt. All rights reserved. Independent community tool; not affiliated with or endorsed by Blizzard, CurseForge or Wowhead.
