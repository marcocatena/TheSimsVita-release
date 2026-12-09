# The Sims for PS Vita (unofficial port)

A native PS Vita engine that plays **The Sims** (2000), with all seven expansion packs, from
**your own copy of the game's files**. It isn't an emulator and not a PC port: a new engine, written
for the Vita, that reads the original game's data and runs the game's own code for the Sims and their
objects.

The download contains no game data: you copy the folders from your own install of
**The Sims Legacy Collection** or **The Sims Complete Collection** to the Vita's memory card.

> If something doesn't work, please report it (see [Reporting a problem](#reporting-a-problem)).

## Screenshots

| | |
|---|---|
| ![The neighbourhood](screenshots/01-neighbourhood.jpg) | ![Live mode](screenshots/02-live-mode.jpg) |
| The neighbourhood | Live mode |
| ![A pie menu](screenshots/03-pie-menu.jpg) | ![Buy mode](screenshots/04-buy-mode.jpg) |
| A pie menu | Buy mode |
| ![Build mode](screenshots/05-build-mode.jpg) | ![Pets](screenshots/06-pets.jpg) |
| Build mode | Pets (Unleashed) |
| ![Downtown](screenshots/07-downtown-diner.jpg) | ![Vacation Island](screenshots/08-vacation-island.jpg) |
| Downtown (Hot Date) | Vacation Island |
| ![Old Town](screenshots/09-old-town.jpg) | ![Studio Town](screenshots/10-studio-town.jpg) |
| Old Town (Unleashed) | Studio Town (Superstar) |
| ![Magic Town](screenshots/11-magic-town.jpg) | ![A message](screenshots/12-message.jpg) |
| Magic Town (Makin' Magic) | The game's messages |
| ![Gameplay modifiers](screenshots/13-gameplay-modifiers.jpg) | ![The controls guide, buttons](screenshots/14-controls-buttons.png) |
| Optional gameplay modifiers | The controls guide: what every button does |
| ![The controls guide, touch screen](screenshots/15-controls-touch.png) | ![Vacation Island's map](screenshots/16-vacation-island-map.jpg) |
| The controls guide: taps, holds and gestures | Vacation Island's map |

All taken on a PS Vita, at its own 960 × 544.

## Features

- **The whole game:** the base game plus Livin' Large, House Party, Hot Date, Vacation, Unleashed,
  Superstar and Makin' Magic, with their objects, Sims, careers and events.
- **An interface made for the Vita:** live, buy and build mode rebuilt around the touch screen and
  the Vita's face buttons and sticks, not a PC mouse. Point with the left stick and press ✕, or just
  tap; pie menus you can steer with the stick; catalogues in a side panel you page through with L / R;
  pinch to zoom and twist to rotate; the right stick moves the view. A bar along the bottom always
  shows what each button does right then. Remastered mode buttons, a battery saver setting, and up to
  60 fps (or a steady 30, your choice).
- **Catalogue search** in buy and build mode: by name, kind or description, in every language.
- **Eyedropper** in build mode: pick up a wall, floor or terrain from the lot and keep laying it.
- **Follow a Sim:** hold their portrait and the camera follows them.
- **A controls guide** in Options › Controls, and a bigger live panel for easier tapping.
- **Saves:** every lot saved on the memory card, with autosave.
- **Ad hoc Share:** send a lot, with its family, from one Vita to another nearby (no internet
  needed). Custom content used on the lot can go with it. From the internet button on a town's map.
- **To and from the PC game:** export a family or a lot from any town's map for the PC game, and
  import the PC game's family and lot files on the Vita (see
  [Moving families and lots between the Vita and the PC](#moving-families-and-lots-between-the-vita-and-the-pc)).
- **Eighteen languages:** English (US and UK), French, German, Italian, Spanish, Dutch, Danish,
  Swedish, Norwegian, Finnish, Portuguese, Polish, Japanese, Chinese (Simplified and Traditional),
  Korean and Thai, with the game's own fonts for each. The game asks at its first start; change it
  later in Options › Game › Language.
- **Custom content:** the install's own `Downloads` are read, and more can be added in
  `ux0:data/TheSimsVita/Downloads` (see [Files on the memory card](#files-on-the-memory-card)).
- **Optional gameplay modifiers** (all off unless you choose them; see
  [Gameplay modifiers](#gameplay-modifiers)).
- **A cover in RetroFlow Launcher:** if RetroFlow is installed, the game puts its cover in RetroFlow's
  covers folder when it starts (a cover you've added yourself is kept). Rescan your games in RetroFlow
  once to see it.

## What you need

- A PS Vita or PS TV with **HENkaku / Ensō** (any firmware that runs homebrew) and **VitaShell**.
- **The shader compiler** `ur0:data/libshacccg.suprx`. If you've installed other vitaGL ports, you
  already have it. If not, install [ShaRKF00D](https://github.com/Rinnegatamante/ShaRKF00D/releases),
  run it and choose to extract the compiler.
- **The Sims Legacy Collection** (Steam or the EA app) or **The Sims Complete Collection** (the
  2005 discs), installed on a PC.
- About **3 GB free** on the Vita's memory card (`ux0:`).

The Complete Collection has been tested on PC and gives the same game as the Legacy Collection.
A player reports that **The Sims 8 in 1** bundle works as well (not tested by us).
Other editions (the original discs with the expansion packs installed one by one) have not been
tested.

## Installing

1. **Download** `TheSimsVita-vX.Y.vpk` from the [latest release](../../releases/latest).
2. **Find your game's install folder** on the PC. In Steam: right-click The Sims Legacy Collection ›
   Manage › Browse local files. Usually
   `C:\Program Files (x86)\Steam\steamapps\common\The Sims Legacy Collection`. The Complete
   Collection's is usually `C:\Program Files (x86)\Maxis\The Sims`.
3. **Copy the game's files to the Vita.**
   1. Connect the Vita: start VitaShell and press **SELECT**. The Vita's memory card shows up as a
      drive on the PC (USB mode; VitaShell's settings can turn SELECT to FTP instead, for Wi-Fi).
   2. On the memory card, make the folder `data/TheSims` (that's `ux0:data/TheSims/`; `ux0:data`
      already exists).
   3. Copy **every folder** from the install folder into it: `GameData`, `SoundData`, `ExpansionPack`
      … `ExpansionPack7`, `UserData` … `UserData8`, the `Template…` folders and the rest, about 3 GB.
      The files beside the folders (`Sims.exe`, the `.dll` files) aren't needed.

   Check: the file `ux0:data/TheSims/GameData/UIText.iff` must exist (not
   `ux0:data/TheSims/The Sims Legacy Collection/GameData/UIText.iff`).

   When the copy is done, close VitaShell's USB connection screen before starting the game.
4. **Install the VPK:** copy it to the Vita (e.g. to `ux0:`), open it in VitaShell and press **✕**.
5. **Start it** from its bubble. The **first start indexes the game's files: about 5 minutes**,
   with a loading screen. Later starts are quick. (It indexes again, once, whenever the files in
   `ux0:data/TheSims` change, e.g. after copying in a folder you'd missed.)

## Updating

Install the new VPK over the old one. Your saves and options are kept: they live in
`ux0:data/TheSimsVita/`, not in the app.

## Controls

| | Pad | Touch |
|---|---|---|
| Move the pointer | Left stick | — |
| Interact / choose | ✕ | Tap |
| Cancel the Sim's action / back | □ / ○ in menus | Tap the action's icon |
| Game speed, pause | ○ | Tap the clock |
| Next Sim | SELECT | Tap a face |
| Options | START | The ⋯ button |
| Move the view | Right stick (or the pointer at the screen's edge) | Drag |
| Rotate | L / R | Two-finger twist |
| Zoom | D-pad ← / → | Pinch |
| Floor up / down | D-pad ↑ / ↓ | — |
| Live, buy and build mode | △ (in turn) | The mode buttons |
| Walls down, cut away, up | □ twice | — |
| Follow a Sim | — | Hold their face |

The bar along the bottom always shows what the buttons do at that moment.

## Options

START opens the options: the view (walls up, cut away, down, roofs), music and sound volumes, pointer
and camera speed, free will, hints and more, saving, and going back to the neighbourhood.

- **Language:** asked for at the first start; after that in Options › Game › Language (restart the
  game for a change to take effect; the first start in a new language indexes the game's files again).
- **Live panel size:** Options › Display › Live panel size: 1x, 1.2x or 1.5x, for bigger buttons.
- **Voice volume:** Options › Sound has its own slider for the Sims' voices, beside music, sound
  effects and ambience.
- **Controls guide:** Options › Controls › Controls guide shows what every button, tap and gesture does.
- **FPS counter:** Options › Display › FPS counter shows or hides the frame rate at the top of the
  screen.
- **Frame rate:** Options › Display › Frame rate: **Target 60 fps** (the default; a busy lot runs what it
  can) or **30 fps capped** (steadier, and easier on the battery).
- **Edge scrolling:** Options › Controls › Edge scrolling: on (the default), the view moves when the pointer
  reaches the edge of the screen; off, only the right stick and touch move it.

### Gameplay modifiers

Options › Game › Gameplay modifiers. Ways to play that differ from the original game, each at its
original setting unless you change it; **Set to Default** puts them all back.

| Modifier | Settings |
|---|---|
| Friendships fade | original, half as fast, never |
| Friendship gains | original, double, triple |
| Mood degradation | original, slow, slower |
| Bills | every 3 days (original), every 4, 5, 6 or 7 days, off |
| Plant life span | original, x2, x5, immortal |
| Sim density (community lots) | high (original), medium, low |
| Stray pets visit | on, off |
| Critters (El Bandito the raccoon, the skunk) | on, off |
| Community bug fixes | on, off: fixes for bugs in the original game that the community made as patch files, done in the engine |
| Kids make quick meals | off (original), on: children make a quick meal from the fridge and cook it in a microwave or toaster oven, after the community's mod |

## Moving families and lots between the Vita and the PC

The Vita's saves (`ux0:data/TheSimsVita/saves/`) are in the port's own format, so the PC game can't
open them directly. Families and lots move between the two as the PC game's own files, the same ones
its Import and Export buttons use.

On the PC, the game keeps them in its `UserData` folder (the folders `Export`, `Import` and `Houses`):

- Legacy Collection: `%USERPROFILE%\Saved Games\Electronic Arts\The Sims 25\UserData\`
- Complete Collection: `UserData` in the install folder, usually `C:\Program Files (x86)\Maxis\The Sims\UserData\`

Connect the Vita as in [Installing](#installing) (VitaShell, **SELECT**) to copy files.

### From the Vita to the PC

1. On the Vita, open the map of the town the lot is in and press the **Export** button on its bar.
   Choose the lot.
2. The game writes the file to `ux0:data/TheSimsVita/Export/` and says what to do with it:
   - a lot with a family: `<Family>_<number>.FAM` (Magic Town's families: `.MTF`). Copy it into the
     PC game's `UserData\Import` folder and use **Import Family** on the PC;
   - a lot nobody lives on: the PC game's lot file for its town, e.g. `L21.dtl` for a Downtown lot.
     Copy it into the PC game's `UserData\Import` folder and use the Import button on that town's
     map on the PC.

The file carries the house as it stands on the Vita: walls and wall coverings, floors, fences,
terrain, grass, pools and water, with the objects and the family, and the lot's own pictures.

### From the PC to the Vita

1. On the PC, the game writes a family's file each time its lot is saved:
   `UserData\Export\<Family>_<number>.FAM`. A town's Export button writes that town's lot files.
2. Copy the file to `ux0:data/TheSimsVita/Import/` on the Vita (make the folder if it isn't there).
3. On the Vita, open the map it belongs to: the neighbourhood for families and its own lots,
   otherwise the lot's town (Magic Town for `.MTF` families). The **Import** button on its bar
   lights up when a file is waiting: press it, and the game shows what it will bring in and where
   (a family living there is moved out to the family bin) and asks before doing it. With no file
   waiting, the same button undoes the last import.

### Backing up the Vita's saves

Copy the whole `ux0:data/TheSimsVita/saves/` folder to the PC. To restore, quit the game and copy
it back.

## Files on the memory card

| Where | What |
|---|---|
| `ux0:data/TheSims/` | Your copy of the game's folders (only read) |
| `ux0:data/TheSimsVita/saves/` | Your saved lots and neighbourhoods. **Back this folder up**; delete a lot's `.sav` to start it afresh |
| `ux0:data/TheSimsVita/options.txt` | Your options |
| `ux0:data/TheSimsVita/Downloads/` | Optional: more custom content (`.iff` / `.far` objects, skins, walls, floors), read at every start |
| `ux0:data/TheSimsVita/Export/` | Families and lots exported for the PC game (copy them to the PC game's `UserData/Import`) |
| `ux0:data/TheSimsVita/Import/` | Families and lots from the PC game: the Import button on a map's bar brings them in |
| `ux0:data/TheSimsVita/index*.cache` | The index of the game's files, one per language (made again if deleted) |
| `ux0:data/TheSimsVita/log.txt` | The last session's log; earlier ones are in `logs/` |
| `ux0:data/TheSimsVita/ui/` | Optional: your own interface pictures, used instead of the built-in ones |
| `ux0:data/RetroFlow/COVERS/Homebrew/TSVITA001.png` | Written by the app at start when RetroFlow Launcher is installed: the game's cover there (also in `Sony - PlayStation Vita/` if that folder exists) |

## Troubleshooting

- **The app closes straight away or shows a black screen:** the shader compiler is missing. Check
  that `ur0:data/libshacccg.suprx` exists (see [What you need](#what-you-need)).
- **"The Sims' files weren't found in ux0:data/TheSims":** the game's folders aren't where the
  app looks. `ux0:data/TheSims/GameData/UIText.iff` must exist (not
  `ux0:data/TheSims/The Sims Legacy Collection/GameData/...`).
- **The first start seems stuck:** indexing the game's files takes about 5 minutes from a memory
  card (and again after they change). Leave it running.
- **Added custom content doesn't show up:** restart the app; added content is read at start.

## Reporting a problem

Please [open an issue](../../issues/new/choose) and pick **Bug report**. The form asks for what you
did, what happened and what you expected, and the log:
`ux0:data/TheSimsVita/log.txt` (or the latest file in `ux0:data/TheSimsVita/logs/` if the app has
been started again since). A screenshot (PS + START on the Vita) and the lot's save
(`ux0:data/TheSimsVita/saves/`) help a lot.

## Licences and source code

The app is closed source, with these exceptions:

- Parts of the engine are ported from [FreeSims](https://github.com/francot514/FreeSims) and
  [FreeSO](https://github.com/riperiperi/FreeSO), under the Mozilla Public License 2.0. Those files'
  source, as in each release, is in [`source/`](source/).
- The app uses [vitaGL](https://github.com/Rinnegatamante/vitaGL),
  [vitaShaRK](https://github.com/Rinnegatamante/vitaShaRK) and pthread-embedded, under the GNU LGPL.
  Each release has their source (`-lgpl-sources.zip`) and the app's object files for relinking it
  with modified versions of them (`-relink-kit.zip`).

Every third-party component and its licence: [NOTICES.md](NOTICES.md).

## Disclaimer

This is an unofficial fan project, not affiliated with, endorsed or sponsored by Electronic Arts or
Maxis. The Sims is a trademark of Electronic Arts Inc. No game files are included or distributed:
you need your own legal copy of the game.
