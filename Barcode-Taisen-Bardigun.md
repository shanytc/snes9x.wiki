- [Home](https://github.com/shanytc/snes9x/wiki/)
- [Barcode Battler II](https://github.com/shanytc/snes9x/wiki/Barcode-Battler-II)
- [Barcode Boy](https://github.com/shanytc/snes9x/wiki/Barcode-Boy)
- Barcode Taisen Bardigun (You are here)
- [GB Mobile Adapter](https://github.com/shanytc/snes9x/wiki/GB-Mobile-Adapter)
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

## Barcode Taisen Bardigun
Barcode Taisen Bardigun (バーコード対戦バーディガン, 1998) is a Game Boy game played with its own card reader on the link port. SuperSnes9x emulates the reader:

1. Load the game.
2. Turn on **Input > Barcodes > Connect**. The dialog's title then reads "Barcode Taisen Bardigun (Connected)".
3. Open **Input > Barcodes > Scan Barcode...**, then type a barcode, pick a card from the list, read it from a picture, or hold it up to a camera, and press **Scan**.

The game reads the card the next time it asks for one. **Input > Barcodes > Use Last Barcode Again** swipes the last card again. The three menu items also have hotkeys, on the Barcodes tab of the hotkey settings.

The card list has the cards that came with the game and shop barcodes. Any 13-digit JAN/EAN-13 barcode works; an 8-digit EAN-8 barcode reads, but it is too weak to hatch an egg.

The reader needs the link port, so it doesn't work:
- under the Super Game Boy (SGB1), which has no link port. Pick Super Game Boy 2 or another model in **Emulation > Game Boy Model**.
- while a Game Boy Link session is running.

To read barcodes with a camera, turn on **Enable Video Camera** and pick the camera in **Video > Display Configuration**.

## Barcode Taisen Bardigun previews

Download [bardigun.zip](https://github.com/user-attachments/files/34225723/bardigun.zip) images.

### To enable barcodes preview
create a folder `barcodes/bardigun/` next to the executable (emulator) and put the card photos in it, named after each card's barcode:

```bash
├─barcodes/
├──bardigun/
├───4900269429252-front.jxl
├───4900269429252-back.jxl
├───4900287167419-front.jxl
├───4900287167419-back.jxl
├───4900758340136-front.jxl
└───4900758340136-back.jxl
```

A card without photos is drawn as its barcode.
