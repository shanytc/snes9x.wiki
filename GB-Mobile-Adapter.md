- [Home](https://github.com/shanytc/snes9x/wiki/)
- [Barcode Battler II](https://github.com/shanytc/snes9x/wiki/Barcode-Battler-II)
- [Barcode Boy](https://github.com/shanytc/snes9x/wiki/Barcode-Boy)
- [Barcode Taisen Bardigun](https://github.com/shanytc/snes9x/wiki/Barcode-Taisen-Bardigun)
- GB Mobile Adapter (You are here)
- [GB TV Remote](https://github.com/shanytc/snes9x/wiki/GB-TV-Remote)
- [Game Boy](https://github.com/shanytc/snes9x/wiki/Game-Boy)
- [Game Boy Color](https://github.com/shanytc/snes9x/wiki/Game-Boy-Color)
- [Nintendo Super System](https://github.com/shanytc/snes9x/wiki/Nintendo-Super-System)
- [Real Time Clock](https://github.com/shanytc/snes9x/wiki/Real-Time-Clock)
- [SNES](https://github.com/shanytc/snes9x/wiki/SNES)
- [Sunsoft Pachinko](https://github.com/shanytc/snes9x/wiki/Sunsoft-Pachinko)
- [Super Famicom Box](https://github.com/shanytc/snes9x/wiki/Super-Famicom-Box)
- [Nintendo SuperDisc](https://github.com/shanytc/snes9x/wiki/SuperDisc)
- [Tests](https://github.com/shanytc/snes9x/wiki/Tests)
- [XBand](https://github.com/shanytc/snes9x/wiki/XBand)

## GB Mobile Adapter
The Mobile Adapter GB (モバイルアダプタGB, Nintendo, 2001) is a cable that connects a Game Boy Color or Game Boy Advance to a Japanese mobile phone. Games used it to reach Nintendo's **Mobile System GB** service: to download maps and other content, get news and messages, and send in scores. It was sold only in Japan, and the service closed in December 2002.

SuperSnes9x emulates the blue (PDC) adapter on the Game Boy's link port, together with a built-in stand-in for the Mobile System GB servers:
- **No internet and no account.** Nothing leaves your computer. The "server" is a folder of files next to the emulator.
- **No real charges.** The game still shows its connection fees and prices, and every payment is simply accepted.
- **Save states work**, even in the middle of a download.

### What works
Tested with **Game Boy Wars 3** (ゲームボーイウォーズ3):
- Connecting to the center: the adapter check, dialing and logging in.
- Messages from the center (**センターにアクセス**).
- Map downloads (**マップデータをダウンロード**), including the payment step.

Not tested yet: hiring mercenaries in Game Boy Wars 3, and other Mobile System GB games (for example Pokémon Crystal (Japan), Mobile Golf and Mobile Trainer).

The adapter is in the Windows version only.

### Setup
1. Download **gbmobileadapter.zip** <!-- replace with the uploaded file's link --> and unzip it next to the emulator, so a `gbmobileadapter` folder sits beside the executable (see [Server files](#server-files)).
2. Load the game. It has to run in Game Boy Color mode, so set **Emulation > Game Boy Model** to **Game Boy Color** or **Automatic**.
3. Turn on **Emulation > Game Boy Link > Mobile Adapter GB > Connect**. The setting is remembered.

Without the zip the game still connects, but the center has no maps and no messages.

The adapter needs the link port, so it isn't available:
- in Game Boy or Super Game Boy mode. The adapter only talks to a game running in Game Boy Color mode, and its menu only appears then.
- while a Game Boy Link session is running.

The barcode readers (Barcode Boy, Barcode Taisen Bardigun) use the same port: connecting the adapter unplugs them, and connecting a reader unplugs the adapter.

### Playing Game Boy Wars 3 online
1. At the title screen, press **START** and pick **NETWORK** (DOWN ×3, A).
2. **Messages:** pick **センターにアクセス** (3rd item).
   1. Move to **パスワード**, press **A**, type any letters, press **START** and pick **OK**. Any password works.
   2. Press **START** to connect and pick **OK** on the fees warning. The game checks the adapter for a few seconds, then dials.
   3. When the connection ends, pick **メッセージをよむ** to read the messages.
3. **Maps:** pick **マップデータをダウンロード**, then an empty **FILE**.
   1. Enter the map number. For map 1001: UP, LEFT ×3, UP, then **A**.
   2. Connect the same way as for messages and accept the price.
   3. The map is saved in the FILE you picked.

### Server files

The [gbmobileadapter.zip](https://github.com/user-attachments/files/35402837/gbmobileadapter.zip) has the server configuration, maps 1001, 1002, 1003, 1004 and 1006..etc see below the folder structure.

**Emulation > Game Boy Link > Mobile Adapter GB > Open Server Folder** creates the server folder and opens it.

```bash
├─super-snes9x-x64.exe
├─gbmobileadapter/
├──config.bin
├──server/
├───download/
├────18/
├─────CGB-BWWJ/
├──────map/
├───────1/
├────────map_1001.cgb
├────────map_1002.cgb
├────────...
├──────mbox/
├───────mbox_00.cgb
├───────mbox_01.cgb
└───────...
```

- **`config.bin`** is the adapter's own memory: the connection settings the game saves. It's created when the game first saves them. Delete it to reset the adapter.
- **Maps:** map number N goes in `map/<N ÷ 1000>/map_<N>.cgb`, so map 1001 is `map/1/map_1001.cgb` and map 2345 is `map/2/map_2345.cgb`. Every map in the folder can be downloaded, at 10 yen each in the game.
- **Messages:** up to 16, `mbox_00.cgb` to `mbox_15.cgb`, as Shift_JIS text.
- **`CGB-BWWJ`** is Game Boy Wars 3's game code.

### Credits
- The maps and messages come from the [REON project](https://github.com/REONTeam/reon), a revival of the Mobile System GB service (MIT license; `LICENSE-REON.txt` is in the zip).
- [Shonumi's article](https://shonumi.github.io/articles/art29.html) on the Mobile Adapter GB.
