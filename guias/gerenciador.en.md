# MGR Cube OS · SD Manager

[Versão em português](gerenciador.md)

Windows program that prepares a GameCube SD card for MGR Cube OS, our PT-BR Swiss.

- **Games:** reads the card, identifies each game by its disc ID and adds yours: **Add folder…** takes every game inside it and its
  subfolders (`.iso`, `.gcm`, `.tgc`, `.fdi`). `Ctrl`, `Shift` and `Ctrl+A` select several; `Delete` or **Drop from list** drops them all.
- **Converter:** GameCube `.7z`, `.zip` and `.rar` (one game inside; split `.rar` too), `.rvz`, `.wia`, `.gcz` and `.ciso` files join the list like the others and become `.iso` straight on the card when
  writing. **Add folder…** skips archives under 3 MB (emulator ROMs); **Files…** accepts them. It takes no space on the PC, and the original file is not changed. Wii games are left out: the GameCube can't run them.
- **Replace a game on the card:** add a copy of the same game with **Files…** (a translated or fixed one, for example) and the program asks
  whether to put it in its place. The one on the card goes to the backup first.
- **List:** click a column title to sort and its ▾ (or right-click) to filter.
- **Space:** next to the card, the program shows its size, how much is free, how much the list will take and how much is left. It warns
  as soon as the games stop fitting. When you add a folder, it tells you how much it adds up to.
- **Preview:** cover, 3D box, disc, clip and manual of the selected game, inside the program.
- **Rename…:** gives each game its database title (`Title`, `Title [ID]` or `Title (Region)`), in one folder per game, loose in `games/`
  or where they already are. It shows before and after, keeps both discs together, fixes recents, favourites and autoload, and can be
  undone. PC games show in green and go to the card with the chosen name when writing; the file on the PC
  does not change.
- **Covers:** box front, 3D box and disc, from the cover database, in both Swiss sizes (carousel and list). All three always go,
  and the C stick switches between them on the carousel. You can pick another one, upload your own image or use no cover.
- **Info card:** genre, year, players and developer of each game, which Swiss shows on screen.
- **Clips:** **Fetch clips** downloads each game's video from [ScreenScraper](https://www.screenscraper.fr/) and converts it into a
  12-second clip with the sound of the game (about 7 MB) for Swiss. The sound goes in an `.mp3` beside it and is
  turned off on the console, in Settings > **Clip Sound**. Clips written before this are silent: fetch them again to get sound. **Clip from PC…** uses a file of yours. The converter is inside the `.exe`.
