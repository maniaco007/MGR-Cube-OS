# MGR Cube OS Wiki

🇺🇸 **English** · 🇧🇷 [Português](MANUAL.md)

MGR Cube OS is our Swiss for the GameCube: the same base that starts games from an SD card, with covers, gameplay clips, manuals, themes, menus in English and Brazilian Portuguese, and a Windows program that prepares the card. This wiki shows every screen, option and button, and how to install it all.

![MGR Cube OS, the Swiss fork for the Nintendo GameCube by Maniaco Game Room](imagens/pt/banner.jpg)

> Convention used in this document: option names are written exactly as Swiss shows them with **Swiss Language** set to **English**. The [Portuguese edition](MANUAL.md) uses the PT-BR labels.

## Contents

- [Start here](#start-here)

1. [How Swiss is organized](#1-how-swiss-is-organized)
2. [File browser](#2-file-browser)
3. [Opening a file (A)](#3-opening-a-file-a)
4. [Favorites (Autoload ⭐) and Boot Directory](#4-favorites-autoload--and-boot-directory)
5. [Sorting, hidden files and filters](#5-sorting-hidden-files-and-filters)
6. [Recent List](#6-recent-list)
7. [Manage File (Z) — copy, move, delete, rename](#7-manage-file-z--copy-move-delete-rename)
8. [Device Selection](#8-device-selection)
9. [Bottom menu bar (B)](#9-bottom-menu-bar-b)
10. [Hidden combos and trivia](#10-hidden-combos-and-trivia)
11. [Settings menu — overview](#11-settings-menu--overview)
12. [Settings: Appearance and Browsing](#12-settings-appearance-and-browsing)
13. [Settings: Console, Video and TV, Startup and SD](#13-settings-console-video-and-tv-startup-and-sd)
14. [Settings: Network and Servers](#14-settings-network-and-servers)
15. [Settings: All Games and Developer](#15-settings-all-games-and-developer)
16. [Settings: video and control of the games](#16-settings-video-and-control-of-the-games)
17. [Supported devices and connectivity](#17-supported-devices-and-connectivity)
18. [In-Game Reset (IGR)](#18-in-game-reset-igr)
19. [Cheats (WiiRD engine)](#19-cheats-wiird-engine)
20. [Multi-disc games and TGC images](#20-multi-disc-games-and-tgc-images)
21. [System Info screen](#21-system-info-screen)
22. [Game covers and wallpapers](#22-game-covers-and-wallpapers)
23. [On-screen keyboard and message boxes](#23-on-screen-keyboard-and-message-boxes)
24. [Memory Card Manager](#24-memory-card-manager)
25. [Background Music](#25-background-music)
26. [Themes, cover types, clips, favorites and controller test](#26-themes-cover-types-clips-favorites-and-controller-test)
27. [Install and update](#27-install-and-update)
28. [SD Manager for Windows](#28-sd-manager-for-windows)
29. [PicoBoot: cards that would not start](#29-picoboot-cards-that-would-not-start)
30. [MGR Online, in development](#30-mgr-online-in-development)

- [Appendix A — SD card folder layout](#appendix-a--sd-card-folder-layout)
- [Appendix B — Master button table](#appendix-b--master-button-table)
- [Appendix C — Technical notes and caveats](#appendix-c--technical-notes-and-caveats)

---

## Start here

| I want to… | Go to |
|---|---|
| Install or update | [Install and update](#27-install-and-update) |
| Put games, covers, clips and themes on the card from the PC | [SD Manager for Windows](#28-sd-manager-for-windows) |
| Fix a card that won't start with PicoBoot | [PicoBoot: cards that would not start](#29-picoboot-cards-that-would-not-start) |
| Look up a button | [Button table](#appendix-b--master-button-table) |
| See what comes next | [MGR Online, in development](#30-mgr-online-in-development) |

### What is new in it

![The game's clip playing on the Showcase](imagens/en/gif-video.gif)

- **The game's clip plays in the menu**, with sound, when you stop on it. [See](#26-themes-cover-types-clips-favorites-and-controller-test)
- **Four carousel styles** (Showcase, Fan, Shelf and Classic) and three covers (front, 3D box and disc), switched with the C stick.
- **The game's manual on screen**, on the L button.
- **Recent games, favorites and play time**, on START.
- **Themes** with colours, wallpaper, icons, music and sounds, eight of them inspired by games.
- **Two-column settings**, with help on every option. [See](#11-settings-menu--overview)
- **Controller Test** that draws the controller and moves along with it.
- **Memory cards**: physical and virtual, with copy, export and one virtual card per game. [See](#24-memory-card-manager)
- **Virtual card and disc music at the same time**, in about 200 games that used to lose one of them.
- **Leaving a game with A + Z + Start** returns to the menu, also with modchips that start `ipl.dol`. [See](#18-in-game-reset-igr)

![Switching the carousel style](imagens/en/gif-visuais.gif)

> The pictures in this wiki were taken in the Dolphin emulator, with a demo disc standing in for the SD card and sample saves. The console shows the same screens, but your model, temperature and connected devices will differ. Game covers and trademarks belong to their owners and are shown only to illustrate the program.

---

## 1. How Swiss is organized

- Every piece of Swiss text exists in English and Portuguese: the interface language is chosen in **Settings → Appearance → Swiss Language** and does not affect the language the *games* use (that is a separate option, see [System Language](#12-settings-appearance-and-browsing)).
- Settings are stored in three different places:
  - **Console SRAM** — hardware options that survive even without a configuration device (Boot Mode, Sound, Video, System Language, Screen Position, Configuration Device, temperature calibration).
  - `swiss/settings/global.ini` (or the old `swiss.ini`, migrated automatically) — every other global setting.
  - `swiss/settings/game/<4-LETTER-ID>.ini` — settings for a specific game (only what **differs** from the defaults is written).
- One important caveat: **some network passwords (FSP, FTP, SMB) are stored in plain text** in `global.ini`; they are only masked (`*****`) on screen.

---

## 2. File browser

| ![Carousel](imagens/en/vitrine.png) | ![List](imagens/en/lista.png) | ![Wide list](imagens/en/lista-larga.png) |
|---|---|---|
| Carousel | List | Wide list |

Swiss has **three different visual layouts** for the file browser, chosen in Settings → Browsing, and each one can be used in a different context at the same time:

| Layout | Where it applies | Setting | Look |
|---|---|---|---|
| **Standard** | Folders in general | `File List` | Single-column list + storage/cover box on the left |
| **Fullwidth** | Only inside a folder named `apps` or `games` | `List in the Apps Folder` / `List in the Games Folder` | Single-column list across the whole screen, with a slimmer device bar |
| **Carousel** | Wherever it's configured | Same as above | Four looks: Showcase, Fan, Shelf and Classic (see "Carousel Style") |

By default, this fork comes set to **Fullwidth** for `/apps` and `/games`, and **Standard** for everything else.

Because the layouts navigate along different axes (the list scrolls vertically, the carousel horizontally), the table below keeps them apart:

| Button | Standard / Fullwidth | Carousel |
|---|---|---|
| **Up/Down** (or analog stick) | Moves the selection 1 item | Jumps 9 items; changes rows on the Shelf |
| **Left/Right, L/R** | Jumps 8 (Standard) or 7 (Fullwidth) items (paging) | Moves the selection 1 item; on the Shelf, **L/R** jumps 12 |
| **A** | Enters the folder / goes up one level / opens or boots the file | Same |
| **X** | Goes straight up to the parent folder, whatever is selected | Same |
| **Y** | Toggles sorting Name ↔ Size | Same |
| **Z** *(needs "File Management" on)* | On a file/folder: opens the **Manage** menu. On the ".." (back) entry: toggles the current folder's ⭐ favorite | Same |
| **START** *(needs the Recent List on)* | Opens the **Recent** list | Same |
| **B** | Moves focus to the bottom menu bar | Same |
| **Bongo clap/microphone (DK Konga)** | Easter egg — see [section 10](#10-hidden-combos-and-trivia) | Same |

Hidden files and folders are drawn at 50% opacity when "Show Hidden Files" is on.

---

## 3. Opening a file (A)

| ![The game screen](imagens/en/jogo.png) | ![Loading](imagens/en/carregando.png) |
|---|---|
| The game screen | Loading |

When you press **A** on a recognized file, Swiss decides what to do based on the extension:

| Extension | What happens |
|---|---|
| `.bin` `.dol` `.dol+cli` `.elf` | Boots it as homebrew (`boot_dol()`) |
| `.fpkg` | On FlippyDrive/FlippyFlash devices: resets and reflashes the RP2040 firmware |
| `.fzn` | Flashes firmware on WKF/WASP devices (must be exactly `0x1D0000` bytes) |
| `.fdi` `.gcm` `.iso` `.tgc` | Boots the game (`load_game()`), if the device supports disc images |
| `.gcz` `.rvz` | Refused — asks you to decompress it first with NKit or Dolphin |
| `.mp3` | Opens the built-in MP3 player |
| Anything else | "Unknown File Type!", or opens the **Manage** menu if "File Management" is on |

After picking a bootable game, the game screen appears (`info_game()`). It shows the info card, the play time, the age rating, the accessories the game supports, how many cheats are on and how many saves it has on your cards, with the date of the last one. The options:

- **A** — Boot (or "Clean Boot", if that is set as the default)
- **L + A** — forces a **Clean Boot** (a "bare" restart with no patches applied — useful for games that are sensitive to modifications; the original game's region restrictions apply again)
- **B** — Cancel and go back (disabled on WODE devices, which can't go back)
- **X** — Opens that game's own settings (video, control and save)
- **Y** — Opens the **Cheats** screen
- **START** — Adds the game to Favorites, or removes it
- **Z** — Turns **Load at startup** on and off (that game's ⭐)
- **L** — Opens the manual, when there is one
- **R** — Verifies disc integrity (CRC/hash check); only shown when applicable

---

## 4. Favorites (Autoload ⭐) and Boot Directory

There are **two independent mechanisms** that decide what Swiss opens when the console is turned on, with different priorities:

### Favorite / Autoload (the little star ⭐)

- It can mark **a whole folder** or **one specific game**.
- **To favorite a folder**: enter it, select the **".." (back)** entry at the top of the list, and press **Z** (needs "File Management" on).
- **To favorite a specific game**: on the game's confirmation screen (after selecting it), press **Z**. The screen shows "(Z) Load at startup [Current: Yes/No]".
- Special case: if the favorite game comes from a **physical DVD**, Swiss saves the pattern `dvd:/*.gcm` instead of the file name — so any disc you put in the drive boots by itself.
- The star shows up next to the current folder's path (if the folder is the favorite) and next to a game's cover/banner (if that specific game is the favorite).
- **At boot, the Favorite always takes priority** over the Boot Directory — if one is set, Swiss loads/boots it right away.

### Boot Directory

- It only sets **which folder** Swiss opens in — it doesn't boot anything automatically.
- Two ways to set it:
  - In the browser: **Z** on a folder (not the ".." entry — the folder itself) → Manage menu → **START** → "Set Boot Dir".
  - In Settings → Startup and SD → **Boot Directory**: press **A** (or Right), choose the device, enter the folder with **A** and select it with **X** (**B** cancels). **Left** goes back to "Default" (the device root).
- It's only used if **no** Favorite is set.

### Recent List (third option, lowest priority)

If neither a Favorite nor a Boot Directory is set, and the **Recent List** is set to "On" (not "Lazy"), Swiss automatically opens the last game/file that was loaded.

---

## 5. Sorting, hidden files and filters

| Feature | How to use | Where to set it |
|---|---|---|
| **Sort by Name/Size** | **Y** button in the browser (there's no fixed option in the Settings menu) | — |
| **Show Hidden Files** | — | Settings → Browsing |
| **Hide Unknown Files** | Removes from the list any file Swiss can't open (keeps `.bin/.dol/.elf/.dol+cli`, `.gcm/.iso/.nkit.iso/.tgc`, `.mp3`, `.fzn`, `.gci/.gcs/.sav`) | Settings → Browsing |
| **Flatten Directory** | Takes a glob pattern; merges one level of subfolders straight into the parent folder's listing — handy for `games/`-style folders with one subfolder per game | Settings → Browsing |

---

## 6. Recent List

| ![Recent](imagens/en/recentes.png) | ![Favorites](imagens/en/favoritos.png) |
|---|---|
| Recent | Favorites |

- A 3-level setting (Settings → Browsing → **Recent List**): **Off**, **Lazy** (only adds new entries and doesn't reorder the ones already on the list — saves SD card writes) and **On** (always moves the last loaded game to the top, and becomes the automatic-open target at boot).
- Holds up to **8 entries**.
- Access: press **START** in the browser (or on the bottom menu bar) → a side panel with each game's cover, last time played and play time. **Up/Down** picks, **L/R** switches to **Favorites**, **A** opens and **B** closes.
- It also shows up inside the Memory Card Manager, as a shortcut.

---

## 7. Manage File (Z) — copy, move, delete, rename

![gerenciar](imagens/en/gerenciar.png)

Enabled in Settings → Browsing → **File Management**. With it on, **Z** on a file/folder opens a menu whose options depend on what the current device allows:

| Button | Option | When it appears |
|---|---|---|
| **X** | Copy | Always, for files (even from read-only devices such as the DVD) |
| **Y** | Move | The device supports writing, and it's a file (not a folder) |
| **Z** | Delete | The device supports writing and deleting |
| **R** | Rename | The device supports writing and renaming |
| **L** | Hide / Unhide | Same condition as Rename (a source-code quirk: the check uses the same "can rename" flag, not a dedicated "hide" flag) |
| **START** | Set Boot Dir (folders only) | Always, if the selected item is a folder |
| **B** | Cancel | Always |

Details of each action:

- **Delete**: asks for confirmation with **L + A** together (pressing Z again isn't enough) — on-screen text: "Delete confirmation required. Press L + A to continue, or B to cancel."
- **Hide/Unhide**: applied immediately, with no confirmation.
- **Set Boot Dir**: stores the selected folder's path as the Boot Directory (see [section 4](#4-favorites-autoload--and-boot-directory)) and saves the settings immediately.
- **Rename**: opens the on-screen keyboard, pre-filled with the current name.
- **Copy/Move**: opens the destination device selector, then a folders-only mini browser (Up/Down moves, **A** enters the folder, **X** confirms "copy/move here", **B** cancels). If a file with the same name already exists at the destination, Swiss offers **(A) Rename** (automatically adds a `_NN` suffix, up to 99 copies) or **(Z) Overwrite**. During the copy, a progress bar shows the speed and the estimated time; **B** cancels the transfer at any moment. Copying to/from a physical Memory Card automatically handles the `.gci` extension and the save header.

**There is no multi-select** — every operation above works on one file or one folder at a time.

---

## 8. Device Selection

![dispositivo](imagens/en/dispositivo.png)

Access: bottom menu bar → **Device** (or automatically when you choose "Copy/Move" to another device).

- **Left/Right or L/R** — cycles through the available devices (only the detected ones, unless "Show all devices" is on)
- **Z** — "Show all devices", including the ones that aren't connected right now
- **X** — "EXI Options" (only on SD adapters that support changing speed): toggles between 27 MHz and 13.5 MHz
- **Y** — "Show device details" (if the device has that information)
- **A** — Confirms the choice
- **B** — Cancels

---

## 9. Bottom menu bar (B)

Pressing **B** in the browser moves the focus to 6 icons:

| Icon | Action |
|---|---|
| **Device** | Opens the device selector ([section 8](#8-device-selection)) |
| **Settings** | Opens the full Settings menu |
| **Info** | Opens the System Info screen ([section 21](#21-system-info-screen)) |
| **Reload** | Re-reads the current device's root folder (on flash cartridges such as the WKF, it also reinitializes the device) |
| **Memcard** | Opens the [Memory Card Manager](#24-memory-card-manager) |
| **Exit** | Really restarts the console (`SYS_ResetSystem`), going back to the GameCube's original menu/IPL — it's not just "closing Swiss" |

---

## 10. Hidden combos and trivia

- **Donkey Konga easter egg**: with a Bongos controller (DK Bongos), clapping/shouting into its microphone jumps the selection to the next Donkey Konga / Donkey Kong Jungle Beat game in the current folder. There's no on-screen hint at all — pure fan service from the original developers.
- **L + A on the game confirmation screen** = forces a Clean Boot (only shown on devices connected to the DVD port).
- **L + A in the Manage menu** = confirms a deletion (Z alone is not enough).
- **Exit** on the bottom menu bar performs a **real hardware reset** (`SYS_HOTRESET`), not a simple "close the app".

---

## 11. Settings menu — overview

| ![Categories and options](imagens/en/cfg-1.png) | ![Help, with Y](imagens/en/cfg-ajuda.png) |
|---|---|
| Categories and options | Help, with Y |

- Categories on the left, the options of the chosen one on the right: Appearance, Browsing, Console, Video and TV, Startup and SD, All Games, Default: Video, Default: Control, Network, Servers and Developer.
- L/R switches category, Up/Down chooses the option and Left/Right changes its value. A opens the options that are typed or picked elsewhere, like the date and the boot directory.
- Y explains the selected option.
- B leaves. If something changed, Swiss asks: A saves, X discards and B keeps editing.
- Options this console or device can't use don't show up. Options that depend on another setting are greyed out.
- With X on a game's screen, only that game's categories open, plus All Games.

---

## 12. Settings: Appearance and Browsing

### Appearance

| ![Appearance](imagens/en/cfg-1.png) | ![Interface Size, with the corner marks](imagens/en/tamanho-interface.png) |
|---|---|
| Appearance | Interface Size, with the corner marks |

| Option | What it does |
|---|---|
| **Swiss Language** | Language of Swiss's own menus and messages.<br>The language of the games is the “Game Language”, under Console. |
| **Theme** | Automatic - The theme embedded in this Swiss (default).<br>Any other value - Changes the colours and, if the theme has them, the title, wallpaper, music and icons. Choose another wallpaper or music afterwards if you like. Yours go in swiss/themes/ and stay when Swiss is updated.<br>The SD manager for PC creates themes. |
| **Wallpaper** | From the theme - The one that comes with the theme.<br>Automatic - Uses swiss/backdrop.tpl, with day-based rotation if the file has multiple images (default).<br>Any other value - Uses the chosen .tpl file in swiss/wallpaper/, fixed (no rotation).<br>The SD manager for PC turns pictures into wallpapers. |
| **Interface Size** | 100% - Uses the whole screen (default)<br>Lower values shrink the menus towards the center, for TVs that hide the edges of the picture (overscan), like most CRTs. While this option is selected, lower it until the four corner marks show up. The wallpaper still fills the screen and games are not affected. |
| **Background Music** | Off - No music (default)<br>From the theme - The one that comes with the theme.<br>Any other value - Loops the chosen .mp3 file from swiss/music/ while you browse. It stops when a game or app boots, and comes back when you return to the menu.<br>Place .mp3 files of up to 4 MB in swiss/music/ so they show up here. 128 kbps or lower is recommended. |
| **Music Volume** | From 10% to 100%, applied right away so you can adjust it while listening. The gameplay clips and the menu sounds use it too. |
| **Menu Sounds** | Yes - The buttons make the sounds of the theme (default).<br>No - Silent buttons.<br>Only for themes that come with sounds, like the ones inspired by games in the SD manager for PC. The volume is the one in “Music Volume”. |

### Browsing

![cfg-2](imagens/en/cfg-2.png)

| Option | What it does |
|---|---|
| **File List** | Standard - List with the details on the side (default).<br>Fullwidth - List across the whole screen, without the side panels.<br>Carousel - Covers, best for a card with games only. Consider turning “File Management” off and “Hide Unknown Files” on. |
| **List in the Games Folder** | How the /games folder is shown. The other folders use “File List”. |
| **List in the Apps Folder** | How the /apps folder is shown. The other folders use “File List”. |
| **Carousel Style** | Showcase - Everything about the game over a row of covers (default).<br>Fan - A big cover with the others leaning on both sides.<br>Shelf - Twelve covers at once; up and down change rows.<br>Classic - One game with the names of the others standing.<br>While browsing, move the C stick left or right to switch. |
| **Carousel Cover** | Front, 3D Box or Disc - The picture shown for each game. A game without the chosen one shows its front cover.<br>While browsing, move the C stick up or down to switch. |
| **Gameplay Clips** | Yes - Stay on a game for a moment and its clip plays, in the Standard list and in the Carousel (default).<br>Clips are read from swiss/clips/, named after the game ID. |
| **Clip Sound** | Yes - The clips play with the sound of the game, and the background music waits (default).<br>No - The clips are silent and the music goes on.<br>The volume is the one in “Music Volume”. A clip without an .mp3 of the same name beside it is always silent. |
| **Recent List** | On - Press Start while browsing to show a recent list.<br>Lazy - Same as On but list updates only for new entries.<br>Off - Recent list is completely disabled.<br>Lazy and Off exist to write less to the SD card. |
| **File Management** | When enabled, pressing Z on an entry in the file browser will allow it to be managed. |
| **Show Hidden Files** | Shows files and folders marked as hidden. |
| **Hide Unknown Files** | Yes - Only shows folders and the files Swiss can open:  GameCube Executables (.bin/.dol/.elf)  Disc images (.gcm/.iso/.nkit.iso/.tgc)  MP3 Music (.mp3)  WASP/WKF Flash files (.fzn)  GameCube Memory Card files (.gci/.gcs/.sav)  GameCube Executables with parameters appended (.dol+cli) |
| **Flatten Directory** | Shows what is inside each subfolder straight away, in the folders that match a glob pattern (default: \*/games). |

---

## 13. Settings: Console, Video and TV, Startup and SD

### Console

| ![Console](imagens/en/cfg-3.png) | ![Date and Time](imagens/en/data-hora.png) |
|---|---|
| Console | Date and Time |

| Option | What it does |
|---|---|
| **System Sound** | Sets the default audio output type used by most games. |
| **Game Language** | The console's language, used by games that have more than one, primarily multi-5 PAL games. |
| **Date and Time** | Adjusts the GameCube's own clock, the same one its original menu and the games use. Press A to open it.<br>The change is stored in the console itself and is kept with it turned off. |
| **Controller Rumble** | No - Controllers never rumble, in Swiss or in games. |
| **Controller Recalibration** | No - Avoids problems with non-compliant GameCube Controller implementations. |
| **Screen Position** | Moves the picture of the games to the left or to the right. |
| **System Video** | Intended to select between NTSC and PAL-M on DOL-002(BRA). |
| **System Boot Mode** | Sets development or production mode on development hardware. On retail hardware with GC Loader or PicoLoader, the default skips the GameCube logo screen. |
| **CPU Temperature Calibration** | On a cold boot, adjust this value so that the CPU temperature reading under Info > Console is around room temperature.<br>There is no factory calibration. |

### Video and TV

![cfg-4](imagens/en/cfg-4.png)

| Option | What it does |
|---|---|
| **Swiss Video Mode** | The video mode of these menus. Games have their own, in the game's settings. If the TV shows nothing, wait 10 seconds: it goes back to the previous mode by itself. |
| **AVE Compatibility** | Sets the compatibility mode for the used audio/video encoder.<br>AVE N-DOL - Output PAL as NTSC 50<br>AVE P-DOL - Disable progressive scan mode<br>CMPV-DOL - Enable 1080i & 540p<br>GCDigital - Apply input filtering in OSD<br>GCVideo - Apply general workarounds for GCVideo (default)<br>AVE-RVL - Support 960i & 1152i without WiiVideo |
| **Force DTV Status** | No - Use detect signal from the Digital AV Out (default)<br>Yes - Force detection in the case of a hardware fault<br>Region Switch - Ease transition between SD/ED TV setups |
| **RetroTINK-4K HDMI Input** | For GCDigital compatibility mode:  Requires FX-Framework firmware version 3.9.46.178 or later  and RetroTINK-4K firmware version 1.9.4 or later, and using  DV1-Direct mode.<br>For GCVideo compatibility mode:  Requires GCVideo-DVI firmware version 3.0 or later. |

### Startup and SD

![cfg-5](imagens/en/cfg-5.png)

| Option | What it does |
|---|---|
| **Save Settings To** | The device that Swiss will use to load and save settings from. This setting is stored in SRAM and will remain on reboot. |
| **Boot Directory** | The folder Swiss opens into on startup.<br>Press A or Right to pick it: choose the device, then enter the folder with A and press X to select it (B cancels). Press Left to go back to Default (the device root). |
| **Boot Without Prompts** | Games start right away, without the information screen. |
| **SD/IDE-EXI Speed** | The clock speed to try using on the EXI bus for SD cards and IDE-EXI devices. 27 MHz may not work with some SD cards or SD card adapters; it drops to 13.5 MHz by itself if the card fails. Pick 13.5 MHz if games crash or freeze. |
| **Init DVD Drive at Startup** | No - Leave it as-is (default)<br>Yes - Deassert reset signal when Swiss starts<br>This is necessary for the eject button to function on the Panasonic Q when Swiss is used as IPL replacement. |
| **Stop DVD Drive Motor** | No - Leave it as-is (default)<br>Yes - Stop the disc from spinning when Swiss starts<br>This option is mostly for users booting from game save exploits where the disc will already be spinning. |
| **DVD Audio Buffer** | Off - Disable audio streaming<br>Auto - Enable audio streaming if the disc is known to use it<br>On - Enable audio streaming if the disc asks for it (default)<br>The audio buffer consumes a large portion of the GameCube disc drive's read-ahead cache, lengthening load times. |

---

## 14. Settings: Network and Servers

These two categories only show up when a network adapter is detected.

The FSP, FTP and SMB passwords are masked on screen, but saved in plain text in global.ini.

FSP does much more than FTP and SMB: it boots games over the network, with in-game reset, patches and audio streaming. FTP and SMB are only for copying and managing files.

### Network

![cfg-rede](imagens/en/cfg-rede.png)

| Option | What it does |
|---|---|
| **Init Network at Startup** | No - Do not initialise the BBA even if present (default)<br>Yes - If a BBA is present, it will be initialised at startup<br>If initialised, navigate to the IP in a web browser to backup various data. wiiload is available for iterative development. |
| **Automatic Address (DHCP)** | Yes - The router gives the console its address (default).<br>No - Uses the address, netmask and gateway below. |
| **IPv4 Address** | The console's address on the network, without DHCP. |
| **IPv4 Netmask** | Size of the network prefix. Home networks use 24, the same as 255.255.255.0. |
| **IPv4 Gateway** | The router's address, without DHCP. |
| **RetroTINK-4K Host IP** | Address of the ser2net connected to the RetroTINK-4K's serial port. |
| **RetroTINK-4K Port** | Port of the ser2net connected to the RetroTINK-4K. |

### Servers

![cfg-servidores](imagens/en/cfg-servidores.png)

| Option | What it does |
|---|---|
| **FSP Host IP** | File Service Protocol: plays games from a computer on the network. |
| **FSP Port** | File Service Protocol: plays games from a computer on the network. |
| **FSP Password** | File Service Protocol: plays games from a computer on the network. |
| **FSP Path MTU** | The valid range is between 576 and 2030 bytes (default: 1500). Increasing this value may provide a performance enhancement.<br>The maximum packet size on the server should be set to at least this value, minus 40 bytes. The Layer 2 MTU on all involved network interfaces must be set to at least this value.<br>Misconfiguration will result in read errors. Users of USB Dolphin need to observe limitations specific to their USB Ethernet adapter. |
| **FTP Host IP** | Browses the files of an FTP server on the network. |
| **FTP Port** | Browses the files of an FTP server on the network. |
| **FTP Username** | Browses the files of an FTP server on the network. |
| **FTP Password** | Browses the files of an FTP server on the network. |
| **FTP PASV Mode** | Browses the files of an FTP server on the network. |
| **SMB Host IP** | Browses a folder shared by Windows or by a NAS. |
| **SMB Share** | Browses a folder shared by Windows or by a NAS. |
| **SMB Username** | Browses a folder shared by Windows or by a NAS. |
| **SMB Password** | Browses a folder shared by Windows or by a NAS. |

---

## 15. Settings: All Games and Developer

### All Games

![cfg-6](imagens/en/cfg-6.png)

| Option | What it does |
|---|---|
| **In-Game Reset** | Hold A + Z + Start during a game to leave it.<br>Reboot - Perform hot reset with a compatible device<br>Apploader - Requires /swiss/patches/apploader.img |
| **GameCube Main Menu** | When enabled, games will be booted with the GameCube logo screen and Main Menu accessible with patches applied.<br>Requires /swiss/patches/ipl.bin on Wii. |
| **Emulate Memory Card** | Games save to files on the SD card instead of a real memory card. The card of each game is chosen in its own settings. |
| **Auto-Load Cheats** | If a game has a cheats file, e.g. /swiss/cheats/GPOP8D.txt (on a compatible device), all cheats enabled before will be enabled again. |
| **Pause on Resolution Change** | When enabled, a change in active video resolution will pause the game for 2 seconds. |
| **Disable Video Patches** | None - Swiss fixes the video of the games (default)<br>Game - Without the fixes made for specific games<br>All - No video fixes at all: the video options of the games stop working. |
| **Disable MemCard PRO GameID** | Stops telling a MemCard PRO in the slot which game is starting, so it doesn't switch cards by itself. |
| **Restore This Page** | Puts every option of this page back to its default. |

### Developer

![cfg-9](imagens/en/cfg-9.png)

| Option | What it does |
|---|---|
| **Enable USB Gecko** | If a USB Gecko is present, messages output to the debug UART will be redirected. When the USB host isn't actively reading from the USB Gecko, it may cause the system to hang.<br>wiiload is also made available for iterative development. |
| **Wait for USB Gecko** | Wait for the transmit buffer to be read by the USB host when full. |
| **WiiRD Debugging** | No - Boot as normal (default)<br>Yes - Start games with the WiiRD debugger enabled & paused<br>The WiiRD debugger takes up more memory and can cause issues. |
| **Simulated MRAM Size** | Limits the amount of memory available on development hardware. |

---

## 16. Settings: video and control of the games

![The settings of a single game](imagens/en/jogo-config.png)

Default: Video and Default: Control hold the values for every game without settings of its own. With X on a game's screen, the same options open as Video and Control and Save, and change only that game.

Some options only exist for a game, like the language and the Virtual Memory Card of each slot.

On SD/FAT devices, Audio Streaming works together with the Virtual Memory Card. Read Speed and Broadband Adapter emulation do not: with either on, and no Audio Streaming in the game, the Virtual Memory Card is disabled for that game.

### Default: Video

![cfg-7](imagens/en/cfg-7.png)

| Option | What it does |
|---|---|
| **Game Language** | Default - The one under Console (default).<br>Only for games that follow the console's language. |
| **Force Video Mode** | Auto - The mode the game asks for (default).<br>480p needs a cable or adapter on the Digital AV Out. |
| **Force NTSC Video Mode** | For American and Japanese games.<br>Auto - The mode the game asks for (default). |
| **Force PAL Video Mode** | For European games.<br>Auto - The mode the game asks for (default). |
| **Force Widescreen** | For a 16:9 TV.<br>3D - Only widens the 3D scenes<br>2D+3D - Also corrects the menus and texts<br>Some games show errors at the edges of the picture. |
| **Force Horizontal Scale** | Width of the game's picture on the screen.<br>Auto - What the game asks for (default). |
| **Force Vertical Offset** | Moves the game's picture up or down, in lines. |
| **Force Vertical Filter** | For 480i & 576i:  Auto - Do nothing (default)<br>For 240p & 288p:  Auto - Equivalent to 0 (default)  0 - 50%/50% blend with lower lines  1 - 50%/50% blend with upper lines  2 - Discard even lines<br>For other video modes:  Auto - Equivalent to 0 (default)  0 - 3×MSAA resolve only  1 - 18.75%/62.5%/18.75% blend  2 - 25%/50%/25% blend (deflicker) |
| **Force Field Rendering** | For interlaced modes: draws only the lines of the current field, for a sharper picture.<br>Auto - What the game asks for (default). |
| **Fix Pixel Center** | Not to be confused with the “480p Pixel Fix” on Wii. |
| **Disable Alpha Dithering** | Removes the dotted pattern some games draw over transparent areas. |
| **Force Anisotropic Filter** | The GameCube's texture sampling hardware is optimised for the trilinear filtering of 16 bpp textures and the bilinear filtering of 32 bpp textures.<br>It is not unusual for the performance to randomly plummet once anisotropic filtering is enabled, so do so sparingly. |
| **RetroTINK-4K Profile** | Presses a profile button through a configured ser2net TCP connection to the RetroTINK-4K's serial port. |

### Default: Control

![cfg-8](imagens/en/cfg-8.png)

| Option | What it does |
|---|---|
| **Invert Camera Stick** | No - Leave C Stick as-is (default)<br>X - Invert X-axis of the C Stick<br>Y - Invert Y-axis of the C Stick<br>X&Y - Invert both axes of the C Stick |
| **Swap Camera Stick** | No - Leave C Stick as-is (default)<br>X - Swap X-axis of the C Stick with the Control Stick<br>Y - Swap Y-axis of the C Stick with the Control Stick<br>X&Y - Swap both axes of the C Stick with the Control Stick |
| **Digital Trigger Level** | Sets the threshold where the L/R Button is fully pressed. |
| **Force Polling Rate** | How often the game reads the controllers.<br>VSync - Highest compatibility<br>1000Hz - Lowest input latency |
| **Memory Card A** | Select which virtual memory card file to use as Slot A for this game. Requires “Emulate Memory Card”, under All Games.<br>Automatic - Use the default card based on game region. |
| **Memory Card B** | Select which virtual memory card file to use as Slot B for this game. Requires “Emulate Memory Card”, under All Games.<br>Automatic - Use the default card based on game region. |
| **Disable Memory Card** | Some games misbehave when unexpected devices are present in the memory card slots. When selected, the device will be hidden from the game if present at boot time. |
| **Emulate Audio Streaming** | Audio streaming is a hardware feature that allows a compressed audio track to be played in the background by the disc drive.<br>Emulation is necessary for devices not attached to the DVD Interface, or for those not implementing it regardless. |
| **Emulate Read Speed** | No - Start transfer immediately (default)<br>Yes - Delay transfer to simulate the GameCube disc drive<br>Wii - Delay transfer to simulate the Wii disc drive<br>This is necessary to avoid programming mistakes obfuscated by the original medium, or for speedrunning. |
| **Emulate Broadband Adapter** | Only available with the File Service Protocol or an initialised ETH2GC/GCNET module, where memory constraints permit.<br>Packets not destined for the hypervisor are forwarded to the virtual MAC. The virtual MAC address is the same as the physical MAC. The physical MAC/PHY retain their configuration from Swiss, including link speed. |
| **Disable Hypervisor** | Disables all features and bugfixes relying upon the hypervisor, along with prepatching and patch persistence.<br>Only available to devices attached to the DVD Interface. |
| **Prefer Clean Boot** | When enabled, the GameCube will be reset and the game booted through normal processes with no changes applied. Region restrictions may be applicable.<br>Only available to devices attached to the DVD Interface. |
| **Restore Video and Control** | Puts every option of the Video and Control pages back to its default. |

---

## 17. Supported devices and connectivity

### What each "device feature" means

| Feature | Meaning |
|---|---|
| Read / Write | Can browse / create and delete files |
| Boot disc images | Can run `.gcm/.iso/.tgc` directly |
| Be the boot / configuration device | Can be chosen as the startup source / where settings are saved |
| DOL autoload | Supports booting a homebrew automatically |
| Hypervisor | Supports IGR (in-game reset) and Virtual Memory Card emulation |
| Patches | Can hold the `swiss/patches` folder (apploader, IGR patches) and the Virtual Memory Card files |
| Audio streaming | Supports compressed audio streaming (needed for FMVs/CD music on media other than the original drive) |
| EXI speed | Can switch between 16/32 MHz on the serial port |

### Physical storage

| Device | Where it connects | Features |
|---|---|---|
| **DVD drive** | Original DVD Interface | Read, boot disc, hypervisor, audio streaming (read-only) |
| **Memory Card (Slot A/B)** | Memory card slots | Choosing one opens the [Memory Card Manager](guias/cartao-de-memoria.en.md) on that slot; **B** goes back to the previous device. Can be the boot device (it doesn't boot games — save storage only) |
| **SD (SD Gecko / SD2SP1 / SD2SP2)** | Slot A, Slot B or Serial Port 2 | The full set: read, write, boot disc, boot, config, autoload, hypervisor, patches, audio, EXI speed |
| **IDE-EXI (hard drive via adapter)** | Slot A or Slot B | Same as SD above |
| **M.2 Loader (SATA SSD)** | Serial Port 1 | Same as SD above |
| **MMCE / MemCard PRO** | Slot A, Slot B or Serial Port 2 | Read, write, boot, config, autoload — **no** disc booting/hypervisor/patches/audio (works only as memory-card-style storage) |
| **GC Loader** (flash cartridge) | DVD connector | Almost the full set (no EXI speed); write/patch features depend on the firmware version |
| **WODE Jukebox** | DVD connector | Read, boot disc, hypervisor (read-only) |
| **WiiKey Fusion / WASP** | DVD connector | Read, boot disc, autoload, hypervisor, audio (read-only) |
| **FlippyDrive** | DVD connector | Almost the full set, including write and patches; it also has a separate internal partition ("FlippyDrive Flash") |
| **Qoob Pro** (modchip flash) | Internal | Read/write files only (no disc booting) |
| **KunaiGC** (internal flash) | Internal | Read, write, boot, config, autoload |
| **Memory Expansion Pak (ARAM)** | High Speed Port | Temporary RAM disk — loses everything at power-off |
| **USB Gecko** | Slot B only | Access to PC files over a cable; needs a program running on the PC |

### Network

Requires a compatible network adapter (original BBA, ENC28J60, WIZnet W5500/W6100/W6300), detected automatically in any slot/port.

| Protocol | Features | Notes |
|---|---|---|
| **FSP** | Read, write, boot disc, hypervisor, patches, audio | The most complete — you can play straight over the network |
| **FTP** | Read, write | File management only |
| **SMB** | Read, write | File management only, SMB1 protocol (may need to be re-enabled on the server) |

---

## 18. In-Game Reset (IGR)

IGR lets the player hold a button combination **during gameplay** to go straight back to the Swiss menu, without using the console's physical reset button. It only works on devices with Hypervisor support (see the device table above).

- **Setting**: Settings → All Games → **In-Game Reset** (Disabled / Reboot / Apploader).
  - **Reboot**: performs a "warm" reset through a compatible device.
  - **Apploader**: requires the `swiss/patches/apploader.img` file. It opens `boot.dol` from the root of the card. The SD manager writes this file and picks this mode along with Swiss. With modchips that start `ipl.dol`, use this one: with **Reboot**, the console goes back to its original screen.
- The combo that triggers IGR is **fixed: A+Z+Start**, not configurable (an earlier version of this fork had a combo selector, but it was removed because it caused a regression that broke IGR entirely — see [Appendix C](#appendix-c--technical-notes-and-caveats)).
- There's also a separate, always-active combo: **R+Z+Start** forces a full restart, regardless of the IGR type configured.

---

## 19. Cheats (WiiRD engine)

![The cheats screen](imagens/en/jogo-cheats.png)

- Cheat files live in `swiss/cheats/<6-character-game-ID>.txt` (e.g. `swiss/cheats/GPOP8D.txt`), in the classic WiiRD/GeckoOS format: a cheat name followed by hexadecimal address/value pairs.
- **Cheats for one revision only**: if `swiss/cheats/<ID>_v<100 + revision>.txt` exists (e.g. `GALE01_v102.txt` for revision 2), it is used instead of the regular file. The revision is shown on the game screen.
- **Access**: on the game screen, press **Y** to open the cheats screen.
  - **A** — turns the selected cheat on or off
  - **X** — shows only the ones that are on, or all of them
  - **L / R** — one page up or down
  - **Z** — advanced: memory used and the WiiRD debugger
  - **B** — goes back
  - The cheats that are on share 5,448 bytes. When one doesn't fit, the screen says so and it stays off.
- Which cheats are enabled is saved per game (`.chtsel` file), and they are reapplied automatically at the next boot if **Auto-Load Cheats** is on (Settings → All Games).
- **WiiRD debugging** (Settings → Developer): boots the game with the cheat debugger paused — it uses more memory and is only recommended for people developing cheats.

---

## 20. Multi-disc games and TGC images

- **Two-disc games**: if both files (Disc 1 and Disc 2) are in the same folder with matching names, Swiss detects and pairs them automatically. The confirmation screen shows "Disc X/Y [Found: Yes/No]".
- **Disc swap without swapping media**: when the game itself asks for the next disc, Swiss intercepts the request and answers with the other file's data — you don't have to do anything by hand, and there's no "eject/insert" screen.
- **TGC** (a "trimmed"/reduced GameCube image): supported like any other disc image; Swiss reads the TGC's special header to find where the real disc sits inside the file.

---

## 21. System Info screen

![gif-info](imagens/en/gif-info.gif)

| ![Console](imagens/en/info-console.png) | ![Devices](imagens/en/info-dispositivos.png) |
|---|---|
| Console | Devices |
| ![Connected](imagens/en/info-conectados.png) | ![About](imagens/en/info-sobre.png) |
| Connected | About |

Access: bottom menu bar → **Info**. It has 5 tabs on top, switched with **L/R** or **Left/Right**; **X** opens the Controller Test and **B** closes it.

1. **System** — MGR Cube OS at a glance: version, the Swiss version it is based on, device in use, free space and memory, how many games you have played, the total time and a chart of the most played ones.
2. **Console** — console model, IPL version, video mode, audio (mono/stereo), language, processor, system chip and ECID.
3. **Devices** — what's connected to each slot/port (Slot A/B, Serial Ports 1/2, Disc drive, High Speed Port), the device in use and where the settings are saved.
4. **Connected** — updated live: the controller in each socket from 1 to 4 (including the Tarukonga), what's in Slots A and B and the progressive video status.
5. **About** — credits of the project and of Swiss, the author of the Memory Card Manager (CodeFly), licence, git hash/revision of the build, compiler string and useful links.

---

## 22. Game covers and wallpapers

A feature of this PT-BR fork: game covers show up in both the Standard and the Carousel views, for disc games as well as for homebrew/apps.

- **Standard view**: the left column shows the cover, the game's info card and, at the bottom, the device. The cover is the Carousel's; without one, `swiss/covers/<key>.tpl` (96×128 px) is used.
- **Carousel view**: looks for `swiss/carousel/<key>.tpl` (140×196 px — a different ratio, in a separate folder), shown in place of the central item's banner/description.
- **The "key"**: for disc games, it's the 6-character game ID (e.g. `GLEP08`); for homebrew without a disc ID, it's the file name itself without the extension (e.g. `MyApp.dol` → `MyApp.tpl`), or the folder name when the file is called `default.dol` or `boot.dol` (e.g. `apps/fceugx/default.dol` → `fceugx.tpl`). The info card in `swiss/info/` uses the same key.
- **How to create covers**: the [SD Manager](#28-sd-manager-for-windows) adds the three covers of each game and converts pictures of yours.
- **Wallpaper**: besides the default rotating background (`swiss/backdrop.tpl`), any 320×240 `.tpl` file placed in `swiss/wallpaper/` shows up as an option in Settings → Appearance → Wallpaper, and it changes right away, with no restart needed.
- **Where the displayed title comes from**: normally from the disc's own banner (`opening.bnr`); if the image is a "trimmed" (NKit) version and the banner is incomplete, Swiss uses an internal database (compiled into Swiss itself) to recover the right title — the same database is also used to warn you when a file is a bad copy ("bad dump").

---

## 23. On-screen keyboard and message boxes

| ![Addresses and numbers](imagens/en/editor-ip.png) | ![Text](imagens/en/teclado.png) |
|---|---|
| Addresses and numbers | Text |

- **Addresses and numbers** (IP, netmask, gateway, ports and MTU) change like the Date and Time, with one box per digit: **left/right** chooses, **up/down** changes (hold to go faster), **A** saves, **B** cancels. In an IP, **X** clears the field. An IP that is still empty starts from the console's own network, and no number goes past its limit.
- **Text** (user, password, share, file name) uses an on-screen keyboard: the **D-pad/analog stick** chooses the key, **A** types, **Y** erases, **X** toggles lowercase/UPPERCASE, **L/R** move in the text, **START** saves, **B** cancels. The last row of the keyboard does the same with A. When renaming, the keys that the card does not take in names are dimmed.
- There is no **DNS** field: Swiss finds servers by their IP number only.
- Password fields use a masked mode (shows `*` instead of the typed text).
- Message/error boxes all look the same (a translucent black box with a silver border) — they don't change color by warning type.

---

## 24. Memory Card Manager

| ![A card's saves](imagens/en/cartao-saves.png) | ![Actions](imagens/en/cartao-acoes.png) | ![Library](imagens/en/cartao-biblioteca.png) |
|---|---|---|
| A card's saves | Actions | Library |

Documented in detail, with every screen, action and shortcut, in the dedicated manual:

➡️ **[Memory Card Manager — full manual](guias/cartao-de-memoria.en.md)**

Quick summary: it manages both physical Memory Cards (Slot A/B) and **Virtual Memory Cards (VMC)** — whole memory cards emulated as a single file on the SD card. It can copy, export, import, delete and organize saves, and create VMCs and assign them to specific games (including choosing Slot A or B when assigning). It relies on **Emulate Memory Card** being on (Settings Settings → All Games) and on the current device supporting the Hypervisor.

---

## 25. Background Music

A feature of this PT-BR fork: an MP3 track that loops while you browse Swiss's menus.

- **How to use**: put `.mp3` files in `swiss/music/` on the device you browse (just like wallpapers) and pick one in Settings → Appearance → **Background Music**. Left/Right cycles through the tracks in alphabetical order, and "From the theme" plays the one that comes with the theme and "Off" turns it off. The choice is saved in `global.ini` (`BackgroundMusic=` and `BackgroundMusicVolume=`), so the music comes back by itself the next time Swiss starts.
- **Volume**: from 10% to 100%, in steps of 10 (default 60%), applied right away so you can adjust it while listening.
- **Limits**: up to 4 MB per file, because the whole file stays in memory while it plays — 128 kbps or lower is recommended. Up to 64 tracks are listed, with names of up to 63 characters.
- **When it stops**: when you boot a game or an app/DOL, the music stops and frees its memory before anything else is loaded, so the game's audio isn't affected. If you back out of a game's info screen without booting it, the music keeps playing. Opening an `.mp3` in the file browser pauses the background music, which resumes when the player closes, and "Discard & Exit" in the settings goes back to the track that was playing before.
- **Problem files**: if the track doesn't exist, is over 4 MB or isn't a real MP3 (e.g. a renamed `.wav`), Swiss shows a warning and plays nothing. ID3/APE tags (cover art, lyrics, etc.) are skipped, so the loop goes straight from the end of the track back to the beginning.
- **Off by default**: with the option set to "Off", the audio system isn't even initialized — nothing changes for people who don't use it.

---

## 26. Themes, cover types, clips, favorites and controller test

| ![Showcase](imagens/en/vitrine.png) | ![Fan](imagens/en/leque.png) |
|---|---|
| Showcase | Fan |
| ![Shelf](imagens/en/estante.png) | ![Classic](imagens/en/classico.png) |
| Shelf | Classic |

| ![Front, 3D box and disc](imagens/en/gif-capas.gif) | ![The clip in the List](imagens/en/gif-lista.gif) |
|---|---|
| Front, 3D box and disc | The clip in the List |
| ![The game's manual](imagens/en/gif-manual.gif) | ![Controller Test](imagens/en/gif-controles.gif) |
| The game's manual | Controller Test |
| ![Loading a game](imagens/en/gif-carregando.gif) | ![Themes](imagens/en/gif-temas.gif) |
| Loading a game | Themes |

| ![Indigo](imagens/en/tema-indigo.png) | ![Black](imagens/en/tema-black.png) | ![Orange](imagens/en/tema-orange.png) |
|---|---|---|
| Indigo | Black | Orange |
| ![Emerald](imagens/en/tema-emerald.png) | ![Platinum](imagens/en/tema-platinum.png) | ![Mar de Vento](imagens/en/tema-mar-de-vento.png) |
| Emerald | Platinum | Mar de Vento |
| ![Ilha do Sol](imagens/en/tema-ilha-do-sol.png) | ![Casa Assombrada](imagens/en/tema-casa-assombrada.png) | ![Visor](imagens/en/tema-visor.png) |
| Ilha do Sol | Casa Assombrada | Visor |
| ![Jardim Secreto](imagens/en/tema-jardim-secreto.png) | ![Corrida Zero](imagens/en/tema-corrida-zero.png) | ![Vila Feliz](imagens/en/tema-vila-feliz.png) |
| Jardim Secreto | Corrida Zero | Vila Feliz |
| ![Vila Sombria](imagens/en/tema-vila-sombria.png) |   |   |
| Vila Sombria |   |   |

Features of this PT-BR fork. The easiest way to prepare the files is the [SD Manager for Windows](#28-sd-manager-for-windows), which writes all of this to the right place.

- **Carousel style**: move the **C stick** left or right to switch between **Showcase**, **Fan**, **Shelf** and **Classic**. The choice is saved, and it is also under Settings → Browsing → **Carousel Style**. All four play the gameplay clip. The covers around are read one by one while nothing is pressed; until then a game shows its banner.
- **Cover type**: on the Carousel, move the **C stick** up or down to switch between **Front**, **3D Box** and **Disc**. The choice is saved, and it is also under Settings → Browsing → **Carousel Cover**. The pictures go in `swiss/carousel/`, `swiss/carousel-3d/` and `swiss/carousel-disc/`, with the same name; a game without the chosen type shows its front.
- **Gameplay clips**: stay about 3 seconds on a game in the Carousel or the Standard view and the cover gives way to its clip (on the Showcase it plays beside it), looping, with the sound of the game. The background music waits and goes on from where it was. Any movement brings the cover back. The files are `swiss/clips/<6-letter-ID>.cmv` and `swiss/clips/<6-letter-ID>.mp3`, the sound. The **Gameplay Clips** and **Clip Sound** options turn off the clip or just its sound.
- **Game info card**: genre, year, players and developer show up on the Carousel, the Standard view and the game screen when `swiss/info/<6-letter-ID>.txt` exists.
- **Game manual**: when a game has a manual, an **L** key with the word Manual shows up in the list, the Carousel and the game screen. **L** opens it at the full width of the screen, readable without zooming. **Up/Down** or the stick scroll the page, and at its end **Down** goes to the next one; **L/R** turns, **A** shows the whole page and **B** closes it. The file is `swiss/manuals/<6-letter-ID>.gxm`. The manager downloads the manual from the database, searches archive.org or converts a PDF of yours (the preview's **Manual** tab, on the Games page), always with one page per picture.
- **Play time**: shown on the info card, the game screen, the Recent list and **Info**, and stored in `swiss/settings/playtime.ini`. It is exact when you return to Swiss with the in-game reset. If you just turn the console off, the time of the last save on the virtual card is used; with no save, only the launch is counted.
- **Favorites**: **START** on the game screen, or in the Manage menu (Z), adds or removes a red star. **START** in the browser opens the list, and **L/R** switches between Recent and Favorites; **Y** removes an entry. Up to 64, stored in `swiss/settings/favorites.ini`. Not the same as the Autoload star (section 4), which picks what opens by itself at power-on.
- **Themes**: Settings → Appearance → **Theme** changes the colours right away. **Automatic** uses the theme embedded in the `.dol` itself. Swiss, Indigo, Black, Orange, Emerald and Platinum are built in; yours go in `swiss/themes/<name>.ini`. The console lists up to 48 themes of yours and only loads the one in use. The manager also builds the `.dol` with your own colours, logo, title text, wallpaper and pictures when it writes the card. The whole theme, pictures included, is also kept on the card: when the `.dol` is replaced by a new one, it stays. A **Wallpaper** or a song chosen on its own wins over the theme's, until the next theme change. With a wallpaper other than the default one, the list gets a tint in the colour of the theme's boxes, so the text doesn't get lost in the picture. Prefer light text.
- **Themes inspired by games**: the manager comes with eight, each with its own icons, wallpaper, colours, music and button sounds: Mar de Vento (*The Wind Waker*), Ilha do Sol (*Super Mario Sunshine*), Casa Assombrada (*Luigi's Mansion*), Visor (*Metroid Prime*), Jardim Secreto (*Pikmin*), Corrida Zero (*F-Zero GX*), Vila Feliz (*Animal Crossing*) and Vila Sombria (*Resident Evil 4*). The art and the music that come with the program were made for this project. The manager also fetches the original material by itself: the music is taken from your own disc, on your PC, and the official picture is downloaded from LaunchBox at that moment. *Animal Crossing*'s music comes from the game's video, because it is not on the disc as a recording. Any theme can have your own music (`Music=`, a file in `swiss/music/`) and sounds (`Sounds=`, a `.snd` file in `swiss/themes/`). A track chosen in **Background Music** wins over the theme's.
- **Controller Test**: in **Info**, press **X**. The screen draws what is in each port (wired, WaveBird, bongos, steering wheel, keyboard, Nintendo 64 and Game Boy Advance) with moving parts: buttons light up and sink, sticks move and triggers go down as far as you press them. Beside it are the position and values of the sticks and a bar for each trigger, which turns orange at the click at the end of its travel. A WaveBird that is off is shown dimmed, with a notice to turn it on. With one controller the drawing fills the screen; with more there are four panels. Holding **Z** rumbles, and holding **B** for 2 seconds leaves. A dimmed number is the stick's or trigger's normal play, which most games ignore: it shifts a little when you press a button, and the drawing only moves above it (15 on the sticks, 30 on the triggers). Keyboard and Game Boy Advance are only identified.

---

## 27. Install and update

You need a GameCube that already opens Swiss and a card in **FAT32** or **exFAT**.

### Which devices it works on

Our goal is to cover **every device that uses Swiss**. MGR Cube OS keeps official Swiss's support for each of them, but so far we have only tested on two consoles: one with PicoBoot and SD2SP2, another with a CUBE ODE.

| How the console starts | Status | What to use |
|---|---|---|
| PicoBoot on the Pico (RP2040) | ✅ Tested | `ipl.dol` in the root of the card |
| CUBE ODE | ✅ Tested | `boot.iso` in the root of the card |
| GC Loader and other devices that start from `boot.iso` | 🟡 Should work | `boot.iso` in the root |
| PicoBoot on the Pico W, Pico 2, Pico 2 W and RP2040-Zero | 🟡 Should work | `ipl.dol` in the root, with the firmware you already use |
| PicoLoader, Qoob Pro, Qoob SX and ViperGC, with [gekkoboot](https://github.com/redolution/gekkoboot) flashed | 🟡 Should work | `ipl.dol` in the root |
| Save exploit, with gekkoboot on the memory card | 🟡 Should work | `ipl.dol` in the root |
| KunaiGC | 🟡 Should work | `ipl.dol` inside the `KUNAIGC` folder |
| FlippyDrive | 🟡 Should work | `boot.dol` in the root |
| Action Replay with SDLoad | 🟡 Should work | `AUTOEXEC.DOL` in the root |
| Wiikey Fusion and WASP | 🚧 In development | Our `.fzn` is missing |
| WODE and burned disc (DVD) | 🚧 In development | Our `.iso` images are missing |
| PicoLoader, Qoob Pro and ViperGC, straight from the chip's memory | 🚧 In development | Our flash files are missing |
| Save exploit, straight from the memory card | 🚧 In development | Our `boot.gci` is missing |
| Wii, in GameCube mode | 🚧 In development | Our Homebrew Channel app is missing |

- **✅ Tested:** it started and ran on a real console.
- **🟡 Should work:** the device opens a program from the card, and ours is the same kind as official Swiss's. In theory it works, but we have not tested it.
- **🚧 In development:** the device needs a file of its own, which we have not released yet.

**Is yours in development?** In theory you can use it today: start with official Swiss, go to MGR Cube OS's `boot.dol` on the SD card and open it with **A**. We have not tested that path on these devices either.

**Where the games are:** support is official Swiss's, listed in [chapter 17](#17-supported-devices-and-connectivity). We tested with SD2SP2 and CUBE ODE. SD Gecko, SD2SP1, IDE-EXI, M.2 Loader, GC Loader, FlippyDrive, Wiikey Fusion, WASP and WODE should work, untested by us.

Tried it on one of these? Tell us, whether it worked or not.

### With the Manager (recommended)

1. Download `MGR-Cube-OS-Gerenciador-0.3.35.exe` from the [releases page](https://github.com/maniaco007/MGR-Cube-OS/releases/latest) and open it. Nothing to install. The program has no digital signature, so Windows may say it doesn't know the author: check its SHA-256 against the release's `SHA256.txt` first. To use it in English, open the **Idioma / Language** menu.
2. Put the card in the PC and pick it at the top of the window.
3. On **Games**, click **Add folder…** and choose where your games are.
4. On **System**, choose how your console starts and tick **Write MGR Cube OS to the card**.
5. If you like, pick a theme, a wallpaper and a song.
6. On **Write to the card**, check the plan and click **Write**. Whatever gets replaced goes to a backup on the PC first.
7. Put the card in the console and turn it on.

### By hand

Download `MGR-Cube-OS-0.3.35-cartao.zip` from the release and copy its contents to the root of the card. `boot.dol` needs the name your console looks for:

| How the console starts | Name on the card |
|---|---|
| PicoBoot, or another chip with gekkoboot | `ipl.dol` |
| KunaiGC | `KUNAIGC/ipl.dol` |
| FlippyDrive | `boot.dol` |
| Action Replay with SDLoad | `AUTOEXEC.DOL` |

**CUBE ODE and GC Loader** use another package, `MGR-Cube-OS-0.3.35-cartao-ode.zip`: copy its contents to the root of the device's card, with `boot.iso` replacing the one that was there. Keep a copy of your own `boot.iso` first. On these devices, leave **In-Game Reset** on **Reboot**: the console restarts from `boot.iso` itself.

On the other devices, also keep a copy as `boot.dol` in the root: that is the one the in-game reset opens, together with the package's `swiss/patches/apploader.img`. Then, under Settings → All Games, set **In-Game Reset** to **Apploader**. For the menus in English, use Settings → Appearance → **Swiss Language** (*Configurações → Aparência → Idioma do Swiss*). Games go in `games/` and apps in `apps/`.

### Update

Do the same over it. Games, saves, settings, favorites and themes written by the Manager stay. The Manager itself tells you when a new version is out.

### If the console won't start from the card

- **It lands on the stock menu:** check that the file in the root has the name from the table above. The Manager's **System** page warns you when it is missing.
- **One card starts and another doesn't, with PicoBoot:** see [chapter 29](#29-picoboot-cards-that-would-not-start).
- **Turn the console off and on** instead of using Reset: after the first start, PicoBoot only acts again when the power is cycled.

---

## 28. SD Manager for Windows

A single program, with nothing to install, that prepares the whole card. Nothing reaches the card without going through the **Write to the card** page, except renaming something already on it, which acts once you confirm.

### Games

![Games page](imagens/en/gerenciador-jogos.png)

- **Add folder…** and **Files…** take `.iso`, `.gcm`, `.tgc` and `.fdi`. They also take `.7z`, `.zip`, `.rar`, `.rvz`, `.wia`, `.gcz` and `.ciso`, which become `.iso` straight on the card.
- Each game is identified by its disc ID, and its cover, 3D box, disc, info card and cheats go along.
- **Fetch clips** and **Fetch manuals** download what is missing. You can also use a video, a picture or a PDF of yours.
- The top of the window shows how much fits, and warns as soon as the games stop fitting.
- Click a column title to sort and its ▾ to filter.

| ![3D box](imagens/en/gerenciador-jogos-caixa3d.png) | ![Disc](imagens/en/gerenciador-jogos-disco.png) |
|---|---|
| 3D box | Disc |
| ![Clip](imagens/en/gerenciador-jogos-video.png) | ![Manual](imagens/en/gerenciador-jogos-manual.png) |
| Clip | Manual |

**A new game from the PC** shows in green, and the bar at the top adds up its size:

![PC game in the list](imagens/en/gerenciador-copiar.png)

**Edit cheats…** switches codes on and off, creates and imports them, and shows how much room is left:

![Cheat editor](imagens/en/gerenciador-cheats.png)

**Rename…** gives each game its database title and shows before and after. It can be undone:

![Rename](imagens/en/gerenciador-renomear.png)

### Apps

Emulators and tools, downloaded from each author's page in the newest version and checked by SHA-256. **Add ROMs…** copies your games to the folder the emulator reads.

![Apps](imagens/en/gerenciador-aplicativos.png)

On the console they show up with a cover, in the `apps` folder:

![The apps folder in Swiss](imagens/en/apps.png)

### System

Installs or updates MGR Cube OS under the name your console looks for. For CUBE ODE and GC Loader, choose **GC Loader, CUBE ODE and compatible (boot.iso)**: the program builds `boot.iso` on the spot, with your theme in it.

| ![PicoBoot](imagens/en/gerenciador-sistema.png) | ![CUBE ODE and GC Loader](imagens/en/gerenciador-sistema-ode.png) |
|---|---|
| PicoBoot and other modchips | CUBE ODE and GC Loader |

### Swiss theme

Six built-in themes, eight inspired by games and up to 48 of yours. Click any part of the screen to change its colour.

| ![Mar de Vento](imagens/en/gerenciador-tema-mar-de-vento.png) | ![Visor](imagens/en/gerenciador-tema-visor.png) |
|---|---|
| Mar de Vento (Sea of Wind) | Visor |
| ![Colours](imagens/en/gerenciador-tema-cores.png) | ![Icons](imagens/en/gerenciador-tema-imagens.png) |
| Colours | Icons: 16 styles |
| ![Sound: the music and the button sounds](imagens/en/gerenciador-tema-som.png) | ![Vila Sombria](imagens/en/gerenciador-tema-vila-sombria.png) |
| Sound: the music and the button sounds | Vila Sombria |

In the game themes, the program can use the original picture and music: the music is taken from your own disc and the picture is downloaded at that moment, only to your PC and your card. They do not come with the program. Without them, the theme uses the art and music made for this project, which are the ones in the pictures.

### Wallpapers and music

What you choose shows and plays right away, and goes to the card already switched on. Your own pictures and songs are converted by themselves.

![Wallpapers and music](imagens/en/gerenciador-fundos.png)

### Console boot screen

Changes the colour of the cube and the name under it when the GameCube turns on, with [cubeboot](https://github.com/OffBroadway/cubeboot). The name can be text or a picture of yours.

![Console boot screen](imagens/en/gerenciador-abertura.png)

### Write to the card

Shows everything that will be added or replaced before writing. Every file is read back from the card and checked. The footer shows the percentage, the speed and the time left.

![Write to the card](imagens/en/gerenciador-gravar.png)

- Replaced files are kept in `%LOCALAPPDATA%\Swiss PT-BR\backups`. The program never deletes games from the card.
- If writing stops halfway, read the card again: it offers to clean up the incomplete files.

The full feature list is in the [Manager's guide](guias/gerenciador.en.md).

---

## 29. PicoBoot: cards that would not start

**The problem:** with PicoBoot, some SD cards land on the GameCube's stock menu, yet the same cards work fine once Swiss is open.

**The cause we found:** the loader stored in the Pico, the part that looks for `ipl.dol`, gives up on the first try when the card is slow to answer. Swiss keeps trying, so it reads the same card. cubeboot had the same flaw.

**What we did:** a loader that reads the card the way Swiss does and keeps trying, with a message on screen. It goes in two places:

| Where | What it solves | How to get it |
|---|---|---|
| In the Manager's cubeboot | The Pico reads the card, but the boot screen stops | **Console boot screen** page → **Install** |
| In the Pico itself, with `MGR-Cube-OS-PicoBoot-1.1.uf2` | The Pico never gets to read the card | Steps below |

> **Read this first.** Version 1.1 was tested **on one console only** (2026-12-24), where it started with a card that used to land on the stock menu. It is only for the **Raspberry Pi Pico (RP2040)** with the old wiring, the one used before firmware v0.4, with pins **GP6 and GP7 joined**. **It is not for the Pico 2.**
>
> Is your PicoBoot installed **without** the bridge between GP6 and GP7, as in every v0.4 or newer install? Then **do not flash this file**: it is for the old wiring. The cubeboot fix, in the first row of the table, works for you too.

### Boards and wiring

| Board | Old wiring (GP6 and GP7 joined) | New wiring (no bridge, v0.4 and newer) |
|---|---|---|
| Raspberry Pi Pico (RP2040) | Ready: version 1.1 | In development |
| RP2040-Zero | In development | In development |

Where it says "In development" there is no file from us yet: stay on the official PicoBoot firmware.

### First, without touching the Pico

1. Write the failing card with the Manager, with the boot screen (cubeboot) installed.
2. **Turn the console off and on.** Do not use Reset.
3. If it starts, or a MGR Cube OS message shows up, the Pico is reading the card and needs no change. If it lands on the stock menu with no message, go on.

### Flash the Pico

1. Download `MGR-Cube-OS-PicoBoot-1.1.uf2` from the [releases page](https://github.com/maniaco007/MGR-Cube-OS/releases/latest). Its SHA-256 is
   `7c6372c50204017ca5b3f572a3e44d3262d6f4719adf4909359f928393075af5`.
2. Unplug the console. If your install has no diode on the 3.3 V wire, disconnect that wire before using USB.
3. Hold the Pico's **BOOTSEL** button while plugging it into the PC. A drive called `RPI-RP2` shows up.
4. Copy the `.uf2` to it. The drive goes away by itself when done.
5. Unplug USB, reconnect the wire and turn the console on.

**To go back**, do the same with `picoboot.uf2` from [PicoBoot v0.3.1](https://github.com/webhdx/PicoBoot/releases/tag/v0.3.1). A failed flash does not brick the Pico: BOOTSEL mode is always there.

The file is webhdx's official [PicoBoot v0.3.1](https://github.com/webhdx/PicoBoot/tree/v0.3.1) with only the loader replaced. The loader is [gekkoboot](https://github.com/redolution/gekkoboot), by redolution, modified by us. Both projects use the GPL-2.0 licence. See also the [firmware guide](guias/picoboot.md). Tried it on another console or card? Tell us, whether it worked or not.

---

## 30. MGR Online, in development

The project's next step: the GameCube downloading covers, info cards, cheats, clips and the system update by itself over a network cable, with no PC in between.

> **It is not part of this version yet and there is nothing to download.** It works on the PC and in the emulator, but has never run on a console. It only joins MGR Cube OS after that test.

| Part | Status |
|---|---|
| Downloading over the network, with several connections | Ready; tested on the PC and in the emulator |
| Checking the signature and every file before use | Ready; tested |
| Updating the system from the console, keeping the previous one | Ready; tested in the emulator |
| Test with the network adapter on the console (SP1ETH, with ENC28J60) | Waiting for the adapter |
| Screen inside MGR Cube OS and website | After the console test |

How it was designed: a file changed along the way is refused, nothing is left half-written on the card, and a cover or cheat you already have is not replaced.

---

## Appendix A — SD card folder layout

```
swiss/
├── settings/
│   ├── global.ini            # global settings
│   ├── recent.ini            # recent list
│   ├── favorites.ini         # favorites
│   ├── playtime.ini          # play time
│   └── game/
│       └── <4-letter-ID>.ini # settings for a specific game
├── cheats/
│   ├── <6-letter-ID>.txt     # cheat codes
│   └── <6-letter-ID>.chtsel  # which cheats are enabled
├── covers/                   # covers, Standard view (96×128)
├── carousel/                 # covers, Carousel view (140×196)
├── carousel-3d/              # 3D boxes for the Carousel (140×196)
├── carousel-disc/            # discs for the Carousel (196×196)
├── info/                     # each game's info card (<6-letter-ID>.txt)
├── clips/                    # gameplay clips (.cmv) and their sound (.mp3)
├── manuals/                  # game manuals (.gxm)
├── themes/                   # themes (.ini), with their pictures (.tpl) and sounds (.snd)
├── wallpaper/                # extra wallpapers (320×240)
├── music/                    # background music (.mp3, up to 4 MB each)
├── backdrop.tpl              # default (rotating) background
├── saves/                    # Virtual Memory Card (VMC) files
└── patches/
    ├── apploader.img         # needed for IGR in "Apploader" mode
    └── ipl.bin               # needed for "Load GameCube Main Menu" on the Wii
```

---

## Appendix B — Master button table

### In the file browser
| Button | Action |
|---|---|
| A | Enter / go up / open / boot |
| B | Focus the bottom menu bar |
| X | Go up to the parent folder |
| Y | Toggle Name/Size sorting |
| Z | Manage file, or favorite the folder (on "..") |
| L / R | Page (or move the selection, in Carousel); **L** opens the manual when the game has one |
| START | Recent and Favorites (L/R switches) |
| C stick ←/→ | Switch the carousel style |
| C stick ↑/↓ | Switch the cover type (Carousel only) |
| L+A (in the Manage menu) | Confirm deletion |

### On the game confirmation screen
| Button | Action |
|---|---|
| A | Boot |
| L+A | Force a Clean Boot |
| B | Cancel |
| X | Game settings |
| Y | Cheats |
| START | Add to or remove from Favorites |
| Z | Load this game at startup |
| R | Verify disc integrity |
| L | Open the manual (when there is one) |

### In the Settings menu
| Button | Action |
|---|---|
| Left/Right | Change value |
| L/R | Switch category |
| Y | Show help tip |
| A | Confirm / edit (text, date, etc.) |
| B | Leave (if something changed, it asks whether to save) |

### In addresses and numbers
| Button | Action |
|---|---|
| D-pad/analog stick | Left/right: choose the digit. Up/down: change it (hold to go faster) |
| A | Save |
| X | Clear (IP only) |
| B | Cancel |

### On the on-screen keyboard
| Button | Action |
|---|---|
| D-pad/analog stick | Move between keys |
| A | Type the key |
| Y | Erase |
| X | lowercase ↔ UPPERCASE |
| L/R | Move the cursor in the text |
| START | Save |
| B | Cancel |

---

## Appendix C — Technical notes and caveats

Things found while reading the code that are worth noting for anyone working on the project:

- **Network passwords (FSP/FTP/SMB) are stored in plain text** in `global.ini` — they're only masked on screen.
- In the **Manage File** menu, the "Hide/Unhide" option (L button) actually uses the same permission check as "Rename" in the code, not a check of its own — it works in practice, but it's an inconsistency that could cause subtle bugs on devices that only support one of the two.
- In the device selector, when using "Copy/Move" and picking a destination device that doesn't support writing, the A button does nothing visible (no error feedback) — a `TODO` in the code confirms this case isn't handled.
- **History**: for a while, this fork had a button-combo selector for IGR (an "In-Game Reset Combo" option with 6 combos to choose from). Tests on real hardware isolated this change as the cause of a regression that broke IGR entirely, even though static analysis of the code found no concrete bug. The feature was removed and IGR went back to the original fixed combo (A+Z+Start), as of the commit that removes it.
- **Fixed (PT-BR interface)**: the *values* of several settings (not the labels, which were already translated) came from fixed English lists and were never translated. They are now all translated when drawn; the lists stay in English because they are also used to save and read the `.ini`.
- **Virtual Memory Card and Audio Streaming at the same time (e.g. Crazy Taxi) — fixed in this fork.** In the original Swiss, on SD/FAT devices the hypervisor runs only **one** emulation mode at a time, and Audio Streaming takes priority: every game flagged in the internal database as streaming audio from the disc (about 200 titles, among them Crazy Taxi, Mario Kart: Double Dash!!, Pikmin and Star Fox Adventures) ends up **without a Virtual Memory Card** with "Emulate Audio Streaming" on "Auto" (the default) or "On" — the game simply sees no card at all ([emukidid/swiss-gc#493](https://github.com/emukidid/swiss-gc/issues/493)). The cause is space: the whole hypervisor has to fit in 9216 bytes of low memory (`0x80000C00–0x80003000`), and the build with both features goes over by 670 to 960 bytes. This fork builds that version in **two parts**: the usual one, in low memory, and a ~1.5 KB piece (the audio decoding and the memory card protocol) at the top of RAM, in the area the game is already told not to use — the same place where Swiss puts each game's patches. Result: with "Emulate Memory Card" on, games with disc audio keep the music **and** the saves. Cost: ~1.5 KB of the game's RAM, on top of the ~9 KB that Audio Streaming already used. Caveat: saving while music plays writes to the same SD card the audio is read from, which can cause a short audio dropout. (Before this, Crazy Taxi shipped with Audio Streaming off by default as a workaround; that was removed and it has music again.)
- **Still applies**: "Emulate Read Speed" and "Emulate Broadband Adapter" still don't combine with the Virtual Memory Card — with either of them on (and no Audio Streaming in the game), the Virtual Memory Card is disabled. Example: Tales of Symphonia ships with "Emulate Read Speed" on by default; to use the Virtual Memory Card with it, turn that option off for that game only (X on the game's screen).
- **Menus cut off on CRT TVs — fixed in this fork.** Swiss lays the menus out edge to edge in 640×480 (the title bar starts on line 17, the menu bar runs down to the last line and the button labels sit a few pixels from the bottom edge), and it also stretches the picture to 704 of the 720 pixels of the line. Since a CRT TV usually hides 3% to 7% of each edge (*overscan*), parts of the menus disappear. "Screen Position" doesn't fix it: it only moves the picture horizontally, and with 704 of 720 pixels there are only about 8 to spare on each side. The **Interface Size** option (Settings → Appearance, from 80% to 100%) shrinks everything evenly in the 2D projection used by all of Swiss's drawing and clips whatever would fall outside the shrunk area — no screen had to be laid out again. The wallpaper is drawn larger, so it still fills the whole screen. At 100% (the default) the drawing is identical to the original, and games are not affected (they have their own "Force Horizontal Scale" and "Force Vertical Offset"). Below 100% the text gets slightly softer, which isn't noticeable on a CRT. It is saved in `global.ini` as `InterfaceSize=`.
