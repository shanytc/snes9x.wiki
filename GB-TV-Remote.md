- [Home](https://github.com/shanytc/snes9x/wiki/)
- [Barcode Battler II](https://github.com/shanytc/snes9x/wiki/Barcode-Battler-II)
- [Barcode Boy](https://github.com/shanytc/snes9x/wiki/Barcode-Boy)
- [Barcode Taisen Bardigun](https://github.com/shanytc/snes9x/wiki/Barcode-Taisen-Bardigun)
- [GB Mobile Adapter](https://github.com/shanytc/snes9x/wiki/GB-Mobile-Adapter)
- GB TV Remote (You are here)
- [Nintendo Super System](https://github.com/shanytc/snes9x/wiki/Nintendo-Super-System)
- [Real Time Clock](https://github.com/shanytc/snes9x/wiki/Real-Time-Clock)
- [Sunsoft Pachinko](https://github.com/shanytc/snes9x/wiki/Sunsoft-Pachinko)
- [Super Famicom Box](https://github.com/shanytc/snes9x/wiki/Super-Famicom-Box)
- [Nintendo SuperDisc](https://github.com/shanytc/snes9x/wiki/SuperDisc)
- [XBand](https://github.com/shanytc/snes9x/wiki/XBand)

## GB TV Remote
A few Game Boy Color games use the console's infrared port with an ordinary household TV remote: you aim the remote at the Game Boy and press a button, and the game reacts to the signal. One game goes the other way and turns the Game Boy into a remote.

SuperSnes9x has a virtual TV remote, and the TV that belongs to it:
- **The remote** is aimed at player 1's Game Boy Color, and at its cartridge's infrared window if the cartridge has one. It sends the real signal of the maker you pick, so games that check which maker and which key they received get the right answer.
- **The TV** watches the Game Boy's own infrared LED. When a game sends a remote signal, the TV shows what it received as a message on screen, for example `TV: Sony: VOL+`.
- **No second player and no link session** are needed.

<img src="https://raw.githubusercontent.com/wiki/shanytc/snes9x/images/tv_remote.png" alt="The TV remote in Input Configuration" width="200"/>

The TV remote is in the Windows version only.

### Games
| Game | What the remote does in it | Status |
|---|---|---|
| Mission: Impossible | The Agent Action Kit's **Remote Control** learns a remote's keys and sends them back, turning the Game Boy into a remote | **Works.** Played through its menus with all 12 makers: the game learns a key, sends it, and the TV names it |
| Bomberman Max (all versions) | In stages whose mission is **Step on the Hidden Panel**, standing on the panel asks for a remote. The signal picks one of eight hidden areas (bonus games and minigames) | **The game reads all 12 makers correctly.** Tested on the game's remote code directly, not yet by playing a hidden panel stage |
| B-Daman Bakugaiden V - Final Mega Tune (Japan) | Armor from a remote's signal | **The game reads all 12 makers correctly.** Tested on the game's remote code directly; where it's used in the story isn't written up yet |
| Doraemon Memories - Nobita no Omoide Daibouken (Japan) | Unlocks things depending on the remote's maker and key | **The game recognises all 12 makers and the right key.** Tested on the game's remote scene directly; the steps to reach it in normal play aren't written up yet |
| Phantom Zona / Kaijin Zona (Japan) | Any infrared source, such as a remote, makes new riddles | **The game detects the remote and samples its signal.** Tested on the game's infrared code directly; the menu steps aren't written up yet |
| Robopon Sun, Star and Moon (Robot Poncots in Japan) | A remote aimed at the **cartridge's** own infrared window boosts a Robopon or opens a chest | **The cartridge's sensor sees the remote.** Tested on Robopon Sun's wait-for-light code directly. Where the game uses it isn't tested, and the English version may not have the feature |

"Tested on the game's remote code directly" means the game's own receive routine was run from the title screen and its result checked: it decoded the exact address and key bytes the remote sent, for every maker. It doesn't yet cover getting to that point by playing.

Two more games use the infrared sensor but not a remote, so the TV remote doesn't cover them:
- **Chee-Chai Alien** looks for lamp light.
- **Zok Zok Heroes** reads its own toy, the Full Changer.

### Setup
1. Load the game. It has to run in Game Boy Color mode: set **Emulation > Game Boy Model** to **Game Boy Color** or **Automatic**.
2. Pick the remote's maker in **Input > TV Remote**. **None** puts the remote and the TV away. The choice is remembered.
3. Give the remote's keys some keyboard keys or gamepad buttons. No keys are assigned at first. There are two places, and you can use either or both:
   - **Input > Input Configuration**: pick **TV Remote** in the controller list. The remote's picture appears; click a key on it, then press the key or button you want. The **Maker** list is on the same row.
   - **Input > Customize Hotkeys**: the **TV Remote** tab has one hotkey per remote key.
4. In the game, go to the screen that waits for the remote and hold one of your keys. A held key repeats, like a real remote.

The remote has 18 keys: **Power**, **Mute**, **1** to **12**, **CH +/-** and **VOL +/-**. Japanese TV remotes have channel keys 1-12 where others have 0-9. On a remote without 11 and 12, key **10** sends that remote's **0**.

### Makers
| Maker | Signal format | Keys 11 and 12 |
|---|---|---|
| Sony | SIRC, 12 bits | yes |
| Panasonic | Kaseikyo (AEHA), 48 bits | yes |
| Toshiba | NEC | yes |
| Sharp | Sharp, 15 bits | yes |
| Hitachi | NEC | no |
| JVC | JVC, 16 bits | no |
| Mitsubishi | Mitsubishi, 16 bits | no |
| Sanyo | NEC | no |
| Pioneer | NEC at 40 kHz | no |
| LG | NEC | no |
| Samsung | NEC with a short leader | no |
| Philips | RC-5 | no |

If you don't know which to pick, start with **Sony**: its signal is short and repeats quickly, so Mission: Impossible learns it most reliably.

### Mission: Impossible, step by step
This turns the Game Boy into a remote that sends your chosen maker's keys.
1. Pick a language and press **A**.
2. On the main menu press **RIGHT** to the laptop icon and press **A**.
3. Pick **REMOTE CONTROL** and press **A**, then pick the TV icon and press **A**.
4. **Learn:** pick **LEARN SIGNALS** and press **A**.
   1. Press the Game Boy button you want to teach (the D-pad, A or B). It lights up on the drawing.
   2. Hold a key on the TV remote for about half a second.
   3. Repeat for other buttons, then press **START** to leave.
5. **Send:** pick **SEND SIGNALS** and press **A**, then press a button you taught. The message `TV: Sony: VOL+` (your maker and key) appears.

If the TV shows `unknown remote signal`, the game recorded the signal badly. Learn that button again. This happens on a real Game Boy too: the game can't hear the remote for a moment after each screen refresh, and a press that starts there loses the beginning of the signal.

### Bomberman Max, hidden panels
These steps come from the game's descriptions online and haven't been played through here yet.
1. Play a stage whose mission is **Step on the Hidden Panel** and find the panel.
2. Stand on it. The game pauses and asks you to aim a remote at the Game Boy.
3. Hold a key on the TV remote. The game takes you to one of eight hidden areas; which one depends on the signal, so try other keys or makers for the others.

### How it works
- A real remote doesn't send a solid flash: it sends bursts of a 36-40 kHz carrier. The virtual remote does the same, with each maker's real timings and the key codes from the public [irdb](https://github.com/probonopd/irdb) tables.
- The Game Boy Color's sensor is a plain light sensor, so it sees the carrier's individual pulses. The games are written for that: they treat short dark gaps as part of a burst, or count how often the sensor sees light during one.
- The TV does what a real TV's receiver does: it finds the bursts in the Game Boy's LED output, measures them, and matches them to a maker's format and key. Light that isn't a remote's carrier, such as another Game Boy's infrared, is ignored.
- The remote only reaches player 1's console: its infrared port, and the window on a Hudson cartridge that has its own sensor (Robopon).

### Credits
- Key codes: the [irdb](https://github.com/probonopd/irdb) remote control database.
- [Shonumi's article](https://shonumi.github.io/articles/art11.html) on Game Boy Color infrared, and the game list in [Dan Docs](https://shonumi.github.io/dandocs.html).
- Bomberman Max's hidden panels: [Bomberpedia](https://bomberpedia.shoutwiki.com/wiki/List_of_Hidden_Areas_in_Bomberman_MAX).
