- [Home](https://github.com/shanytc/snes9x/wiki/)
- [Barcode Battler II](https://github.com/shanytc/snes9x/wiki/Barcode-Battler-II)
- [Barcode Boy](https://github.com/shanytc/snes9x/wiki/Barcode-Boy)
- [Barcode Taisen Bardigun](https://github.com/shanytc/snes9x/wiki/Barcode-Taisen-Bardigun)
- [GB Mobile Adapter](https://github.com/shanytc/snes9x/wiki/GB-Mobile-Adapter)
- GB TV Remote (You are here)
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

## GB TV Remote
A few Game Boy Color games use the console's infrared port with an ordinary household TV remote: you aim the remote at the Game Boy and press a button, and the game reacts to the signal. One game goes the other way and turns the Game Boy into a remote.

SuperSnes9x has a virtual TV remote, and the TV that belongs to it:
- **The remote** is aimed at player 1's Game Boy Color, and at its cartridge's infrared window if the cartridge has one. It sends the real signal of the maker you pick, so games that check which maker and which key they received get the right answer.
- **The TV** watches the Game Boy's own infrared LED. When a game sends a remote signal, the TV shows what it received as a message on screen, for example `TV: Sony: VOL+`.
- **No second player and no link session** are needed.

The TV remote is in the Windows version only.

### Games
| Game | What the remote does in it | Status |
|---|---|---|
| Mission: Impossible | The Agent Action Kit's **Remote Control** learns a remote's keys and sends them back, turning the Game Boy into a remote | **Works.** Played through its menus with all 12 makers: the game learns a key, sends it, and the TV names it |
| Doraemon Memories - Nobita no Omoide Daibouken (Japan) | The red booth on the stage map opens an **Infrared Input** screen. A key changes the order of a stage's areas, makes a hidden item visible in a stage, or adds a new spot to the map | **Works.** Played from a new game with every key of all 12 makers |
| Bomberman Max | In a stage whose mission is **Step on the tile to go to the Hidden Area!**, the tile asks for a remote. The key picks one of eight hidden games | **Works.** Played in stage 1-14 of Blue Champion (USA) with every key of all 12 makers. The stage was reached with a memory edit, not by clearing the stages before it. The other versions weren't played |
| B-Daman Bakugaiden V - Final Mega Tune (Japan) | **リモコン** (Remote Control) in the base menu gives an armor or an item for the signal | **Works.** Played from a new game with every key of all 12 makers |
| Chee-Chai Alien (Japan) | You catch Chaliens by aiming the Game Boy at a light. The game was made for lamp light, but a remote's light counts too: hold a key and the game finds an alien | **Works.** Played from a new game: Chaliens caught with all 12 makers and with **Auto**. With no key held, nothing is found |
| Phantom Zona / Kaijin Zona (Japan) | Any infrared source, such as a remote, makes new riddles | **Not reached by playing yet.** A new game's main menu only has Adventure Mode, and the infrared screen is in a menu that isn't open yet. Run directly, the game's infrared code does detect the remote and sample its signal |
| Robopon Sun (USA), Robot Poncots Sun, Star, Moon and Comic Bom Bom (Japan) | A remote aimed at the **cartridge's** own infrared window opens Hunter's locked treasure chests, and later lets Grandpa Hogle's power-up unit boost a Robopon. What a chest holds depends on the remote's maker and key | **Works.** Played from a new game in Robopon Sun (USA) and in all five Japanese cartridges, including the original Game Boy sample cartridge Robot Ponkots Sun Comic Bom Bom Special Version. The first chest, in Capri Town, opened with **Auto** and with every maker tried, each giving its own item. With no key pressed, the game keeps waiting. The unreleased US Star prototype wasn't played |
| Shin Megami Tensei Devil Children: Shiro no Sho (Japan) | Dian Cecht's **infrared fusion** (セキガイセンガッタイ): a remote signal during a fusion causes a fusion accident, which can give a different demon or change its stats | **Works.** Dian Cecht's lab is late in the game, so his shop was opened from a new game's first room with a memory edit that does what talking to him does. The fusion, the remote read and the results are the game's own. Auto and all 12 makers set off the accident. With no key the fusion ends normally |

"Played" means the game was started normally and driven with button presses to the screen that asks for the remote, and the remote key was pressed there. "Run directly" means only the game's own receive routine was run from the title screen; it doesn't cover getting to that point by playing.

One more game uses the infrared sensor but not a remote, so the TV remote doesn't cover it: **Zok Zok Heroes** reads its own toy, the Full Changer.

Devil Children: Kuro no Sho and Aka no Sho don't use infrared at all: their code never reads the infrared port. Infrared fusion is only in Shiro no Sho.

### Setup
1. Load the game. It has to run in Game Boy Color mode: set **Emulation > Game Boy Model** to **Game Boy Color** or **Automatic**. Robopon is the exception: it reads the remote through its cartridge, not the Game Boy Color's port. Its remote code also received the signal on a Super Game Boy 2, and the original Game Boy sample cartridge (Robot Ponkots Sun Comic Bom Bom Special Version) was played in Game Boy mode.
2. Pick the remote's maker in **Input > TV Remote**. **None** puts the remote and the TV away. The choice is remembered.
3. Give the remote's keys some keyboard keys or gamepad buttons in **Input > Customize Hotkeys**: the **TV Remote** tab has one hotkey per remote key. No keys are assigned at first.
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

### Which keys to press in each game
Every list below was measured by playing: the game was at its remote screen and each key of each maker was pressed there.

**Mission: Impossible.** Any key of any maker. In **LEARN SIGNALS**, press a Game Boy button first, then hold the remote key; the game stores whatever you send. Sony is the most reliable to learn.

**Doraemon Memories.** Each key does one thing, and Doraemon says which:

| Maker | Stage 1 route | Stage 2 route | Stage 3 route | Stage 4 route | New spot on the map | Hidden item, Stage 1 Area 1 | Hidden item, Stage 3 Area 3 | Hidden item, Stage 4 Area 2 |
|---|---|---|---|---|---|---|---|---|
| Sony | 2, CH- | 3, VOL+ | 4, VOL- | Mute, 5 | - | 11 | 12 | 8 |
| Panasonic | Power | 1, VOL+ | 4 | 5, CH+ | 10 | 11 | 12 | - |
| Toshiba | 1 | - | 3 | 5 | 4 | Power, 2 | 7 | - |
| Hitachi | - | - | - | 9, VOL- | 8 | VOL+ | Power | - |
| Sharp | 1, CH+ | Mute, 7 | 8 | 9 | 12 | 10 | 11 | - |
| JVC | Mute, 5, VOL+ | - | - | - | 8, CH- | 3 | - | VOL- |
| Mitsubishi | Power, 1, 9 | - | - | - | Mute, 7 | 4 | 8 | - |
| Sanyo | 1 | - | 3 | 5 | 4 | Power, 2 | 7 | - |
| Pioneer | 10, CH+ | - | Power | - | Mute, 9 | - | VOL- | 2 |
| LG | 1, CH- | - | 3, VOL- | 5 | 4 | 2, VOL+ | 7 | - |
| Samsung | - | - | - | - | - | - | - | - |
| Philips | - | - | - | - | - | - | - | - |

- **Stage route**: "ステージ１の すすみかたがかわったよ" (the way Stage 1 goes has changed). The stage's areas come in a different order.
- **New spot on the map**: "ステージセレクトに なにかあるかな" (is there something on the stage select?). A new place appears at the bottom left of the stage map.
- **Hidden item**: "ステージ１のエリア１に かくれたものが みえるようになったよ" (a hidden thing in Stage 1 Area 1 can now be seen).
- Any other key, a Samsung or Philips remote, or a key whose change is already made: "なにもないみたいだよ" (looks like nothing).
- A stage's route key only answers once that stage is open. In a new game only Stage 1 is, so the Stage 2 to 4 keys say "nothing" there; their columns were measured with the stages marked open by a memory edit.

**Bomberman Max.** Every key is accepted, and the key decides which hidden game opens:

| Maker | Bonus Game | Slot Game | Kick Game | Warp Game | Match Game | Flag Game | By Chance Game | Silhouette Quiz |
|---|---|---|---|---|---|---|---|---|
| Sony | Power, 8, CH+ | 7, CH- | Mute, 6, VOL- | 5, 12, VOL+ | 4, 11 | 3 | 2, 9 | 1, 10 |
| Panasonic | 2, 10 | 3, 9 | 1, 8, 11, VOL- | 5 | Power, 12 | Mute, 6, CH+, CH- | 7, VOL+ | 4 |
| Toshiba | 1, 4, 6 | Power, 12, VOL- | Mute, 2, 9, VOL+ | 8, CH- | 7, 10, CH+ | 5 | 11 | 3 |
| Hitachi | 8, CH+ | 6, 10, CH-, VOL+ | Power | 7 | 1 | 2, 5, 9, VOL- | Mute, 3 | 4 |
| Sharp | 8 | 1, 9, CH+ | 2, 10, CH- | 3, 11 | 4, 12, VOL+ | 5, VOL- | Power, 6 | Mute, 7 |
| Sanyo | 1, 4, 6 | Power, Mute, 10 | 2, 9 | 8 | 7, CH+ | 5, VOL+ | CH-, VOL- | 3 |
| Pioneer | 1, 4, 6, CH- | 10 | 2, 9, CH+ | 8 | 7, VOL+ | 5 | Mute, VOL- | Power, 3 |
| LG | 1, 9, CH- | 2, 8, CH+ | Mute, 7, 10, VOL+ | Power, 4 | - | 5 | 6 | 3, VOL- |
| Samsung | 1, 3, 10 | 7, CH+ | Power, 5, CH- | 4 | 6, 8, VOL+ | 2, 9 | Mute, VOL- | - |

With a JVC or Philips remote every key opens the Slot Game, and with Mitsubishi every key opens the Bonus Game. **Sony reaches all eight with keys 1 to 8.**

**B-Daman Bakugaiden V.** Each kind of remote gives its own item, and a few keys give something else. These are what the first signal of a new game gives:

| Maker | Every key gives | Except |
|---|---|---|
| Sony | コウモリロン (Koumoriron) | **1**: みのはち (Minohachi). **6**: ホワイトブロス (White Bros) |
| Sharp | トリケラロン (Triceraron) | **4**: つばさすざく (Tsubasa Suzaku). **5**: はなこ (Hanako) |
| Mitsubishi, Philips | トリケラロン (Triceraron) | - |
| Panasonic, Toshiba, Hitachi, JVC, Sanyo, Pioneer, LG, Samsung | アルマジロン (Armadillon) | - |

**Chee-Chai Alien.** Any key of any maker. The game only measures how much light it sees and shows it as a percentage before the catch. With **Power** held:

| Maker | Light shown |
|---|---|
| Pioneer | 70% |
| Sony (also what **Auto** picks) | 61% |
| Samsung | 60% |
| JVC | 59% |
| Mitsubishi | 56% |
| Panasonic | 50% |
| Philips | 25% |
| Toshiba, Hitachi, Sharp, Sanyo, LG | 12% |

The last five are low because a held key on those remotes sends only a short repeat signal. Every maker caught a Chalien, including at 12%.

**Phantom Zona.** Not played to its infrared screen yet.

**Robopon and Robot Poncots.** Any key of any maker opens a chest. What's inside depends on the cartridge, the maker and the key, not on when the key is pressed. The first chest, in Capri Town:

| Maker | Key | Robopon Sun (USA) | Robot Poncots Sun | Robot Poncots Star, Moon, Comic Bom Bom | Robot Ponkots Sun Comic Bom Bom (sample) |
|---|---|---|---|---|---|
| Sony (also what **Auto** picks) | Power | LOSTCODE | かくしコマンド | ながぐつ | そら |
| Panasonic | Power | RECOVDISK | ふっきプログラム | かくしコマンド | ビームアーム |
| Toshiba | 1 | SOLAR-SYS | ソーラーシステム | ソーラーシステム | ガイアハンド |
| Philips | Power | SHORTCUT | ながぐつ | わかめ | わかめ |
| Pioneer | 4 | SOLAR-SYS | ソーラーシステム | ソーラーシステム | ガイアハンド |
| Sharp | CH+ | SPEEDMEM | スピードメモリー | ソーラーシステム | うみぶどう |

Before the chest scene, Robopon Sun (USA)'s remote code was also run on its own with Power from **Auto** and from each of the 12 makers. It accepted every one.

**Devil Children: Shiro no Sho.** Any key of any maker causes the accident. What it does isn't fixed to the key: in each fusion the game rolls a 50% chance, and only when it passes does the signal pick the accident; otherwise the game picks one at random. So the same key can give something else in another fusion. Fusing プチフロスト and ネコマタ (Nekomata), with the key held through the moment the game reads it:

| Remote | Result |
|---|---|
| No key | サンドドラゴン (Sand Dragon), the normal result |
| Sony (also what **Auto** picks) Power, Samsung Power | Accident: **メッチー** instead of Sand Dragon |
| Sony 1, Sony CH+, Sharp Power, JVC Power, Pioneer Power | Accident: Sand Dragon with every stat 3 higher |
| Panasonic, Toshiba, Hitachi, Sanyo, LG, Philips Power | The accident animation plays, then a plain Sand Dragon |

The game also has accidents that lower the stats or give one of 11 rare demons; they didn't come up in testing. The game looks for the signal for only about 1/20 of a second. A Mitsubishi remote missed it once, between two of its signals, and was read at the 8 other timings tried.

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

### Doraemon Memories, step by step
1. On the title screen press **START**, then **A** on **ゲームスタート** (Game Start).
2. Press **A** through the opening story. It ends on the stage map, with Doraemon at the left.
3. Press **RIGHT** twice to the red booth and press **A**. The **せきがいせん にゅうりょく** (Infrared Input) screen opens.
4. Press **A**. Doraemon says **じゅしんちゅう** (receiving).
5. Hold a key on the TV remote. Doraemon says **いま、じゅしんしたよ** (received it).
6. Press **A** to read what the key did, and keep pressing **A** until the instructions come back.
7. Repeat from step 4 for another key, or press **B** to return to the map.

### Bomberman Max, step by step
Played in stage 1-14 of Blue Champion (USA). The stage itself was reached with a memory edit, and Bomberman was put next to the tile the same way because an enemy guards the last corridor; stepping on the tile and everything after it was played.
1. Play a stage whose briefing says **Step on the tile to go to the Hidden Area!** In Blue Champion the first one is stage 1-14.
2. Walk onto the tile. In 1-14 it is in the walled room at the lower right of the stage.
3. The game asks **Start remote control input?** Pick **Selected** and press **A**.
4. The game says **Turn the remote control to the Game Boy and Press any button!** Hold a key on the TV remote.
5. The hidden game for that key opens, starting with its instructions.

### B-Daman Bakugaiden V, step by step
1. On the title screen press **START**. In the start menu press **DOWN** and **A** for **はじめから** (new game).
2. Enter a name: **A** picks a letter, then move to **END** and press **A**. Press **A** on a face.
3. Press **A** through the opening story until Dr. Graybon's menu appears.
4. Press **DOWN** five times to **リモコン** (Remote Control) and press **A**. The **リモコンモード** screen opens.
5. Press **A** through the explanation, and **A** on **はい** (yes) when it asks you to face the remote and the Game Boy Color to each other.
6. While it says **リモコンからの しんごうを まっています** (waiting for the remote's signal), hold a key on the TV remote.
7. The game shows what you got and saves. Pick **はい** to receive another signal.

### Chee-Chai Alien, step by step
1. On the title screen press **A** on **はじめる** (start). In a new game, press **A** through the opening story; at the name screen pick letters with **A**, then press **START** and **A** to confirm it, and keep pressing **A** until the catching screen opens.
2. Later, from the main menu: press **A** on **つかまえる** (catch), then **A** on a pheromone jar.
3. The screen says **サ~チ...** (searching). Hold a key on the TV remote and keep holding it.
4. After a few seconds it says **はっけん!** (found), then **ロックオン!** (locked on). Press **A** there. Without it the catch fails (**失敗...**).
5. The light percentage shows, then **れんだせよ!** (mash the button!). Press **A** quickly, about 5 times a second or more, until the screen changes. 3 times a second failed in testing.
6. On **つかまえる?** (catch it?) press **A** on **はい** (yes). The game says how many Chaliens you have caught.

### Robopon and Robot Poncots, step by step
The first remote chest is in Capri Town, the town you start in, under Dr. Disc's house. The Japanese versions have the same town and the same chest; their texts are given in brackets.
1. Start a new game (**はじめからあそぶ** on the Japanese title screen) and play through the opening until Grandpa Hogle gives you your first Robopon and 1000 gold.
2. Leave the company building into Capri Town and go to the two houses on the left side of town. Dr. Disc's is the lower one.
3. To the left of that house are two pairs of treasure chests, with a gap between the pairs. Its lower-left corner has a cracked tile, right next to the gap. Walk into the gap from the left and keep walking **RIGHT** into the cracked tile. You enter the basement.
4. Walk up and right to the blue-haired man, Hunter. He says the chest next to him is locked and opens with a remote control. Pressing **A** on the chest itself only says **It's locked and I can't open it.**
5. Talk to Hunter again. He asks **Do you want to use the remote control on the chest?** (**リモコンシャワーを あびせるかい?**) Pick **Yes** (**はい**).
6. The game says **Press any button on your remote control.** (**リモコンのボタンをおしてね**) Press a key on the TV remote.
7. The chest opens and the game says **Found** and the item (**〜をみつけた**).

Hunter has more remote chests in Illusion Village and at the bottom of the well in Carol Village. Once the company has 10 floors, Grandpa Hogle's remote controlled power-up unit in his office boosts each Robopon once with a remote. These weren't played; the game uses the same remote code for all of them.

### Devil Children: Shiro no Sho, step by step
1. Reach Dian Cecht (**ディアン・ケヒト**) in the Deep Hole's Angel Prison (**ディープホール・テンシのろうごく**), late in the game. Talk to him: he introduces **セキガイセンガッタイ** (infrared fusion).
2. Pick **ガッタイする** (fuse), then choose two demons, pressing **A** on each and **はい** (yes) to confirm it.
3. The game names the demon they make (**〜ができそうです これでいいですか?**). Pick **はい**.
4. Two summoning circles call the demons, which flicker together and flash white. Hold a key on the TV remote from the white flash until the new demon stands on screen. The game looks for the signal once, just before the new demon speaks.
5. With a signal, the new demon breaks up and the game says **ガッタイジコが おこりました!** (a fusion accident happened!) and what came of it. Without one, the new demon just greets you (**わたしは 〜 こんごともよろしく**).

### How it works
- A real remote doesn't send a solid flash: it sends bursts of a 36-40 kHz carrier. The virtual remote does the same, with each maker's real timings and the key codes from the public [irdb](https://github.com/probonopd/irdb) tables.
- The Game Boy Color's sensor is a plain light sensor, so it sees the carrier's individual pulses. The games are written for that: they treat short dark gaps as part of a burst, or count how often the sensor sees light during one.
- The TV does what a real TV's receiver does: it finds the bursts in the Game Boy's LED output, measures them, and matches them to a maker's format and key. Light that isn't a remote's carrier, such as another Game Boy's infrared, is ignored.
- The remote only reaches player 1's console: its infrared port, and the window on a Hudson cartridge that has its own sensor (Robopon).

### Credits
- Key codes: the [irdb](https://github.com/probonopd/irdb) remote control database.
- [Shonumi's article](https://shonumi.github.io/articles/art11.html) on Game Boy Color infrared, and the game list in [Dan Docs](https://shonumi.github.io/dandocs.html).
- Bomberman Max's hidden panels: [Bomberpedia](https://bomberpedia.shoutwiki.com/wiki/List_of_Hidden_Areas_in_Bomberman_MAX).
- Robopon's remote chests: XYZ_Jasper's [Robopon: Sun Version guide](https://gamefaqs.gamespot.com/gbc/575974-robopon-sun-version/faqs/65935) on GameFAQs.
- Devil Children's infrared fusion: the [白の書 赤外線合体 page](https://wikiwiki.jp/devichil/%E7%99%BD%E3%81%AE%E6%9B%B8-%E8%B5%A4%E5%A4%96%E7%B7%9A%E5%90%88%E4%BD%93) of the Devil Children wiki.
