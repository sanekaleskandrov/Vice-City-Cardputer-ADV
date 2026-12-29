# GTA Vice City on M5Stack Cardputer ADV · VC3D

**English** · [Русский](README.ru.md) · [Download VC3D.bin](https://github.com/sanekaleskandrov/Vice-City-Cardputer-ADV/releases/latest/download/VC3D.bin) · [15 hardware screenshots](GALLERY.md)

VC3D runs from RAM on an **ESP32-S3 without PSRAM**. A software renderer draws
streets, traffic and animated pedestrians at 240 × 135. The game reads models,
textures and sound effects from a FAT32 microSD while you play.

| Washington Beach | Police and traffic |
|:---:|:---:|
| [![Driving along the coast](Cardputer/screens/04-drive.png)](GALLERY.md) | [![Police cruiser at an intersection](Cardputer/screens/10-siren.png)](GALLERY.md) |
| **On foot** | **PCJ-600** |
| ![Camera rotated beside a parked car](Cardputer/screens/07-orbit.png) | ![Motorcycle on a city street](Cardputer/screens/12-bike.png) |

These are real Cardputer ADV framebuffer captures from a diagnostic build,
enlarged 3×. The language-aware store update has been tested on desktop.

## DeckDuo firmware preview

| Main menu | VC3D game page |
|---|---|
| ![DeckDuo home](Cardputer/screens/deckduo/deckduo.png) | ![VC3D installation](Cardputer/screens/deckduo/vice.png) |
| **Installation complete** | **Game selection** |
| ![Installed](Cardputer/screens/deckduo/installed.png) | ![Vice City in DeckDuo](Cardputer/screens/deckduo/home-vc.png) |

These four images were rendered on PC using the new firmware UI.
[Interactive DeckDuo menu](https://sanekaleskandrov.github.io/screenshots/)

## Install

**Already have the VC3D data?** Copy [VC3D.bin](Firmware/VC3D.bin) to `/Firmware/`.
Keep `/Games/VC/`, including `ramvc.sav`, `ped3d.bin`, `fx3d.bin` and `english.bin`.
Eject the card and leave USB storage mode. In DeckDuo 0.2 select Vice City
with **W/S** and press **Enter**. In standalone BinDeck select **VC3D.bin** and press **Enter** twice.

**New card?** In the [DeckDuo Game Store development build](https://github.com/sanekaleskandrov/Cardputer-Ports/tree/main/store),
select **4 → GTA Vice City → Install**. GitHub is the default source for data.
DeckData is optional for LAN transfers.
The installer checks [41 files](VC3D.TXT) (about 414 MiB) and skips existing saves.
**Verify** restores damaged files. The RAM application alone cannot run without
the converted data. Do not write it to flash.

Press **5** on the DeckDuo home screen to select English or Russian.
The game reads `/DECK.LNG` on startup, otherwise it uses the game's own setting.

## Controls

| Keys | Action |
|---|---|
| `W/S`, `A/D` | Move, accelerate, brake and steer |
| `F`, `Space` | Enter/exit a vehicle; run or use the handbrake |
| `V`, `[` / `]`, `H` | Switch camera, look around, sound the horn or siren |
| `P`, `R` | Save progress, restart the stage |
| `\` → `BIKE1` → `Enter` | Spawn a motorcycle. Try `CAR11` for a police car. |

## Source and tests

The port adapts missions, physics and vehicle behaviour for the handheld.
The diagnostic build ran at about 8–10 FPS while driving, with slower scene
changes. Desktop checks cover 84 land vehicles, 65 codes, 244 stage starts,
language selection and save recovery.

Keep the [loader headers](Cardputer/BinDeck/loader/) beside the port.
Follow the [asset preparation notes](Cardputer/) and adjust the Windows tool
paths in `ram/build.py`. In `Cardputer/reVC-ADV` run `python host.py`, then
`python ram/build.py --host` for tests and `python ram/build.py` for the
RAM image. Copy `BinDeck/Firmware/VC-RAM.bin` as `VC3D.bin`.

This standalone repository contains the handheld tree from the
[reVC-ADV fork](https://github.com/sanekaleskandrov/reVC-ADV/tree/cardputer-adv).
Credits to the re3/reVC contributors and [Velipetroll's Potato Edition](https://github.com/Velipetroll/GTA_VC_POTATO_EDITION_-reVC-/tree/aefbb049dc5ecac9f113322bd8034680a82822b3)
for the SCM definitions and parameter collector. [Upstream notes](https://github.com/sanekaleskandrov/reVC-ADV/blob/miami/README.md) · [BinDeck](https://github.com/sanekaleskandrov/BinDeck) · [Game catalogue](https://github.com/sanekaleskandrov/Cardputer-Ports)
