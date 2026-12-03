- [Home](https://github.com/shanytc/snes9x/wiki/)
- [Barcode Battler II](https://github.com/shanytc/snes9x/wiki/Barcode-Battler-II)
- [Barcode Boy](https://github.com/shanytc/snes9x/wiki/Barcode-Boy)
- [Barcode Taisen Bardigun](https://github.com/shanytc/snes9x/wiki/Barcode-Taisen-Bardigun)
- [GB Mobile Adapter](https://github.com/shanytc/snes9x/wiki/GB-Mobile-Adapter)
- [GB TV Remote](https://github.com/shanytc/snes9x/wiki/GB-TV-Remote)
- [Game Boy](https://github.com/shanytc/snes9x/wiki/Game-Boy)
- [Game Boy Color](https://github.com/shanytc/snes9x/wiki/Game-Boy-Color)
- [Nintendo Super System](https://github.com/shanytc/snes9x/wiki/Nintendo-Super-System)
- [Real Time Clock](https://github.com/shanytc/snes9x/wiki/Real-Time-Clock)
- SNES (You are here)
- [Sunsoft Pachinko](https://github.com/shanytc/snes9x/wiki/Sunsoft-Pachinko)
- [Super Famicom Box](https://github.com/shanytc/snes9x/wiki/Super-Famicom-Box)
- [Nintendo SuperDisc](https://github.com/shanytc/snes9x/wiki/SuperDisc)
- [Tests](https://github.com/shanytc/snes9x/wiki/Tests)
- [XBand](https://github.com/shanytc/snes9x/wiki/XBand)

# SNES

The Super Nintendo Entertainment System (Super Famicom in Japan, 1990) is what SuperSnes9x is built around. SuperSnes9x started from Snes9x 1.62 and adds, among much else: every special chip run as the chip itself, the arcade and kiosk versions of the console, the add-ons Nintendo and others sold for it, a Lua script debugger, RetroAchievements and Kaillera netplay. The Game Boy, Game Boy Color and Super Game Boy run on their own core in the same window: see [Game Boy](https://github.com/shanytc/snes9x/wiki/Game-Boy) and [Game Boy Color](https://github.com/shanytc/snes9x/wiki/Game-Boy-Color).

## What you need

- **The games**: `.sfc`, `.smc`, `.swc` and `.fig` files, Satellaview `.bs` and Sufami Turbo `.st` cartridges, or any of them inside a `.zip`, `.gz` or `.jma`. Not supplied.
- **BIOS files, only for some hardware** (below): put them in **File → BIOS Manager**. Everything else runs without any.

## Loading games

**File → Load Game...** (Ctrl+O) and pick the game. SuperSnes9x works the rest out:

- **Copier headers**: a 512-byte header from an old copier is found and skipped.
- **NTSC or PAL**: from the cartridge's region; a PAL game runs at 50 Hz.
- **Patches** are applied automatically when they're found, in this order: next to the game with the same name, inside the game's `.zip`, inside an MSU-1 pack, then in the Patches folder. A `.bps` wins over a `.ups`, which wins over an `.ips`; numbered IPS series (`.000.ips`, `.ips0`, `.ip0`, ...) work too.
- **Satellaview (BS-X)** and **Sufami Turbo** cartridges load the same way, through their BIOS from the BIOS Manager. **File → Load MultiCart...** puts two Sufami Turbo cartridges in its two slots (Slot A, Slot B).

To force a memory map, the region or the header, turn on **Emulation → Settings..., Custom ROM Open Dialog**: Load Game then has *Memory Type* (Auto-Detect / Force HiROM / Force LoROM), *Interleave Mode*, *Video System* (Auto-Detect / Force PAL / Force NTSC) and *Header*.

**File → ROM Information...** shows what was detected about the cartridge.

## Special chips

Many SNES cartridges carry a processor of their own. SuperSnes9x emulates all of them:

| Chip | Games | File needed |
|---|---|---|
| **DSP-1, DSP-1B** | Super Mario Kart, Pilotwings, Super Air Diver | No (see chip modes) |
| **DSP-2** | Dungeon Master | No |
| **DSP-3** | SD Gundam GX | No |
| **DSP-4** | Top Gear 3000 | No |
| **Cx4** | Mega Man X2, Mega Man X3 | No |
| **Super FX** (GSU-1, GSU-2) | Star Fox, Stunt Race FX, Yoshi's Island, Doom, Winter Gold | No |
| **Super FX3** | The faster Super FX chip of the LRG homebrew cartridges (Star Fox FX3, Doom FX3) | No |
| **SA-1** | Super Mario RPG, Kirby Super Star, Kirby's Dream Land 3 | No |
| **S-DD1** | Star Ocean, Street Fighter Alpha 2 | No |
| **SPC7110** | Far East of Eden Zero, Momotarou Dentetsu Happy | No |
| **OBC1** | Metal Combat: Falcon's Revenge | No |
| **S-RTC** | Daikaijuu Monogatari II (its clock) | No |
| **ST010, ST011, ST018** | F1 ROC II, the Morita Shougi games | No |
| **MSU-1** | Fan-made CD-quality audio and video for many games | The MSU-1 files: `<game>.msu` and `<game>-N.pcm` next to the game, or a `.msu1` pack |
| **RP2040** | Xeno Crisis | `<game>_rp2040.bin` next to the game or inside its `.zip` |
| Protection chips | A Bug's Life, Soul Blade, Tekken 2 and other unlicensed carts | No |

### Chip modes

The DSP-1, DSP-1B, DSP-2, DSP-3, DSP-4 and Cx4 rows in the BIOS Manager each pick how that chip runs:

| Mode | What it is |
|---|---|
| **Native (LLE)** (default) | The chip itself, instruction for instruction, built in. Exact, and no file needed |
| **Firmware** | The chip running a dump of its own program (`dsp1.bin`, ..., `cx4.bin`, picked in that row). Exact, but slower |
| **Legacy (HLE)** | Snes9x's old high-level code. Some games glitch with it (Top Gear 3000's cars run too fast, Mega Man X3's searchlight is wrong) |

A change takes effect at the next load or hard reset. If Firmware is picked but its file can't be used, the native chip runs and a message says so.

## BIOS Manager

**File → BIOS Manager...** is the one place every BIOS and firmware file comes from; SuperSnes9x never searches folders for them. Each row shows whether its file is usable; the info button lists the dumps it accepts.

| Group | Rows (usual file name) | For |
|---|---|---|
| **Commercial & Arcade Boards** | Super Famicom Box (`KROM1.BIN` / `sfcbox.zip`), Super Famicom Box OSD Font (`MB90082.BIN`), Nintendo Super System (`nss.zip`), Nintendo Super System OSD Font (`m50458_char.bin`) | [Super Famicom Box](https://github.com/shanytc/snes9x/wiki/Super-Famicom-Box), [Nintendo Super System](https://github.com/shanytc/snes9x/wiki/Nintendo-Super-System) |
| **Expansions & Peripherals** | Super Game Boy (`sgb.sfc`) and Super Game Boy 2 (`sgb2.sfc`), each with an optional boot ROM; Satellaview / BS-X (`BS-X.bin`); Sufami Turbo (`STBIOS.bin`); Super Disc (`SDBR_v0.95.sfc`) | The add-ons, [Nintendo SuperDisc](https://github.com/shanytc/snes9x/wiki/SuperDisc) |
| **CoProcessors & Special Chips** | DSP-1, DSP-1B, DSP-2, DSP-3, DSP-4 (`dsp1.bin`, ...), Cx4 (`cx4.bin`) | Firmware mode only; optional |
| **Handheld Systems** | Game Boy (`dmg_boot.bin`), Game Boy Color (`cgb_boot.bin`) | Optional boot logos |

## Controls and input devices

**Input → Input Configuration...** (Alt+F7) maps keys and gamepads; **Input → Customize Hotkeys...** (Alt+F9) everything else. The Input menu picks what's plugged into the console:

| Entry | Device |
|---|---|
| **Use SNES Joypad(s)** | Two standard pads |
| **Use Super Multitap (5-player)** / **Use Multitaps (8-player)** | One or two multitaps |
| **Use SNES Mouse**, **Use Mouse in alternate port** | The SNES mouse (Mario Paint) |
| **Use Super Scope** | The light gun; *Show Crosshair* draws its aim |
| **Use Konami Justifier**, **Use Dual Justifiers** | Konami's light guns (Lethal Enforcers) |
| **Use M.A.C.S. Rifle** | The US Army's training rifle |
| **Use Sunsoft Pachinko** | Sunsoft's pachinko dial: see [Sunsoft Pachinko](https://github.com/shanytc/snes9x/wiki/Sunsoft-Pachinko) |
| **Barcodes** | The Barcode Battler II reader: see [Barcode Battler II](https://github.com/shanytc/snes9x/wiki/Barcode-Battler-II) |
| **Enable Rumble (Shake)** | The LRG rumble dongle some homebrew uses; your gamepad vibrates. On by default |

Also on the Input menu: *Enable Background Input*, *Background Keyboard Hotkeys* and *Detect gamepad changes*.

## Video

**Video → Display Configuration...** (Alt+F5):

- **Output method**: Direct3D, OpenGL or Vulkan; aspect 8:7, 4:3 or custom; integer scaling, VSync and *Reduce Input Lag*.
- **Filters**: Scanlines, TV Mode, Blargg's NTSC (RF, Composite, S-Video, RGB), 2xSaI, Super Eagle, hq2x to hq4x, EPX, 2x to 6xBRZ, Dot Matrix and more, with a separate one for hi-res games; or a **shader** (Direct3D, OpenGL/Vulkan) with *Parameters...*.
- **SNES Image**: *Transparency Effects*, *Blend Hi-Res Images*, **Bilinear Mode 7** (smooths Mode 7 floors like F-Zero's and Super Mario Kart's track; a display option, not hardware), *Extend Height of SNES Image*.
- **Widescreen**: Super Mario World in 16:9 and wider (*Normal*, *Extra*, and the experimental *Ultra* and *Hyper*).

**Video → Color Correction...** shows the colours an SNES gives on a CRT television instead of the raw ones, with gamma, contrast and saturation sliders. SNES and Game Boy Color keep separate settings.

**Emulation → S-PPU** has a tile viewer, a tile map viewer (with a drag-to-reorder *Layer stack* and saved *Layer Stack Profiles*), a sprite viewer, and switches to hide each background layer, the sprites and the clipping windows. The viewers copy to the clipboard.

## Sound

- **Sound → Playback Rate**: 8 to 48 kHz, including **32040 Hz (SNES native)**.
- **Sound → Settings...** (Alt+T): output device and driver, volume (separately while fast-forwarding), **Audio Fidelity** (*Windowed-Sinc*, the default, or *Hermite (legacy)*), dynamic rate control.
- **Sound → Channels** mutes any of the eight sound channels; **Show Audio Waveform** draws them.
- **Sound → Voicer-kun**: the Voicer-kun voice add-on, with its audio CD (EMIT, Angelique).
- The SPC's own interpolation is in **Emulation → Hacks...**: *Gaussian (SNES Hardware)* by default, or none, linear, cubic or sinc.

## Emulation

| Feature | Where |
|---|---|
| **Run-ahead** (removes input lag) | Emulation → Run Ahead: 1 to 4 frames |
| **Rewind** | Emulation → Settings..., *Rewind buffer size* and *Rewind granularity*, then the Rewind hotkey |
| **Fast-forward** | Its own speed for SNES and for Game Boy games: Emulation → Settings... |
| **Frame advance**, **Pause When Inactive** | Emulation menu |
| **Soft Reset**, **Hard Reset (Power Cycle)** | Emulation menu |
| **CPU overclock** | Emulation → Hacks..., *CPU Overclock* (Low, Medium, Max): fewer slowdowns, not accurate |
| **Sprite limit** | Emulation → Hacks..., *Disable Sprite Limit*: no flicker in crowded scenes, not accurate |
| **Super FX speed** | Emulation → Settings..., *SuperFX speed* |

### Arcade machines and add-ons

| Hardware | Page |
|---|---|
| Nintendo Super System (arcade cabinet) | [Nintendo Super System](https://github.com/shanytc/snes9x/wiki/Nintendo-Super-System) |
| Super Famicom Box (hotel kiosk) | [Super Famicom Box](https://github.com/shanytc/snes9x/wiki/Super-Famicom-Box) |
| Super Disc (Sony's unreleased SNES CD-ROM add-on) | [Nintendo SuperDisc](https://github.com/shanytc/snes9x/wiki/SuperDisc) |
| XBand (online modem) | [XBand](https://github.com/shanytc/snes9x/wiki/XBand) |
| PowerFest '94 and Campus Challenge '92 (competition carts) | Emulation → Hacks..., *PowerFest '94 Time Limit* / *Timer* |

The menu for a piece of hardware appears only while it's loaded.

## Saves and more

- **Battery saves** go to the Saves folder; **File → Save Other** also saves S-RAM, the SPC music and a screenshot (**Ctrl+F12** copies it to the clipboard).
- **Save states**: 10 banks of 10 slots. *Save with Preview* / *Load with Preview* show thumbnails, and *Oops File* undoes the last load.
- **Movies** (File → Movie Play / Record) and **AVI recording**.
- **Cheats**: Cheat → Cheat Editor, Search for New Cheats, Apply Cheats.
- **Lua scripts**: File → Script → Lua... opens an editor with a debugger and 28 examples; `-lua <script>` runs one from the command line.
- **RetroAchievements**: its own menu (login, achievement list, profile).
- **Netplay**: Kaillera (Netplay → Kaillera Netplay..., Host Kaillera Server...) and Snes9x's own.
- **Languages**: the language pack on [Home](https://github.com/shanytc/snes9x/wiki/) adds File → Language.
- **File associations**: Emulation → Settings... registers `.sfc`, `.smc`, `.swc`, `.fig`, `.bs`, `.st`, `.gb` and `.gbc` if you want.

## See also

- [Game Boy](https://github.com/shanytc/snes9x/wiki/Game-Boy), [Game Boy Color](https://github.com/shanytc/snes9x/wiki/Game-Boy-Color)
- [Nintendo Super System](https://github.com/shanytc/snes9x/wiki/Nintendo-Super-System), [Super Famicom Box](https://github.com/shanytc/snes9x/wiki/Super-Famicom-Box), [Nintendo SuperDisc](https://github.com/shanytc/snes9x/wiki/SuperDisc), [XBand](https://github.com/shanytc/snes9x/wiki/XBand)
- [Barcode Battler II](https://github.com/shanytc/snes9x/wiki/Barcode-Battler-II), [Sunsoft Pachinko](https://github.com/shanytc/snes9x/wiki/Sunsoft-Pachinko)