- **Manuals:** in the preview's **Manual** tab, **Fetch manual** downloads the one in the database (over 360 games) or searches
  [archive.org](https://archive.org/), and **Manual from PC (PDF)…** converts a file of yours. Sheets with two pages are split: one
  page per picture, wide enough to read without zooming. In Swiss, the **L** button opens the manual.
  Manuals written before this get better if you fetch them again.
- **Cheats:** the database's codes always go along for games that have none. **Edit cheats…** switches them on and off,
  edits names and codes, creates, deletes, imports `.txt` (Gecko) or Dolphin `.ini` and searches online. It shows how much fits (5,448
  bytes enabled) and warns when a code still has `XX` instead of a value. Whatever was on the card is backed up before being replaced.
  Identical codes go in only once, and the level goes into the name when names repeat ("Episode IV: Chapter 1 - Story Unlocked"). Test
  codes and the ones with `XX` are under **Show advanced**: they only go to the card if you switch them on. If the card was written
  before this, the Games page shows **✓ clean**: enabled cheats stay enabled.
- **Apps:** emulators and tools for the console. Pick them in the list and click **Download selected**: FCE Ultra GX (NES), Snes9x GX
  (SNES), Visual Boy Advance GX (GB, GBC and GBA), Genesis Plus GX (Mega Drive, Sega CD, Master System and Game Gear), CubeSX (PS1),
  Not64 (N64), GCMM (memory card saves) and CleanRip (disc dumping). Each one comes from its author's GitHub page, in the newest
  version, and is checked by SHA-256; none is inside the program. **Add from PC…** takes any other `.dol`, loose or in `.zip`,
  `.7z` or `.rar`. Name, author, description, banner and cover come ready, and you can change all of them. **Add ROMs…** copies your
  games to the folder the emulator reads. On the card each app lives in `apps/<folder>`, with `default.dol` and `opening.bnr`: it
  shows with a banner in Swiss and cubeboot. Apps already on the card can be edited too.
- **System:** installs or updates Swiss under the name your console looks for (`ipl.dol`, `KUNAIGC/ipl.dol`, `AUTOEXEC.DOL` or `boot.dol`).
  For CUBE ODE and GC Loader, it builds `boot.iso` on the spot, with your theme in it.
  On the others, the file the in-game reset (A+Z+Start) uses to return to Swiss goes along. The page warns you
  when the file that starts the console is missing from the card.
- **Swiss theme:** six built in, eight inspired by games and up to 48 of yours on the card. The console screen is shown beside them with your own games: click any part of it
  to change its colour. Title text, wallpaper, pictures, music and sounds can be changed too. The `.dol` with the theme is built by itself when writing;
  with **Take all my themes**, you switch between them in Settings > Theme on the console. The whole theme
  is also kept on the card and stays when Swiss is updated.
  - **Game themes:** Mar de Vento, Ilha do Sol, Casa Assombrada, Visor, Jardim Secreto, Corrida Zero, Vila Feliz and Vila Sombria, with
    the game's original picture and music. The 18 icons, the colours and the button sounds are this project's, in the style of each game.
  - **Original music and picture:** the program fetches them by itself, when the themes page opens and again when writing. The official
    picture comes from LaunchBox; the music is taken from the game's disc, if the game is in your list or on the card. If one is missing,
    the page says which, and **Show the games folder…** searches a folder without adding its games to the list. The disc's other songs show
    up in the **Sound** tab. Animal Crossing's music comes from the game's video, because it is not on the disc as a recording. That
    material does not come with the program: it stays on your PC and your card only. Until it arrives, the theme uses the picture and
    the music made for this project.
  - **Icons:** 16 colour styles, applied in one go. You can swap a single one for a picture of yours or put all of them back.
  - **Sound:** pick the theme's music and button sounds. **Choose from PC…** uses a song of yours. On the console, the music and the
    sounds are turned off in Settings > Appearance. Choosing another theme brings its wallpaper and music; you can then change each one on its own.
- **Wallpapers and music:** what you choose shows and plays right away, at the console's volume, and goes to the card already switched on.
  It also sets the list type, the carousel look (Showcase, Fan, Shelf or Classic), its cover and the interface size. Songs in other formats or over 4 MB are converted.
  **✎ Rename** renames a wallpaper or a song, and the setting and themes that use it follow.
- **Console boot screen:** cube colour and lettering with [cubeboot](https://github.com/OffBroadway/cubeboot), with a colour table and a
  preview. The lettering can be text in any colour or an image, which keeps its own colours. The console gives it a 328 × 40 strip: the
  margin around the drawing is trimmed, and wide, short images look bigger. **Install** puts cubeboot in `ipl.dol` and Swiss in `boot.dol`; **Colour and lettering only** writes just `cubeboot.ini`
  (FlippyDrive, or cubeboot already installed). Any button shortcuts you have in it stay.
- **Updates:** looks for a new version at startup (can be turned off in Help), checks the SHA-256 and keeps the previous program.
  New covers, manuals and cheats in the database show up when the program opens, with nothing to update.

Apart from renaming something already on the card (games, wallpapers and songs), which acts as soon as you confirm, nothing reaches the card without going through the **Write to the card** page, which shows the plan. Every file is read back from the card itself
and checked after writing, and the footer shows the percentage, the speed and the time left. Replaced files are kept in `%LOCALAPPDATA%\Swiss PT-BR\backups`, and the program never deletes games from the card.
**File > Delete old backups…** frees the space on the PC and keeps the 3 newest.

If writing or renaming stops halfway (power cut, card pulled out), read the card again: the program offers to restore the previous
names and to delete the incomplete files. If the card in the reader is not the one that was read, it does not write. When something
fails, the details are in **Help > Open the error log**.

The card must be FAT32 or exFAT. Windows Explorer can't format large cards as FAT32.

A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project
