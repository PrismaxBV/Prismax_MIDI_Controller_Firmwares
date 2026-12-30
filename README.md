# Prismax MIDI Controller Firmwares

Official firmware for Prismax MIDI controllers, and the Windows program that installs it.

**[Download the Prismax MIDI Firmware Flasher](https://github.com/PrismaxBV/Prismax_MIDI_Controller_Firmwares/raw/main/Firmware_Flashing_Tool/Prismax%20MIDI%20Firmware%20Flasher.exe)** (Windows 10 or 11, 64-bit, nothing to install)

You only need this program to update a controller. It downloads the right firmware for you.

## Update your controller

1. Close all software that uses the controller, such as xLive or Resolume.
2. Connect the controller with a USB cable that carries data, and open the flasher.
3. Check that your controller is in the list. If you have several connected, **Blink lights** shows which one is selected.
4. Press **Get latest**, then **Flash firmware**.
5. Wait until the program says it is done. The controller restarts by itself.

> [!IMPORTANT]
> Do not unplug the controller while it is being flashed.

A normal update keeps your settings. **Factory reset** erases them all, including the fader calibration, and cannot be undone.

Windows may warn about an unknown publisher when you open the program. If you downloaded it from this page, choose **More info**, then **Run anyway**.

The [flasher guide](Firmware_Flashing_Tool/README.md) has more detail and help if something goes wrong.

## Controllers

| Model | Description | Latest firmware | All versions |
|---|---|---|---|
| **RF4-H1** | 27 RGB buttons, 4 push encoders with LED strips, 4 faders | [7.14](https://github.com/PrismaxBV/Prismax_MIDI_Controller_Firmwares/raw/main/RF4-H1/RF4-H1_FW7.14.zip) | [RF4-H1 folder](RF4-H1) |

Each model has its own folder. Only use firmware made for your model.

## Install a specific version

To install another version, or if **Get latest** does not work:

1. Download the firmware zip from the folder of your model. You do not need to unpack it.
2. In the flasher, press **Browse** and choose the zip.
3. Press **Flash firmware**.

## RF4-H1 versions

| Version | Changes |
|---|---|
| [7.14](https://github.com/PrismaxBV/Prismax_MIDI_Controller_Firmwares/raw/main/RF4-H1/RF4-H1_FW7.14.zip) | The unique controller ID is also saved in the controller's memory |
| [7.13](https://github.com/PrismaxBV/Prismax_MIDI_Controller_Firmwares/raw/main/RF4-H1/RF4-H1_FW7.13.zip) | Every controller has a unique ID, shown in the flasher |
| [7.12](https://github.com/PrismaxBV/Prismax_MIDI_Controller_Firmwares/raw/main/RF4-H1/RF4-H1_FW7.12.zip) | First version published here |

## Support

Questions or problems? Email [info@prismax.com](mailto:info@prismax.com) with your controller model and firmware version. The flasher shows both.

Prismax is not responsible for damage or malfunctions caused by unofficial or modified firmware, or by disconnecting the controller during an update.
