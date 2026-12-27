<h1 align="center"><img src="imagens/pt/banner.jpg" alt="MGR Cube OS, the Swiss fork for the Nintendo GameCube by Maniaco Game Room"></h1>

<p align="center">Swiss for the GameCube with gameplay clips, covers, manuals, themes and a program that prepares the SD card</p>

<p align="center">
  🇺🇸 <b>English</b> · 🇧🇷 <a href="README.md">Português</a>
</p>

<p align="center">
  A <a href="https://www.maniacogameroom.com.br/"><b>Maniaco Game Room</b></a> project 🎮
</p>

<p align="center">
  <b>Current version: 0.3.35</b> (system 1.4) · <a href="../../releases/latest">Download</a> · <a href="MANUAL.en.md">Wiki</a> · <a href="NOTAS.en.md">What changed</a>
</p>

<p align="center">
  <img src="imagens/en/gif-video.gif" width="640" alt="The MGR Cube OS menu playing a game's clip">
</p>

## What it is

A fork of [Swiss](https://github.com/emukidid/swiss-gc), the program that starts games from an SD card on the GameCube. Everything Swiss does is still here. What we added: a new menu, menus in English and Brazilian Portuguese, the virtual memory card together with disc music, and the **SD Manager**, a Windows program that builds the whole card.

## 📥 Install

1. Download `MGR-Cube-OS-Gerenciador-0.3.35.exe` from the [latest release](../../releases/latest) and open it. Nothing to install. For English, open the **Idioma / Language** menu.
2. Put the SD card (FAT32 or exFAT) in the PC and pick it at the top of the window.
3. On **Games**, add your folder. On **System**, choose how your console starts and tick **Write MGR Cube OS to the card**.
4. On **Write to the card**, check the plan and write.

Rather copy the files by hand, or updating from an earlier version? See [Install and update](MANUAL.en.md#27-install-and-update).

## 🔌 Devices

| Status | Devices |
|---|---|
| ✅ Tested | PicoBoot (Pico RP2040) with SD2SP2 and **CUBE ODE** |
| 🟡 Works in theory, untested by us | GC Loader, PicoBoot on other boards, KunaiGC, FlippyDrive, Action Replay with SDLoad and chips with gekkoboot (PicoLoader, Qoob, ViperGC) |
| 🚧 In development | Wiikey Fusion, WASP, WODE, burned DVD, `boot.gci` for memory cards and Wii |

The goal is to cover every device that uses Swiss. See [the file for each one](MANUAL.en.md#which-devices-it-works-on).

## ✨ On the console

| ![Showcase](imagens/en/vitrine.png) | ![Fan](imagens/en/leque.png) |
|---|---|
| ![Shelf](imagens/en/estante.png) | ![List](imagens/en/lista-video.png) |

- 🎬 **Each game's clip in the menu**, with sound.
- 🖼️ **Four carousel styles and two lists**, with the box front, 3D box or disc.
- 📖 **The game's manual on screen**, on the L button.
- ⭐ **Recent games, favorites and play time**, on START.
- 🎨 **Complete themes**: colours, wallpaper, icons, music and sounds. Six built in, eight inspired by games and up to 48 of yours.
- 💾 **Memory cards**, physical and virtual: copy, export, import, rename, and choose a virtual card for each game.
- 🎧 **Virtual card and disc music at the same time.** In the original Swiss, about 200 games (*Crazy Taxi*, *Mario Kart: Double Dash!!*, *Pikmin*…) lose one of them when running from an SD adapter.
- 🔄 **Leaving a game with A + Z + Start** returns to the menu, also with modchips that start `ipl.dol`, such as PicoBoot.
- 🎮 **Controller Test** that draws the controller and moves with it, on all four ports.
- ⚙️ **Two-column settings**, with help on every option.
- 📺 **Interface Size**, for CRT TVs that cut off the edges.
- 🕒 **The console's date and time** set from the menu, and stored in the GameCube itself.
- 🌐 **English and Portuguese**, switched right away.

<p align="center">
  <img src="imagens/en/gif-visuais.gif" width="410" alt="Switching the carousel style">
  <img src="imagens/en/gif-temas.gif" width="410" alt="The themes">
</p>

## 🖥️ On the PC: the SD Manager

![SD Manager](imagens/en/gerenciador-jogos-video.png)

- **Games:** identifies each one, adds its cover, info card and cheats, and fetches its clip and manual. Also reads `.7z`, `.zip`, `.rar`, `.rvz`, `.wia`, `.gcz` and `.ciso`.
- **Apps:** emulators and tools, downloaded from each author's page.
- **Themes, wallpapers and music**, with the console's screen beside them showing the result.
- **Console boot screen:** the cube's colour and the name shown when it turns on.
- **Safe:** shows the plan first, keeps whatever it replaces and checks every file after writing.

See [every screen](MANUAL.en.md#28-sd-manager-for-windows).

## 🔧 PicoBoot: SD cards that would not start

With PicoBoot, some cards land on the GameCube's stock menu, yet work fine inside Swiss. The reason we found: the Pico's loader gives up on the first try when the card is slow to answer. **We made one that keeps trying, like Swiss does**, and the ready firmware is in the release: `MGR-Cube-OS-PicoBoot-1.1.uf2`.

> [!WARNING]
> Tested on **one console only**. Just for the Raspberry Pi Pico **RP2040** with the old wiring (GP6 and GP7 joined). Not for the Pico 2. Read the [full guide](MANUAL.en.md#29-picoboot-cards-that-would-not-start) first: often there is no need to touch the Pico.

🚧 **In development:** the **RP2040-Zero with the old wiring** (GP6 and GP7 joined) and, for both boards, Pico and RP2040-Zero, the **new wiring** (no bridge, as used by firmware v0.4 and newer).

## 🚧 In development: MGR Online

The next step is the GameCube downloading covers, cheats, clips and updates by itself over a network cable, with no PC. It already works on the PC and in the emulator, but has not run on a console yet and **is not part of this version**. [Where it stands](MANUAL.en.md#30-mgr-online-in-development).

## 📚 Documentation

| Document | 🇺🇸 English | 🇧🇷 Português |
|---|---|---|
| Wiki: every screen, option and button | [MANUAL.en.md](MANUAL.en.md) | [MANUAL.md](MANUAL.md) |
| What changed in each version | [NOTAS.en.md](NOTAS.en.md) | [NOTAS.md](NOTAS.md) |
| SD Manager for Windows | [guias/gerenciador.en.md](guias/gerenciador.en.md) | [guias/gerenciador.md](guias/gerenciador.md) |
| Memory Card Manager | [guias/cartao-de-memoria.en.md](guias/cartao-de-memoria.en.md) | [guias/cartao-de-memoria.md](guias/cartao-de-memoria.md) |
| PicoBoot firmware | [guias/picoboot.md](guias/picoboot.md#in-english) | [guias/picoboot.md](guias/picoboot.md) |

## 🏆 Credits

- [Swiss](https://github.com/emukidid/swiss-gc), by **emukidid**, **Extrems** and contributors: the base of it all.
- **CodeFly**: the Memory Card Manager.
- [cubeboot](https://github.com/OffBroadway/cubeboot), by **OffBroadway**: the console boot screen.
- [PicoBoot](https://github.com/webhdx/PicoBoot), by **webhdx**, and [gekkoboot](https://github.com/redolution/gekkoboot), by **redolution**: the Pico firmware.
- [ScreenScraper](https://www.screenscraper.fr/), [LaunchBox](https://gamesdb.launchbox-app.com/) and [archive.org](https://archive.org/): clips, covers and manuals.

Licence: the system follows the [GPL-2.0](GPL-2.0.txt) of the original projects; the Manager is free to use under [our licence](LICENCA.md). See the [base projects and third parties](TERCEIROS.md). Games, covers and trademarks belong to their owners, and no game comes with the project. The pictures were taken in the Dolphin emulator, with a demo disc.

## 📝 Blog

News, tests and other retro projects on the **Maniaco Game Room** blog (in Portuguese): [www.maniacogameroom.com.br](https://www.maniacogameroom.com.br/)
