# What changed in each version

🇺🇸 **English** · 🇧🇷 [Português](NOTAS.md)

## MGR Cube OS 0.3.35 (system 1.4)

Now for the **CUBE ODE** too, with new game and cheats screens.

![The game screen](imagens/en/jogo.png)

### Devices

- **CUBE ODE**: the Manager builds `boot.iso` on the spot, with your theme in it. Tested on one console. The **GC Loader** and others that start from `boot.iso` should work with the same file, untested by us. On **System**, choose **GC Loader, CUBE ODE and compatible (boot.iso)**.

### On the console

- **New game screen**: cover, info card, age rating, accessories the game supports, play time, cheats that are on and how many saves you have, with the date of the last one. START adds it to Favorites and Z makes the game load at startup, right away.
- **New cheats screen**: the whole list on screen, with ON and OFF on every line. X shows only the ones that are on.
- **Cheats per game revision**: a file of its own for each version of the disc, when the codes differ between them.
- **Safe video mode**: if the TV can't show the mode you picked, the menu goes back by itself in 10 seconds.

Some of these ideas came from [Indigo](https://github.com/spencernorton/indigo), another project based on Swiss.

### How to update

Open the Manager: it tells you there is a new version and updates itself. Then, on **System**, tick **Write MGR Cube OS to the card** and write. Games, saves and settings stay. For the age rating and the accessories to show up, the info cards need to be written again too, which the program does in the same plan.

### Release files

| File | What for |
|---|---|
| `MGR-Cube-OS-Gerenciador-0.3.35.exe` | The program that prepares the card. What most people need |
| `MGR-Cube-OS-0.3.35-cartao.zip` | Just the system, to copy by hand |
| `MGR-Cube-OS-0.3.35-cartao-ode.zip` | Just the system, for CUBE ODE and GC Loader |
| `MGR-Cube-OS-PicoBoot-1.1.uf2` | Pico firmware, the same as in 0.3.32. Only if your card won't start |
| `SHA256.txt` | To check the files |

A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project

---

## MGR Cube OS 0.3.32 (system 1.4)

Swiss PT-BR is now called **MGR Cube OS**. It is the project's biggest change: a new menu, and a Windows program that prepares the whole card.

![The game's clip in the menu](imagens/en/gif-video.gif)

### On the console

- **Gameplay clips** in the menu, with sound, and the **game's manual** on the L button.
- **Four carousel styles** (Showcase, Fan, Shelf and Classic) and three cover types: front, 3D box and disc.
- **Recent and Favorites** redrawn, with the **play time** of each game.
- **Themes**: colours, wallpaper, icons, music and sounds. Switching the theme brings its wallpaper and music along.
- **Settings** in two columns, with help on every option and dedicated editors for dates, network addresses and numbers. Setting the date also sets the GameCube's own clock.
- New **Info** screen, with the GameCube turning, and a drawn **Controller Test** for all four ports.
- A **physical memory card** also opens from Device. Virtual cards can be renamed, and each game can use two of its own.
- **Leaving a game with A + Z + Start** returns to the menu with modchips that start `ipl.dol` too, such as PicoBoot. The console used to land on the stock menu.
- New **loading screen**, with the cover and the progress.
- **Card reads checked during the game**: a block that arrives damaged is read again instead of reaching the game.
- Brought in the fixes from official Swiss v0.7.0 and v0.7.1 that apply to this project.

### On the PC

- **SD Manager** for Windows, in English and Portuguese, nothing to install: games, covers, info cards, cheats, clips, manuals, apps, themes, console boot screen and the system itself. [Take a look](MANUAL.en.md#28-sd-manager-for-windows)

### PicoBoot

- **`MGR-Cube-OS-PicoBoot-1.1.uf2` firmware**, for SD cards that landed on the stock menu. Read the [guide](MANUAL.en.md#29-picoboot-cards-that-would-not-start) first: only for the Pico RP2040 with GP6 and GP7 joined, and tested on one console only.
- **In development:** the **RP2040-Zero with the old wiring** (GP6 and GP7 joined) and, for both boards, Pico and RP2040-Zero, the **new wiring** (no bridge, as used by firmware v0.4 and newer). Until then, do not flash this file on those installs.

### Good to know

- The system was tested on a GameCube with PicoBoot and SD2SP2. In theory it already works on KunaiGC, FlippyDrive, Action Replay with SDLoad and chips with gekkoboot too.
- **In development:** the files for the other devices that use Swiss, such as GC Loader, Wiikey Fusion, WODE and Wii. See [the full list](MANUAL.en.md#which-devices-it-works-on).
- **MGR Online**, which will download covers and updates over a network cable, is [in development](MANUAL.en.md#30-mgr-online-in-development) and is not part of this version.

### Release files

| File | What for |
|---|---|
| `MGR-Cube-OS-Gerenciador-0.3.32.exe` | The program that prepares the card. What most people need |
| `MGR-Cube-OS-0.3.32-cartao.zip` | Just the system, to copy by hand |
| `MGR-Cube-OS-PicoBoot-1.1.uf2` | Pico firmware. Only if your card won't start |
| `SHA256.txt` | To check the files |

A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project

---

## Swiss PT-BR v1.2

> [!IMPORTANT]
> 📺 **Interface Size: the menus fit whole on a CRT TV**
> CRT TVs hide the edges of the picture (*overscan*), and Swiss's menus run from edge to edge of the screen — the title bar, the menu bar and the button labels got cut off. You can now shrink the interface from 100% down to 80% in **Settings → Appearance → Interface Size**. Tested on a CRT TV (GameCube + SD2SP2).

- ✅ **Easy to adjust:** while the option is selected, white marks show up at the four corners of the screen — just lower it until you can see all four. The change shows up right away and is saved.
- ✅ **No black borders:** only the menus shrink; the wallpaper still fills the whole screen.
- ✅ **Nothing changes if you don't use it:** the default is 100%, identical to v1.1, and games are not affected.
- 🇺🇸 **The whole project in English:** the README, the wiki, the Memory Card Manager manual, the `tpl-maker` guide and the developer notes now have English versions, with links to switch between languages.

## Swiss PT-BR v1.1

> [!IMPORTANT]
> 💾🎧 **Virtual Memory Card and Audio Streaming working TOGETHER**
> In the original Swiss, if you play from an SD adapter (SD2SP1/SP2, SD Gecko) or an IDE-EXI, you had to choose: in the roughly 200 games that stream music straight from the disc — such as **Crazy Taxi**, **Mario Kart: Double Dash!!**, **Pikmin** and **Star Fox Adventures** — the game either had **no music** or **no Virtual Memory Card** (in other words, no saves). Now both work at the same time, with nothing to configure. It's a known Swiss issue since 2021 ([emukidid/swiss-gc#493](https://github.com/emukidid/swiss-gc/issues/493)), fixed in this fork and tested on real hardware (GameCube + SD2SP2).

- ✅ **How it works:** the *hypervisor* that Swiss injects into the game has to fit in 9 KB of memory, and the memory card + audio build went over that limit. It's now split in two parts: the usual one, plus a ~1.5 KB piece at the top of RAM, in an area the game is already told not to use.
- ✅ **Nothing to configure:** just leave "Emulate Memory Card" on and "Emulate Audio Streaming" on "Auto" (the default).
- ✅ **Crazy Taxi has music again:** the v1.0 workaround, which turned Crazy Taxi's audio off so saving would work, is gone — it now has music **and** saves.
- 🎵 **Background music in the menus:** pick an `.mp3` from the `swiss/music/` folder and it loops while you browse, with adjustable volume. It stops on its own when a game boots.
- 📚 **Updated wiki:** a new chapter on Background Music and an explanation of the new memory card + audio mode — now also [in English](MANUAL.en.md).
