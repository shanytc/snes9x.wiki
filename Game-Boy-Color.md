- [Home](https://github.com/shanytc/snes9x/wiki/)
- [Barcode Battler II](https://github.com/shanytc/snes9x/wiki/Barcode-Battler-II)
- [Barcode Boy](https://github.com/shanytc/snes9x/wiki/Barcode-Boy)
- [Barcode Taisen Bardigun](https://github.com/shanytc/snes9x/wiki/Barcode-Taisen-Bardigun)
- [GB Mobile Adapter](https://github.com/shanytc/snes9x/wiki/GB-Mobile-Adapter)
- [GB TV Remote](https://github.com/shanytc/snes9x/wiki/GB-TV-Remote)
- [Game Boy](https://github.com/shanytc/snes9x/wiki/Game-Boy)
- Game Boy Color (You are here)
- [Nintendo Super System](https://github.com/shanytc/snes9x/wiki/Nintendo-Super-System)
- [Real Time Clock](https://github.com/shanytc/snes9x/wiki/Real-Time-Clock)
- [SNES](https://github.com/shanytc/snes9x/wiki/SNES)
- [Sunsoft Pachinko](https://github.com/shanytc/snes9x/wiki/Sunsoft-Pachinko)
- [Super Famicom Box](https://github.com/shanytc/snes9x/wiki/Super-Famicom-Box)
- [Nintendo SuperDisc](https://github.com/shanytc/snes9x/wiki/SuperDisc)
- [Tests](https://github.com/shanytc/snes9x/wiki/Tests)
- [XBand](https://github.com/shanytc/snes9x/wiki/XBand)

# Game Boy Color

The Game Boy Color (CGB, 1998) was Nintendo's colour successor to the Game Boy. It runs every original Game Boy cartridge, adds colour cartridges of its own (black cartridges play on both, clear ones only on a Game Boy Color), and doubles the CPU speed for games that ask for it.

SuperSnes9x has its own Game Boy, Game Boy Color and Super Game Boy core built in, next to the SNES. Load a Game Boy or Game Boy Color game and it runs on that core in the same window, with the same save states, rewind, fast-forward and scripting as a SNES game. The core is timed down to the single clock cycle and passes the Game Boy test suites in full: see [Tests](https://github.com/shanytc/snes9x/wiki/Tests).

## What you need

- **The games**: `.gb` and `.gbc` files, or the same inside a `.zip`, `.gz` or `.jma`. Not supplied.
- **The boot ROMs (optional)**: the short program a real console runs before the cartridge, which shows the Nintendo logo. **File → BIOS Manager**, group **Handheld Systems**:
  - **Game Boy Color**: `cgb_boot.bin` (2,048 or 2,304 bytes). Adds the boot logo, and the colour palette a Game Boy Color picks for an original Game Boy game.
  - **Game Boy**: `dmg_boot.bin` (256 bytes). Adds the boot logo.

Without a boot ROM the game starts straight away, without the logo, exactly as it would after the logo. On a Game Boy Color, SuperSnes9x then picks the colour palette for an original Game Boy game itself, the same way the boot ROM does.

## Playing

**File → Load Game** and pick the game. SuperSnes9x decides which console to run it on with **Emulation → Game Boy Model** (below), and starts it.

### Controls

The Game Boy's buttons sit on your SNES pad (Input → Input Configuration):

| SNES pad | Game Boy |
|---|---|
| D-pad | D-pad |
| A | A |
| B, Y | B |
| Start | Start |
| Select | Select |

X, L and R aren't used.

### Game Boy Model

**Emulation → Game Boy Model** picks the console Game Boy games run on. The choice is saved, and picking another one reloads the game on it.

| Entry | Runs the game on |
|---|---|
| **Game Boy** | An original Game Boy: four shades of grey (or the palette you pick, below) |
| **Game Boy Color** | A Game Boy Color. Original Game Boy games get a colour palette, as on the real console |
| **Super Game Boy** | The SNES adapter, with its border and colours, on the real Super Game Boy BIOS when one is in the BIOS Manager |
| **Super Game Boy 2** | The same with the Super Game Boy 2 BIOS |
| **Super Game Boy Color (Experimental)** | A Super Game Boy 2 whose Game Boy is a Game Boy Color: Super Game Boy games in full colour. Needs the Super Game Boy 2 BIOS, and only works with Super Game Boy games |
| **Automatic** (default) | Picks for each game (below) |
| **Chip Revision** | The Game Boy Color and Game Boy chip revision ([below](#chip-revision)) |

**Automatic** runs:

- a Super Game Boy game on the **Super Game Boy**, when an SGB BIOS is in the BIOS Manager;
- otherwise, a game that supports colour on the **Game Boy Color** (Game Boy Color-only games always run there);
- everything else on the **Game Boy**.

An entry that can't run greys out and says why: *(Missing BIOS)* when the Super Game Boy BIOS it needs isn't in the BIOS Manager, *(game not supported)* when the game doesn't support that console.

Each model also has a hotkey: **Input → Customize Hotkeys**, tab **Game Boy**.

## Chip revision

Nintendo changed the Game Boy Color's CPU chip several times during its life: **CPU CGB A, B, C, D and E**. Games play the same on all of them, but a few timing details changed between revisions (some sound timings, and a glitch when a game changes the tile set in the middle of a line). **Emulation → Game Boy Model → Chip Revision** picks the one SuperSnes9x behaves like:

| Revision | Status |
|---|---|
| **CPU CGB A** | Greyed: no hardware reference data to check it against yet |
| **CPU CGB B** | Greyed: no hardware reference data to check it against yet |
| **CPU CGB C** | Available. The revision Gambatte's hardware tests were recorded on; all 3,352 of its Game Boy Color tests pass on it |
| **CPU CGB D** | Available. Like E, with D's own sound and tile-select glitch details (from SameBoy's research) |
| **CPU CGB E** (default) | Available. The last revision, and the one most references are taken from |

For original Game Boy hardware there are two choices: **Game Boy: Automatic** (default) and **Game Boy: DMG-CPU-08**, the board Gambatte's Game Boy tests were recorded on.

The revision takes hold when the console powers on, so changing it reloads the game. If you don't own a particular revision you want to match, leave the defaults. [Tests](https://github.com/shanytc/snes9x/wiki/Tests#chip-revisions) explains how the test suites use them.

## How it works

A Game Boy Color is an original Game Boy with more of everything, and SuperSnes9x emulates each part:

| Part | Game Boy Color | In SuperSnes9x |
|---|---|---|
| **CPU** | Sharp SM83 at 4 MHz, or 8 MHz in double-speed mode | Instruction by instruction, with every memory access on its exact clock cycle |
| **Screen** | 160×144, drawn one dot at a time; 8 background and 8 sprite palettes of 4 colours, out of 32,768 | Drawn dot by dot, so changes a game makes in the middle of a line (scrolling, palettes, the window) land on the right pixel |
| **Memory** | 32 KB work RAM, 16 KB video RAM, both banked | As on hardware, including what reading VRAM or OAM returns while the screen uses them |
| **DMA** | OAM DMA, plus general and HBlank DMA to video RAM | Cycle-timed, including what happens when a speed switch or HALT lands mid-transfer |
| **Sound** | Four channels: two squares, a wave, noise | Sample-exact, including the glitches some games rely on |
| **Compatibility mode** | Original Game Boy games run with a palette the boot ROM assigns | The same palette, with or without the boot ROM |

The timing comes from hardware test ROMs: the core passes all 291 [acid tests](https://github.com/shanytc/snes9x/wiki/Tests#acid-tests) and all 5,225 [Gambatte tests](https://github.com/shanytc/snes9x/wiki/Tests#gambatte-tests).

## Display

| Option | Where | What it does |
|---|---|---|
| **Color correction** | Video → Color Correction..., *Enable Color Correction (accurate GBC Colors)* | The colours the Game Boy Color's LCD shows (darker, less saturated) instead of the raw ones. Off by default |
| **Game Boy (DMG) palette** | Video → Color Correction..., *Game Boy (DMG) Palette* (shown while an original Game Boy game runs) | The four shades of an original Game Boy picture, separately for background and both sprite palettes. *Select Preset...* has Grayscale, Grayscale (high contrast), Green and Brown |
| **Frame blending** | Video → Display Configuration..., *Game Boy Image* | Blends each frame with the last one: *Simple Blend* (50/50) or *LCD Blend* (slow fade like the real LCD), on all layers or only one (Background, Window, Sprites). *Auto Layer Transparency* picks it per game for games known to flicker sprites on purpose |
| **No sprite limit** | Emulation → Hacks..., *No Sprite Limit (GameBoy)* | Draws every sprite on a line instead of the hardware's 10. Not accurate: some games hide sprites on purpose |
| **Layer viewers** | Emulation → GB-PPU | Tile, tile map and sprite viewers, and switches to hide the background, window or sprites |

## Sound

**Sound → Settings..., Suppress NRx Glitches** hides the click a channel makes when a game rewrites its volume register while it plays. Off by default, which is how the hardware sounds; some games click on every note because of it.

## Saves, save states and more

- **Battery saves** go to the Saves folder as `<game>.sav`, the same format other emulators use.
- **The cartridge clock** (Pokémon Gold, Silver and Crystal, Harvest Moon, ...): see [Real Time Clock](https://github.com/shanytc/snes9x/wiki/Real-Time-Clock).
- **Save states**, **rewind** and **run-ahead** (Emulation → Run Ahead) work as for SNES games.
- **Fast-forward** has its own speed for Game Boy games: Emulation Settings, *Fast-forward (Game Boy)*.
- **Lua scripts** (File → Script → Lua...) read and write Game Boy memory while a Game Boy game runs.

## Cartridge hardware

Cartridges add their own chips. SuperSnes9x emulates:

| Chip | Games / what it adds |
|---|---|
| **MBC1, MBC2, MBC3, MBC5** | Nearly every game: ROM and save RAM banking; MBC3 with the clock |
| **MBC6** | Net de Get: Minigame @ 100 (flash memory) |
| **MBC7** | Kirby Tilt 'n' Tumble, Command Master: the tilt sensor. Tilt with four hotkeys (Input → Customize Hotkeys, tab Game Boy: *Tilt Left/Right/Up/Down*) and set how far with *Tilt Sensitivity* |
| **Pocket Camera** | Game Boy Camera: the image comes from your webcam (Video → Display Configuration..., *Enable Video Camera*) |
| **HuC1, HuC3** | Hudson's carts with an infrared port; HuC3 also has a clock (Robopon, Pocket Family) |
| **TAMA5** | Game de Hakken!! Tamagotchi: Osutchi to Mesutchi (clock and EEPROM) |
| **MMM01, M161** | Multicarts (Mani, Taito 4-in-1 and others) |
| **Unlicensed** | Sachen, Rocket Games, Makon/NT, BBD, Hitek, Sintax, Li Cheng, Vast Fame (Zook Z), and other pirate boards, including Taiwanese Telefang and Pokémon translations |

## Tests

**Tests → Acid Tests...** and **Tests → Gambatte Tests...** run the hardware test suites on the Game Boy core, with downloadable test packs: see [Tests](https://github.com/shanytc/snes9x/wiki/Tests).

## See also

- [Real Time Clock](https://github.com/shanytc/snes9x/wiki/Real-Time-Clock)
- [GB TV Remote](https://github.com/shanytc/snes9x/wiki/GB-TV-Remote)
- [GB Mobile Adapter](https://github.com/shanytc/snes9x/wiki/GB-Mobile-Adapter)
- [Barcode Boy](https://github.com/shanytc/snes9x/wiki/Barcode-Boy), [Barcode Taisen Bardigun](https://github.com/shanytc/snes9x/wiki/Barcode-Taisen-Bardigun)
