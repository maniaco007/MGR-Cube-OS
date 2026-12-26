# Memory Card Manager

🇺🇸 **English** · 🇧🇷 [Português](cartao-de-memoria.md)

The Memory Card Manager is a tool inside Swiss for viewing, copying, exporting, importing and organizing your GameCube saves — both on physical Memory Cards (Slot A and Slot B) and on **Virtual Memory Cards** (VMC), which are whole memory cards emulated as a single file on your SD card.

> Button and menu names below are the ones Swiss shows with **Swiss Language** set to **English** (Settings → Appearance).

## Contents

- [How to open it](#how-to-open-it)
- [Screen overview](#screen-overview)
- [Browsing the card shelf](#browsing-the-card-shelf)
- [The details panel (a card's saves)](#the-details-panel-a-cards-saves)
- [Actions menu (what you can do with a save)](#actions-menu-what-you-can-do-with-a-save)
- [Creating a Virtual Memory Card (VMC)](#creating-a-virtual-memory-card-vmc)
- [Renaming a Virtual Memory Card](#renaming-a-virtual-memory-card)
- [Deleting a Virtual Memory Card](#deleting-a-virtual-memory-card)
- [Library: all your saves, by game](#library-all-your-saves-by-game)
- [Backups on the SD card](#backups-on-the-sd-card)
- [Assigning a Virtual Memory Card to a game](#assigning-a-virtual-memory-card-to-a-game)
- [Important warnings](#important-warnings)
- [Quick controls reference](#quick-controls-reference)

## How to open it

On the Swiss main screen, open the bottom menu bar and select the **Memcard** button (the memory card icon, next to Reload/Info/Settings). The manager's screen is titled **Save Manager**.

## Screen overview

![A card's saves](../imagens/en/cartao-saves.png)

The Manager has two views, which you can switch between at any time with the **X** button:

- **Cards** (the default view): shows a shelf of cards on the left and the contents of the selected card on the right.
- **Library**: shows all your saves grouped by game, no matter which card or VMC they're on.

## Browsing the card shelf

The shelf (the left panel, titled "Cards") lists, in this order:

1. **Slot A** — the physical Memory Card in Slot A.
2. **Slot B** — the physical Memory Card in Slot B.
3. All your **Virtual Memory Cards** (whole-card `.raw`/`.gci` files, stored in `swiss/saves/` on your SD card).
4. **Create New...** — creates a new Virtual Memory Card.

A small green dot next to the name means that card is present/connected; gray means it's missing (this only applies to Slot A/B — Virtual Memory Cards always show up as long as the file exists on the SD card).

With the cursor on the shelf:

- **Up/Down** — moves between the items on the shelf.
- **A** or **Right (→)** — opens the selected card, loading its saves into the details panel on the right.
- **Y** — opens the options for the selected Virtual Memory Card: **Rename...** or **Delete** (it doesn't work on Slot A/B — Swiss doesn't rename or "delete" physical cards).
- **X** — switches to the Library view.
- **B** — leaves the Memory Card Manager and goes back to the Swiss menu.

## The details panel (a card's saves)

When you open a card from the shelf, the right panel shows a grid with the icon of each save stored on it, under a header with the card's name and its free space (e.g. "42/64 free").

Below the grid, when a save is selected, you see: the game's name, the number of blocks it uses and the save file's internal name.

With the cursor on the details panel:

- **D-pad / analog stick** — moves between the saves in the grid.
- **A** — opens the actions menu for the selected save.
- **Left on the first column, or B** — moves the focus back to the shelf.
- **X** — switches to the Library view.

## Actions menu (what you can do with a save)

![The actions menu](../imagens/en/cartao-acoes.png)

Pressing **A** on a selected save opens a menu with up to 5 options (some are disabled depending on the context):

| Action | What it does |
|---|---|
| **Copy...** | Copies the selected save to another destination — the other physical slot or another Virtual Memory Card. Then pick the destination from the list that appears. |
| **Export to SD (.gci)** | Saves a copy of the save as a standalone `.gci` file in `swiss/saves/` on your SD card — handy for keeping an individual backup outside of any card. |
| **Import from SD (.gci)** | Opens the **Backups** browser (loose `.gci` files on the SD card) so you can pick a save to bring back to this card. Only available if there's a card present to receive the save. |
| **Delete** | Erases the save from the current card, after you confirm. |
| **Assign to game...** | (Virtual Memory Cards only) Sets this VMC as the default card for the game that owns the selected save — see [Assigning a Virtual Memory Card to a game](#assigning-a-virtual-memory-card-to-a-game). |

Use **Up/Down** to move through the menu, **A** to confirm the option and **B** to cancel and close the menu.

### Overwrite or keep both, when exporting

If a `.gci` file with the same name already exists in `swiss/saves/` when you export, Swiss asks:

- **A: Overwrite** — replaces the existing file.
- **X: Keep Both** — saves the new one with a number in its name (e.g. `GALE01 (2).gci`).
- **B: Cancel** — cancels the export.

## Creating a Virtual Memory Card (VMC)

Select **Create New...** on the shelf and press **A**. A creation screen appears where you can choose the size of the new card:

| Size | Usable blocks |
|---|---|
| 512KB | 59 blocks |
| 1MB | 123 blocks |
| 2MB | 251 blocks |
| 4MB | 507 blocks |
| 8MB | 1019 blocks |
| 16MB | 2043 blocks (default) |

- **L/R** or **Left/Right** — changes the selected size.
- **A** — creates the card with the chosen size.
- **B** — cancels.

The new Virtual Memory Card is saved as `swiss/saves/Card_NNN.<region>.raw` and shows up on the shelf automatically, already selected.

## If the card is damaged

When you open a Virtual Memory Card that isn't formatted, Swiss asks whether to format it. **A** formats it and erases everything on it; **B** goes back without changing anything.

The **automatic** cards are created already formatted the first time a game needs them. Before each game, Swiss also sets the card's ID on the console, which games check before accepting the card. If there is a real memory card in the slot, that ID is left alone.

## Renaming a Virtual Memory Card

With the cursor on a Virtual Memory Card on the shelf, press **Y** and pick **Rename...**. This opens an editor driven by the D-pad, with no on-screen keyboard:

- **Up/Down** — changes the highlighted letter (A, B, C… then digits, `-`, `_` and space).
- **Left/Right** — moves to the previous/next letter. To type at the end of the name, move to the empty slot after the last letter and press Up.
- **X** — switches the highlighted letter between upper and lower case.
- **Y** — deletes the highlighted letter.
- **L/R** — uses a game's name: from the games assigned to this card and the games with saves on it (accented letters become plain letters, symbols become spaces).
- **A** — saves. **B** — cancels.

Holding the D-pad or **Y** repeats the action. The analog stick works too.

Only the name itself can be edited (up to 24 characters): the region and extension, such as `.USA.raw`, stay as they are. If a card with that name already exists, Swiss warns you and changes nothing. Games assigned to the card (see [Assigning a Virtual Memory Card to a game](#assigning-a-virtual-memory-card-to-a-game)) are pointed at the new name automatically.

The **automatic** cards — `MemoryCardA` and `MemoryCardB` — can't be renamed. Games with **Memory Card A / B** set to "Auto" look for these files by their fixed name (`MemoryCardA.<region>.raw`); if the name changed, the game would create a new, empty card and report the card as corrupted. To give a game's saves a name of their own, create a new card and assign it to the game.

## Deleting a Virtual Memory Card

With the cursor on a Virtual Memory Card on the shelf, press **Y** and pick **Delete**. If that VMC is assigned to any game (see the next section), Swiss tells you which games use that card before you confirm. Hold **L + A** to confirm the deletion, or press **B** to cancel. L counts whether it is clicked or just pulled, as long as both buttons are held at the same time. This erases **every save on that card** — it can't be undone.

The automatic cards (`MemoryCardA` and `MemoryCardB`) come back, empty, when you start a game that uses them.

## Library: all your saves, by game

![The Library](../imagens/en/cartao-biblioteca.png)

Press **X** anywhere on the Cards screen to open the **Library**. Here the saves from all your Memory Cards and Virtual Memory Cards appear together, grouped by game — handy for quickly finding every save of a specific game without opening card after card.

- Left panel (**Games**): lists every game that has at least one save on some card/VMC, or a loose backup on the SD card.
  - **Up/Down** — moves through the list of games.
  - **A** or **Right (→)** — opens that game's list of saves.
  - **B** — leaves the Library and goes back to the Cards view.
- Right panel (**the selected game's saves**): lists that game's saves on cards/VMCs, followed (if there are any) by a separate **SD Backups** section with that game's loose `.gci` files.
  - **Up/Down** — moves through the list of saves (it skips the "SD Backups" divider line).
  - **A** — opens the actions menu for the selected save (Copy to..., Rename/Export, Delete/Delete backup).
  - **Left (←)** — moves the focus back to the Games list.

## Backups on the SD card

"Backups" are loose `.gci` files in `swiss/saves/` on the SD card (created with **Export to SD**, or by older versions of Swiss). You can reach them in two ways:

1. Through the **Import from SD (.gci)** action in a card's actions menu — it shows the backups available to import back.
2. Through the **Library**, in a game's "SD Backups" section — here you can **Rename**, **Duplicate** or **Delete** a backup, as well as import it, without going through a card first.

## Assigning a Virtual Memory Card to a game

When you use **Assign to game...** on a save from a Virtual Memory Card, Swiss suggests a slot (Slot A or B, with an initial guess based on the file name) — use **L/R** to switch between Slot A and Slot B before confirming with **A**, or press **B** to cancel. Once confirmed, that VMC becomes the default card for that specific game. The next time you play that game through Swiss, it will use that Virtual Memory Card automatically, without you having to select it every time.

The same setting can also be adjusted later, game by game, on the game's settings screen (**Memory Card A / B**).

### Two cards in the same game

You can keep as many Virtual Memory Cards as you like in `swiss/saves/`, but each game sees at most two at a time: one in Slot A and one in Slot B.

1. In **Settings**, set **Emulate Memory Card** to **Yes**.
2. On the shelf, use **Create New…** to make the cards.
3. In the game's settings, pick one card in **Memory Card A** and another in **Memory Card B**.

On **Auto**, the game uses `MemoryCardA` and `MemoryCardB`, shared by every game of the same region. If the SD card sits in an adapter in Slot A or B, that slot can't be emulated; with SD2SP2, both work.

## Important warnings

- **Never remove the physical Memory Card** during a read, write, delete or format operation — the screen shows a notice ("Writing save...", "Reading save...", etc.) while it's happening. Removing the card at that moment can corrupt its data.
- Deleting a save or a Virtual Memory Card **can't be undone**. Always check the name before confirming with **L + A**.
- A physical Memory Card with corrupted data will be offered for formatting — formatting **erases every save on that card**.

## Quick controls reference

| Screen / Context | Button | Action |
|---|---|---|
| Card shelf | Up/Down | Navigate |
| Card shelf | A / Right | Open card / Create new VMC |
| Card shelf | Y | Virtual Memory Card options (Rename / Delete) |
| Card shelf | X | Go to the Library |
| Card shelf | B | Leave the Manager |
| Details panel | D-pad/Analog stick | Navigate saves |
| Details panel | A | Open the actions menu |
| Details panel | Left (on the 1st column) / B | Back to the shelf |
| Actions menu | Up/Down | Navigate options |
| Actions menu | A | Confirm option |
| Actions menu | B | Cancel |
| VMC creation | L/R or Left/Right | Change size |
| VMC creation | A | Create |
| VMC creation | B | Cancel |
| Rename VMC | Up/Down | Change the letter |
| Rename VMC | Left/Right | Move between letters |
| Rename VMC | X | Upper/lower case |
| Rename VMC | Y | Delete the letter |
| Rename VMC | L/R | Use a game name |
| Rename VMC | A | Save |
| Rename VMC | B | Cancel |
| Assign to game | L/R | Switch between Slot A and Slot B |
| Assign to game | A | Confirm |
| Assign to game | B | Cancel |
| Library (Games) | Up/Down | Navigate games |
| Library (Games) | A / Right | View the game's saves |
| Library (Games) | B | Back to Cards |
| Library (Saves) | Up/Down | Navigate saves/backups |
| Library (Saves) | A | Open the actions menu |
| Library (Saves) | Left | Back to the Games list |
| Any delete confirmation | Hold L + A | Confirm deletion |
| Any delete confirmation | B | Cancel |
