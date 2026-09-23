[nssmake.zip](https://github.com/user-attachments/files/32577809/nssmake.zip) is a command-line tool, so you run it from PowerShell or Command Prompt.


It needs three files (not supplied):

1. The template: `MAGICNSS.BIN`. (the whole magicsns.zip from nocash's site also works.)
2. The NSS BIOS: `nss.zip`
3. The SNES game: any .sfc, .smc or .zip.

Basic example usage:

From PowerShell (or command line):
```powershell
.\nssmake.exe --template "C:\NSS\MAGICNSS.BIN" `
              --bios     "C:\NSS\BIOS\nss.zip" `
              --rom      "C:\ROMS\SNES\Mega Man X (USA).zip" `
              --out      "C:\NSS\nss_mmx.zip"
```
It prints what it built:

```powershell
nss_mmx.zip
  title "Mega Man X" (bookkeeping "Mega Man X"), GameID A4, 1 credit, 5:00, title checksum 00
  program 2048 KB (mirrored up from the ROM's own size), LoROM, CRC32 1033EBA4
  instructions: 30 lines, built-in for this game
```
Then load created game (e.g nss_mmx.zip) in the emulator (File → Load Game), or insert it into slot 2 or 3 from the NSS menu.

### nssmake options:

| Option | What it does | Default |
|---|---|---|
| `--title "Name"` | menu title, up to 21 characters | from the built-in list, else the ROM header |
| `--book "Name"` | bookkeeping title, up to 15 | shortened title |
| `--price 2` | credits per game, 1–9 | 1 |
| `--time 3:30` | play time per credit, 1:00–30:00 in 5-second steps | 5:00 |
| `--instructions file.txt` | your own instruction pages | built-in pages if the game is known, else generic |
| `--id 70` | force a GameID (hex) | picked automatically |
| `--out name.bin` | write a single .bin instead of a zip | zip |

Run .\nssmake.exe --list to see which games have built-in instructions, and .\nssmake.exe alone to print the help.

# Writing your own instructions file:

It's a plain text file, one line per screen row, at most 24 characters per line. Colours wrap text in braces:
```text
{Y:MY GAME}
Jump on enemies to beat
them.

{G:CONTROLS}
{C:B Button}   Jump
{C:Y Button}   Run
```
- Colours: `R` red, `G` green, `Y` yellow, `C` cyan, `M` magenta, `B` blue, `W` white, and {U:...} underlines.
- The font has no `!` or `&`; the tool swaps them for `.` and `and.`

### SUPER MARIO KART full example:
```text
{Y:SUPER MARIO KART}
Race Mario and his
friends on the wildest
tracks of the Mushroom
Kingdom.

{G:CONTROLS}
{C:+ Control}  Steer
{C:B Button}   Accelerate
{C:Y Button}   Brake
{C:A Button}   Use an item
{C:L or R}     Hop, drift
{C:START}      Pause


Drive over the {Y:? panels}
to pick up an item.
Collect {Y:coins} for a
faster kart - but a hit
makes you drop them.

{G:GRAND PRIX}: finish in
the top four to go on
to the next race.

{G:MATCH RACE} and {G:BATTLE}
{G:MODE} need two players.
In Battle Mode, pop all
three of your rival's
balloons to win.

{R:Play time is limited.}
Deposit {W:COINS} for more
time.


```

## Things to know

- HiROM or DSP-1 games (like Super Mario Kart) need the emulator rebuilt with the slot-mapping change I made in nss.cpp/nss.h/memmap.cpp. The tool prints a note when a game needs it. Plain LoROM games work on your current build.
- Games with other chips (Super FX, SA-1 and so on) get a warning and may not run from the NSS menu.
- Up to three games in one cabinet: each gets its own GameID automatically, so they won't clash.