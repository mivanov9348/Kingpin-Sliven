# Kingpin Sliven

A free, fan-made open-world game for Windows, set on the real map of Sliven, Bulgaria. You step off the last train with twenty euros and one bag.

[![Latest version](https://img.shields.io/github/v/release/mivanov9348/Kingpin-Sliven?label=latest%20version)](https://github.com/mivanov9348/Kingpin-Sliven/releases/latest) [![Downloads](https://img.shields.io/github/downloads/mivanov9348/Kingpin-Sliven/total)](https://github.com/mivanov9348/Kingpin-Sliven/releases) ![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0a66c2)

### [Download the latest version](https://github.com/mivanov9348/Kingpin-Sliven/releases/latest)

## Install

1. Download `KingpinSliven.exe` from the [latest release](https://github.com/mivanov9348/Kingpin-Sliven/releases/latest).
2. Run it. There is nothing to install.
3. If Windows warns about an unknown publisher, choose *More info*, then *Run anyway*. The file is not signed.

When a new version comes out, the main menu shows an **Update** button.

The menus are in English, the dialogue is in Bulgarian.

## What is in the game

- **The town**: streets, houses, hills and rivers of Sliven from open map data, with day, night and rain
- **A story**: it begins at the station, and there are jobs to do around the town
- **Driving**: cars, motorbikes and a helicopter, with traffic and police that chases you
- **On foot**: climbing, fighting, first or third person
- **A car radio**: it plays your own music

## System requirements

| | Minimum | Recommended |
|---|---|---|
| System | Windows 10, 64-bit | Windows 11, 64-bit |
| Graphics | A card with Vulkan 1.2 | A dedicated card with 6 GB |
| Memory | 8 GB | 16 GB |
| Disk | 1 GB free | 1 GB free, SSD |

These are estimates: we test on only a few computers. If the game is slow, lower the quality in the settings.

## Controls

| Key | On foot | In a car |
|---|---|---|
| W A S D | Move | Drive and steer |
| Shift | Run | Wheelie on a motorbike |
| Space | Jump, climb | Handbrake |
| C | Crouch | |
| E | Use, talk, get in | Get out |
| Left / right mouse button | Shoot or hit / aim | |
| 1 to 8 | Weapons | |
| R | Reload | Next song |
| Q | Choose a weapon | Radio station |
| V | First or third person | Camera |
| M | Map | Map |
| H | | Horn |
| N | Change the hour | Change the hour |
| Esc | Pause | Pause |

A gamepad works too. In the helicopter, Space goes up and C goes down.

## Your own music

The game makes a `Radio` folder next to the exe. Put `.mp3`, `.ogg` or `.wav` files there and they play in the cars. Every subfolder becomes a station.

## Questions

**Where are my saved games?** In `%APPDATA%\Godot\app_userdata\Kingpin Sliven`. They stay when you update.

**The game does not start.** Update the driver of your graphics card first. If that does not help, [open an issue](https://github.com/mivanov9348/Kingpin-Sliven/issues) and say which card and which Windows you have.

**I found a bug or have an idea.** [Open an issue](https://github.com/mivanov9348/Kingpin-Sliven/issues). A screenshot (F12 in the game) helps a lot.

**Is the source code here?** No, only the finished game.

## About

Made by two people in their free time. It is free and not for sale. It is not affiliated with any game publisher, car maker or other company. The story is fiction.

## Credits

- Map: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), Open Database License
- Terrain: Terrain Tiles (Mapzen), SRTM data courtesy of NASA and USGS
- Vehicles: [vinish.dev](https://vinish.dev/free-3d-models), CC BY 4.0, recoloured and simplified
- People: Microsoft Rocketbox Avatar Library, MIT License
- Textures: [Poly Haven](https://polyhaven.com), CC0
- Sounds: The Free Firearm Sound Library and other CC0 recordings from OpenGameArt
- Font: [Rubik](https://github.com/googlefonts/rubik), SIL Open Font License 1.1
- Icons: [Material Icons](https://github.com/google/material-design-icons), Google, Apache License 2.0
- Engine: [Godot Engine](https://godotengine.org), MIT License
