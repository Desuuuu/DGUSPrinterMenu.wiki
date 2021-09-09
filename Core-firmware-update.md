The touchscreen might require you to update the core touchscreen firmware on some occasions.

This document will guide you through the update process.

# T5UID1

This process will require a micro SD card with a capacity under 8GB (larger micro SD cards might not work for this purpose).

## Disclaimer

**A failed flash of these files could brick your touchscreen. Be very careful not cutting power from the printer during the flashing procedure!**

## Prerequisites

1. Download the two `.BIN` files available [here](https://github.com/Desuuuu/DGUSPrinterMenu/tree/master/t5uid1/extras/core_firmware).

## Preparing the micro SD

1. Start by formatting your micro SD card. Select **FAT32** for the file system and **4096 bytes** sector size (these parameters are strictly required for the procedure to work).
2. Create a folder at the root of your micro SD card and name it `DWIN_SET`.
3. Copy the two `.BIN` files you previously downloaded into the `DWIN_SET` folder.
3. Unmount and unplug your micro SD card.

## Flashing the touchscreen

1. Turn off and unplug your printer (both power and USB).
2. You will need to access the micro SD slot on the back of the touchscreen (not the one that could be on your mainboard). If necessary, open the printer to be able to access this slot.
3. Insert the micro SD card into the slot.
4. Plug the printer's power cable back (and only the power cable) and turn the printer on.
5. After a few second, the screen's background will turn blue and the flashing procedure will begin.
6. **Do not cut power to the printer while the flashing procedure is running!**
7. When the procedure ends, you will be back on the page with a blue background. There will be an **END** message at the top and you'll be presented with a summary of what was flashed.
8. At this point, you can turn your printer back off, remove the micro SD card from the touchscreen and reassemble your printer if you had to disassemble it previously.